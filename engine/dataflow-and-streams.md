# Dataflow, Streams & Three-Tier Transport

[← Back to Engine Guide](./README.md)

A common pitfall in pipeline engines is forcing every payload through one transport abstraction—either copying gigabytes of video as tiny messages or materializing live streams completely to disk before downstream stages can start. Parabellum solves this with **`ChannelBus`**, a **unified bus fabric**, and a **three-tier payload model**.

---

## 1. One Bus Fabric, Two Profiles

All internal communication rides on a single bus fabric with two profiles:

1. **`data` Profile (`ChannelBus`):** Carries pipeline `Item`s and in-band checkpoint barriers with strict FIFO ordering per channel/lane, explicit flow control (`push_credit` / `pull_demand`), and delivery guarantees.
2. **`event` Profile (Topics):** Observational fan-out (`metrics`, logs, lifecycle events, protocol summaries) with hierarchical topic names, capability authorization (`bus.publish` / `bus.subscribe`), and sensitivity levels (`public | internal | secret`). Topics with zero subscribers incur near-zero publishing cost via atomic flags.

> **High-Rate Exclusion Rule:** Raw L2/L3 network packets and per-sample CPU profiler stacks **never** travel over the general `event` bus—they use dedicated zero-copy rings to avoid saturating worker CPUs.

### Channel Classes & Delivery Guarantees
- **Classes:** `data` (FIFO, carries items and checkpoint barriers) and `control` (always lossless and prioritized for commands, `input_required`, topology epochs, and shutdown; lossy subscriptions are rejected at pre-flight).
- **Delivery Classes:**

| Class | Guarantee | Mechanism | Cross-Node? |
| :--- | :--- | :--- | :---: |
| **`local`** | Same-node only | Lock-free queues and zero-copy memory domains (`shm_fd`, `dmabuf_fd`, `vk_*`) | No (forces colocation) |
| **`lossy`** | At-most-once | Sender-side overflow policy (`drop_oldest`, `latest_only`) | Yes |
| **`durable`** | **At-least-once** | Persisted queue + acks + deduplication by `ItemId` | Yes |

---

## 2. Three-Tier Payload Model

Every `Item` carries metadata (`ItemId`, `epoch`, `HlcTimestamp`, `hop_ttl`, `tenant_id`, `workload_id`, `TraceContext`) plus a **`PayloadRef`** choosing one of three tiers based on **routing granularity**:

| Tier | Best For | Intra-Node Transport | Cross-Node Transport | Durability / Failover |
| :--- | :--- | :--- | :--- | :--- |
| **`inline_bytes`** | Small discrete messages, RPC commands, metrics (< 16–64 KiB) | Embedded directly in `Item` | Inline frame on `NodeLink` | Persisted in durable channel journal |
| **`stream_ref`** (`StreamHandle`) | High-throughput continuous or cut-through byte/frame flows (live video/audio, VFS I/O, HTTP/gRPC bodies, AI tensors) | **`shm_ring`** (lock-free SPSC shared memory) or `runner_uds` fallback | Multiplexed `StreamId` on `NodeLink` with per-stream credits & QoS priority | Configurable via `StreamSpec`: `ephemeral`, `replay_producer`, or `tee_to_cas` |
| **`artifact_ref`** (CAS Blob) | Immutable completed payloads needing random-access range reads, multi-worker fan-out, checkpoints, or retention | Local CAS `mmap` / file descriptor | Lazy chunk pull by digest from artifact directory | Content-addressed, verified on fetch, replicated (factor R) |

### First-Class Streams (`stream_ref`)
Streams avoid paying per-chunk scheduling and routing overhead while remaining safe, cancellable resources:
- **Zero-Copy Intra-Node (`shm_ring`):** Backed by portable shared memory (`memfd_create` sealed with `F_SEAL_SHRINK | F_SEAL_GROW | F_SEAL_SEAL` + `SCM_RIGHTS` on Linux, `shm_open` on macOS, `CreateFileMappingW` on Windows), with `runner_uds` framed chunks as a universal fallback.
- **QoS Isolation Cross-Node:** Streams bind to `interactive` or `bulk` priority classes on `NodeLink` so multi-gigabyte transfers never starve `control` heartbeats or leases. Stream control frames (`StreamCancel`, `StreamAbort`, `StreamCredit`) always ride `control`/`interactive` priority—never `bulk`.
- **Mandatory Bidirectional Control:** Producers send `EOS(final_digest?)` and `Abort(error)`; consumers send `Credits(n)` and `Cancel(reason)` (propagated upstream across nodes to halt wasted I/O immediately). If a sandboxed worker crashes (`SIGKILL`), the supervisor automatically emits `StreamCancel(worker_crashed)` to prevent peer deadlocks.
- **Configurable Integrity (`StreamSpec`):** Supports `none`, `linear_eof` (`sha256_linear`, `blake3_linear`), or `incremental_tree` (`blake3_bao`, `merkle_sha256`, or custom `StreamVerifier` plugins) negotiated fail-closed at pre-flight.
- **Fan-Out Control:** Single-consumer `exclusive_1to1` move semantics prevent silent head-of-line blocking; multi-consumer fan-out uses an explicit `Tee` service operator (or opt-in `shared_1toN` rings) with an explicit overflow/spill policy (reconvergent diamond topologies require `spill_to_cas` to prevent backpressure deadlocks).

---

## 3. Memory Domains (`BufferHandle`)

`BufferHandle` is an ABI-safe, generation-guarded descriptor that tracks **where** memory lives (`cpu_slice`, `shm_fd`, `dmabuf_fd`, `vk_buffer`, `vk_image`, `artifact_ref`, `stream_ref`) and synchronizes producer/consumer lifetimes via explicit completion fences. Hardware domains (`dmabuf_fd`, `vk_*`) automatically enforce single-node colocation at pre-flight unless an explicit transfer adapter is inserted.

---

## 4. Writing Efficient App Plugins: The Zero-Mutex Model

Developers do **not** need to write multithreaded code, mutexes, or artificially tiny atomic micro-operators to get high performance:

1. **Write normal single-threaded operators:**
   - `stateless` operators are scaled across CPU cores or cluster nodes automatically by setting `parallelism`.
   - Stateful (`opaque_blob` / `actor_isolated`) operators own normal structs in RAM with **zero locks**; the engine guarantees non-reentrant execution per instance and scales them via `key_partitioned` routing.
2. **Choose the natural granularity of your domain:**
   - For example, when analyzing an **MKV video container**, do **not** emit millions of tiny EBML tags as individual `Item`s. Instead, write one clean, single-threaded MKV demuxer reading an `artifact_ref` (mmap) or `stream_ref` at native speed, and emit coarse units (per-Cluster/GOP byte ranges or `micro_batch` packet slices) keyed by `track_id`.
   - Downstream track/codec analyzers then run in parallel across cores with zero buffer copies, strict per-track ordering, and zero mutexes inside the plugin.
