# State, Checkpointing (ABS) & Persistence Drivers

[← Back to Engine Guide](./README.md)

Parabellum separates **how operators hold state**, **how distributed snapshots are captured without stop-the-world pauses**, and **which persistence driver stores the data**.

---

## 1. Configurable Operator State (`OperatorLifecycle`)

Every operator implements a single unified lifecycle (`init`, `on_input`, `on_timer`, `snapshot_begin`, `snapshot_write`, `snapshot_release`, `on_checkpoint_complete`, `restore`, `deinit`). Stateless operators simply omit the snapshot/restore hooks.

Pipelines select the active `StateMode` per operator:

| `StateMode` | Ownership & Behavior | Best For |
| :--- | :--- | :--- |
| **`stateless`** | Pure or idempotent per-item activation; no resident snapshot state. | Filters, parsers, stateless transforms, image/video chunk processors |
| **`opaque_blob`** | Operator owns native structs in RAM (zero hot-path serialization overhead) and serializes an opaque snapshot blob on checkpoint. Works identically in-process (`L0`) and out-of-process (`L1–L3`). | Session aggregators, protocol parsers, medium-sized in-memory state |
| **`managed_keyed`** | Operator reads/writes keyed state through a host-provided KV/LSM backend partitioned by **key-groups** (using activation-scoped transactional batches over shared memory for out-of-process runners). | Large out-of-core state (multi-GB), incremental snapshots, elastic cluster resharding |

---

## 2. Asynchronous Barrier Snapshotting (ABS)

For continuous `streaming` topologies, stopping the entire cluster to take a consistent snapshot destroys latency. Parabellum uses **Asynchronous Barrier Snapshotting (ABS)** combined with **Chandy-Lamport** channel recording for bounded cycles.

### How ABS Works
1. **In-Band FIFO Injection:** The domain coordinator injects a `CheckpointBarrier(checkpoint_id, epoch, hlc)` directly into all source **`data` channels**—never over `control` channels, so barriers cannot overtake in-flight data items.
2. **Split Sync / Async Capture:**
   - *Synchronous freeze (`snapshot_begin`):* When an operator's inputs align on barrier `k`, the driver triggers a fast in-memory freeze (e.g., copy-on-write or memtable freeze), forwards barrier `k` downstream, and immediately resumes `on_input()`.
   - *Asynchronous upload (`snapshot_write`):* Background I/O workers stream the frozen snapshot to the Content-Addressed Artifact Store (CAS) to obtain an immutable `artifact_ref`.
3. **Atomic Commit With Fencing:** Once all operators and sinks report completion, the domain owner commits `(job, checkpoint_id, epoch, operator_refs)` atomically to `ClusterStore` carrying its monotonic **fencing token** (preventing zombie nodes from overwriting newer checkpoints).

### Alignment Policies & Cyclic Topologies
- **`aligned` (Default):** On a multi-input operator, when barrier `k` arrives on Port A, reading from Port A pauses briefly while Port B drains until barrier `k` arrives on all forward inputs. Produces clean, minimal snapshots compatible with all memory domains (including GPU/`dmabuf_fd`) and is guarded by `alignment_timeout_ms`.
- **`unaligned` (Opt-In):** Forwards barrier `k` immediately and persists in-flight channel buffers inside the snapshot to bound checkpoint duration under extreme backpressure (rejected at pre-flight if buffered edges carry non-serializable hardware domains).
- **Bounded Cycles (`guarded_fsm`):** Pre-flight tags cycle-closing edges as `back_edge = true`. Operators never wait to align on a `back_edge`; instead, they record incoming `back_edge` items until barrier `k` loops back (Chandy-Lamport), preventing barrier deadlocks.
- **Active `stream_ref`s:** Ephemeral/replayable streams abort and replay from the upstream checkpoint on failover; `tee_to_cas` streams record `(stream_id, last_acked_offset)` atomically at `snapshot_begin()`.

---

## 3. Effect Classes & Exactly-Once Semantics

Parabellum delivers **at-least-once** messaging plus **idempotent or fenced effects** (avoiding distributed two-phase transactions across domains):

| `EffectClass` | Semantics | External Commit Behavior |
| :--- | :--- | :--- |
| **`pure`** | No external side effects. | Safe to retry freely. |
| **`idempotent`** | External effect keyed by `hash(job_id, node_id, input_digest)`. | May emit immediately; duplicate retries converge safely. |
| **`at_most_once`** | Non-idempotent external side effect (e.g., sending an email or charging a card). | Uses an outbox + fencing token. In streaming, sinks stage durable intents on `snapshot_begin()` (persisting intent IDs in `snapshot_write()`), commit idempotently on `on_checkpoint_complete(checkpoint_id)`, and reconcile any committed-but-unfinalized intents during `restore()`. |

---

## 4. Persistence Drivers & Storage Architecture

The kernel never hardcodes a database engine. Persistence is split across two clean, pluggable boundaries:

```text
  Control Plane Metadata (small, CP)         Data & Artifacts (large, immutable / local)
  ┌──────────────────────────────┐           ┌─────────────────────────────────────────┐
  │       ClusterStore SPI       │           │ Storage & Artifact Store (`services/storage`) │
  │  • embedded_single (1 node)  │           │  • Write-Ahead Journal (durable queues) │
  │  • PostgreSQL adapter        │           │  • Content-Addressed Artifact Store     │
  │  • etcd adapter              │           │    (chunked, verified, fail-closed GC)  │
  │  • Kubernetes Lease adapter  │           │  • Embedded KV / SQLite state backends  │
  │  • Optional Raft provider    │           │  • Mandatory SQL Query Fingerprinter    │
  └──────────────────────────────┘           └─────────────────────────────────────────┘
```

- **Control Plane (`ClusterStore`):** Stores only small, strongly consistent metadata: membership, placement, plan epochs, job leases, fencing tokens, checkpoint pointers, revocation epochs, and schema registry. Logical `GroupId`s are decoupled from physical shards so critical `kernel` metadata stays isolated from application groups (e.g., `vfs:*`, `workflow:*`).
- **Content-Addressed Artifact Store (CAS):** Stores immutable blobs (media files, archives, snapshots, `pcapng` exports) in verified 1–4 MiB chunks with per-tenant encryption, `data_residency`-aware replication, and **fail-closed garbage collection** (storage nodes pause GC sweeps automatically during network partitions and honor audited `legal_hold` pins).
- **Query Fingerprinting:** Every SQL/DB persistence adapter passes statements through a deterministic `QueryFingerprinter` before emitting telemetry so literals never explode metric cardinality or leak PII/secrets.
