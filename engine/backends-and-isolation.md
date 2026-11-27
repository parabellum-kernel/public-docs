# Execution Backends & Isolation Levels

[← Back to Engine Guide](./README.md)

While an `ExecutionDriver` decides *when* and *in what order* operators run, an **`ExecutionBackend`** decides *where* and *with what level of isolation* each activation executes.

---

## 1. How `ExecutionBackend` Works

Backends expose a uniform, asynchronous **submit / complete** contract plus optional **island compilation** for heterogeneous targets:

- **Asynchronous Dispatch (`submit` / `cancel`):** Drivers submit individual activations or micro-batches without blocking their scheduling loop, receiving completions through a `CompletionSink`.
- **Subgraph / Island Batching (`compile_island` / `submit_batch`):** Backends targeting GPUs, chained sandboxes, or remote workers can compile adjacent operators into a fused **island**.
  - **`atomic` islands (Default; mandatory for GPU):** All-or-nothing execution. If an inner node fails transiently, ephemeral buffers are released cleanly (and drivers may defuse the island to retry node-by-node). Pre-flight restricts `at_most_once` side effects to terminal island nodes only.
  - **`partial_completion` islands (Opt-in CPU):** Allows resuming from the failed inner node using surviving intermediate buffers.
- **`RunnerProtocol` (Out-of-Process Execution):** All out-of-process backends (`L1–L3`) speak a single versioned protocol over UDS, `vsock`, `stdio`, or `NodeLink`:
  - Execution: `Hello`, `Activate`, `ActivateBatch`, `FireTimer`, `CompileIsland`, `Outcome`, `Log`, `Cancel`, `Heartbeat`.
  - Zero-Copy Data & Streams: `BufferAnnounce`, `ArtifactAnnounce`, `StreamOpen` (passing shared-memory handles), `StreamData`, `StreamCredit`, `StreamEos`, `StreamCancel`, `StreamAbort`.
  - Checkpointing: `Barrier`, `BarrierAck`, `SnapshotReady`, `CheckpointCommitted`, `Restore`.

---

## 2. Execution Isolation Levels (`L0–L3`)

*Note: `L0–L3` denote **execution isolation levels**, distinct from OSI network layers (`L2–L7`).*

| Level | Backends | Isolation Boundary | Typical Use Cases |
| :--- | :--- | :--- | :--- |
| **`L0`** | **`in_process`** | Shared address space with the host worker; zero IPC overhead. | First-party trusted operators, ultra-low-latency realtime ticks (`FramePacedDriver`), internal conformance tests |
| **`L1`** | **`sandbox_process`** | Native OS process isolation (on Linux: `clone3`, namespaces, `seccomp`, Landlock, cgroups) communicating via `RunnerProtocol` + `shm_ring`. | Verified plugins, hostile media/container parsers (MKV/MP4/H.264), binary network protocol dissectors |
| **`L2`** | **`wasm`**, **`oci`** (Podman / Docker) | Strict runtime or container sandbox with capability-gated host calls; no direct GPU access and no raw secret access. | Untrusted third-party plugins, cross-OS desktop sandboxing (`wasm`), pinned native container tools (`oci`) |
| **`L3`** | **microVM (`vsock`)**, **`kubernetes`**, **`remote_worker`**, dedicated **`gpu`** | Hardware/VM boundary or dedicated remote/accelerator node isolation. | Multi-tenant untrusted workloads at cluster scale, isolated GPU inference/compute, remote worker offload |

### Crash Safety for Out-of-Process Streams
If an isolated `L1`/`L2` worker crashes abruptly (`SIGKILL`) while holding an open `shm_ring` stream, the `RunnerProtocol` supervisor detects process exit and **automatically emits `StreamCancel(worker_crashed)` / `StreamAbort(worker_crashed)`** with the active generation token—releasing the ring and unblocking peers immediately.

---

## 3. Plugin Trust Levels & Pre-Flight Enforcement

Every plugin is signed (Ed25519) and classified by trust level. Pre-Flight enforces minimum isolation automatically (fail-closed):

| Plugin Trust Level | Minimum Isolation | Capabilities & Restrictions |
| :--- | :---: | :--- |
| **`first_party`** | `L0` (`in_process`) | Full access within declared manifest capabilities. |
| **`verified`** | `L1`+ | Sandboxed out-of-process by default; audited capabilities only. |
| **`untrusted`** | `L2`+ (`wasm` / `oci` / `L3`) | Strictly forbidden from `L0`, direct GPU devices, and raw secret-store access. |

---

## 4. Cross-OS Desktop & Server Portability

Parabellum is designed to run cleanly both on **Linux servers/clusters** and as **cross-OS desktop applications (Windows, macOS, Linux)**:

- **`wasm` (`L2`)** is the primary daemonless, cross-OS sandbox for untrusted and verified plugins on Windows and macOS desktop builds (no Docker daemon or root privileges required).
- **`sandbox_process` (`L1`)** provides native OS-level isolation on Linux (Tier-1), while desktop builds default verified/untrusted plugins to `L2` (`wasm`) until native OS sandboxes (Windows Job Objects/AppContainer, macOS Seatbelt) are enabled.
- **`oci` (`L2`)** and **`kubernetes` (`L3`)** plug into the exact same `ExecutionBackend` interface for containerized tools and cloud-scale deployments.
