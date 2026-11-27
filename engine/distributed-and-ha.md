# Distributed Computing & High Availability (HA)

[← Back to Engine Guide](./README.md)

Parabellum is designed as **local-first, distribution-ready**. Whether you run a single desktop app, scale across multiple isolated processes on one workstation, or operate a multi-node high-availability cluster, your pipelines run on the exact same kernel contracts and never hardcode node names.

---

## 1. Deployment Topologies

Parabellum scales smoothly across four deployment shapes:

| Topology | How It Runs | When to Use It |
| :--- | :--- | :--- |
| **Single-Node Cell** | One node running the full kernel ("a cluster of one") backed by an `embedded_single` `ClusterStore`. | Desktop apps, local CLI tools, single-server deployments, deterministic simulation tests |
| **Distributed on a Single Machine** | Multiple Execution Domains, `L1`/`L2` isolated worker processes, or multiple local Cells running on one host, exchanging data via zero-copy `shm_ring` and local CAS. | Multi-core workstations needing strict process/memory isolation (e.g., hostile video parsers + realtime playback + local web UI on one machine) |
| **Multi-Node Cluster** | *N* nodes sharing a replicated HA `ClusterStore`, content-addressed artifact directory, and encrypted `NodeLink` connectivity. | Horizontal scale-out, high availability, multi-tenant servers, dedicated GPU/storage worker pools |
| **Federation** | Multiple independent clusters linked via explicit peering and cross-cluster capability grants. | Multi-region deployments, organizational boundaries, edge-to-cloud topologies |

---

## 2. Node Roles

Node roles are composable capabilities—a single machine can hold one or several roles:

- **`voter`:** Participates in control-plane consensus / HA coordination.
- **`worker`:** Executes pipeline domains, shards, and isolated runners (`L0–L3`).
- **`storage`:** Hosts chunked content-addressed artifacts (CAS) and handles replication & fail-closed GC.
- **`gateway`:** Terminates external inbound transports (HTTP/gRPC/WS) and enforces edge `Interceptor` policies.
- **`agent`:** Outbound-only lightweight collector (host/cgroup v2 PSI metrics, L2–L4 `capture-agent`, profiling integration) with no voting rights.

---

## 3. High Availability (HA) Control Plane & Split-Brain Prevention

### Pluggable Control Plane (`ClusterStore`)
The control plane stores only small, strongly consistent (CP) metadata: membership, node capabilities, placement, plan epochs, job leases, checkpoint pointers, revocation epochs, and signing keys. Payloads, journals, streams, and artifacts **never** pass through consensus.

- **Single Node:** Uses `embedded_single` with zero external dependencies.
- **HA Cluster:** Plugs into battle-tested external HA stores (**PostgreSQL**, **etcd**, or **Kubernetes Lease**), or an optional embedded **Raft** provider for zero-ops bare-metal/edge clusters.
- **Control Traffic Isolation:** Logical `GroupId`s are decoupled from physical shards—the `kernel` group (membership, leases, epochs, revocations) is always isolated from application state groups (e.g., `vfs:*`, `workflow:*`).

### Leases, Fencing Tokens & Self-Fencing
To prevent split-brain and zombie owners during network partitions or GC/OS stalls:
1. **Ownership Leases:** Every batch run and streaming domain instance is owned by a node holding a time-bounded lease backed by a **monotonic fencing token**.
2. **Self-Fencing:** Nodes track lease expiry using suspend-aware monotonic clocks (`CLOCK_BOOTTIME` on Linux) and **self-fence** (halt local execution and release ownership) *before* their lease can expire on the control plane.
3. **Fenced Effects & Checkpoints:** Every external `at_most_once` effect and checkpoint commit carries the active fencing token so stale/zombie owners are rejected automatically.
4. **Membership Lifecycle:** Nodes transition cleanly through `healthy → suspect → lost`, supporting graceful `cordon` and `drain` for zero-downtime rolling upgrades.

---

## 4. Placement, Sharding & Elastic Scaling

```text
  [ Node A (gateway, voter) ] ◄── NodeLink (Noise/mTLS, credits, QoS) ──► [ Node B (worker, GPU) ]
              │                                                                      │
              └─────────────── Control Plane (ClusterStore: leases, ─────────────────┘
                               NodeCapabilities, epochs, placement)
```

- **Descriptor-Aware `Placer`:** Every node advertises its `NodeCapabilities` (installed `DriverDescriptor`s, `BackendDescriptor`s, trust level, `data_residency` labels, GPU inventory, capture capabilities, and available resource budgets). The `Placer` uses Pre-Flight Phase 1 as a **hard eligibility filter** before scoring nodes by bin-packing, affinity, cost, and host PSI saturation.
- **Domain Sharding & Key-Group Migration:** Because a domain never spans machines, scaling out runs multiple shards of a domain across nodes. For `key_partitioned` workloads, keys map to logical **key-groups** that migrate atomically across shards at plan `epoch` boundaries.
- **Secure Cluster Transport (`NodeLink`):** Multiplexes discrete `Item` channels and `stream_ref` pipes over a single encrypted link (`Noise_XX_25519_ChaChaPoly_SHA256` default or optional `mTLS`/SPIFFE) with per-stream credits and QoS priority classes (`control`, `interactive`, `bulk`) so bulk transfers never starve heartbeats or lease renewals.

---

## 5. Consistency & Partition Behavior Summary

| Subsystem | Consistency Model | Behavior Under Network Partition |
| :--- | :---: | :--- |
| **Control Plane** (`ClusterStore`) | **CP** | Minority side cannot acquire/renew leases and self-fences safely. |
| **Artifact Store (CAS)** | Immutable, async replication | **Fail-closed GC:** partitioned storage nodes pause sweep automatically; in-flight uploads are protected by `upload_grace_ttl` and renewable upload pin leases; configurable disk-pressure policy (`reject_writes` default or `evict_replicated_cache_only`). |
| **Data Channels & Streams** | Per delivery class | `local` stays on-node; `lossy` drops per policy; `durable` replays from last acked sequence with `ItemId` dedup. |
| **Governor Quotas** | **AP** (short leases) | Configurable per resource: `strict_zero` (strict external APIs) or `conservative_floor` proportional to known cluster size. |
| **Grant Revocation** | Bounded staleness | Fast local EdDSA verification with control-plane `rev_epoch`; fails closed on prolonged partition. |
| **Telemetry & Capture** | **AP**, lossy | Never blocks execution; drops are metered explicitly. |
