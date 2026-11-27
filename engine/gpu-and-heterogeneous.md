# GPU & Heterogeneous Computing

[← Back to Engine Guide](./README.md)

Parabellum supports GPUs and heterogeneous accelerators (Vulkan compute/graphics, hardware video pipelines, AI inference) as first-class execution targets—**without** baking vendor SDKs into the kernel or forcing CPU-only workloads to pay GPU overhead.

---

## 1. How Accelerators Integrate Into the Engine

GPU support is split cleanly across existing kernel contracts:

1. **Driver (`GraphBatchDriver`):** Inspects the pipeline subgraph, groups compatible GPU operators into fused **islands**, and dispatches them in batches via `ExecutionBackend.compile_island()` and `submit_batch()` instead of paying per-item CPU↔GPU dispatch overhead.
2. **Backend (`vk` / `gpu` Extension):** Loads the platform Vulkan dispatch table dynamically via `dlopen` (keeping the kernel zero-dependency and portable across machines without a GPU) and advertises its hardware capabilities in `BackendDescriptor` (`device_affinity`, `memory_domains_in/out`, `supported_activations = island_batch`, `supports_islands = true`).
3. **Cluster Placement (`Placer`):** Nodes advertise GPU inventory and memory domains in `NodeCapabilities`. The `Placer` automatically routes GPU domains to compatible hardware nodes while respecting `data_residency` and trust constraints.

---

## 2. Memory Domains & Zero-Copy (`BufferHandle`)

Avoiding unnecessary PCIe / RAM↔VRAM copies is critical for media and AI workloads. `BufferHandle` tracks the physical **Memory Domain** of every buffer and coordinates asynchronous GPU/CPU lifetimes with explicit completion fences (`SyncPoint`s):

| Memory Domain | Location | Zero-Copy Behavior |
| :--- | :--- | :--- |
| **`cpu_slice`** | Process RAM | Direct in-process memory access (`L0`). |
| **`shm_fd`** | Shared Host RAM | Zero-copy cross-process transfer between host and `L1`/`L2` sandboxes (`shm_ring`). |
| **`dmabuf_fd`** | Kernel / Hardware DMA | Zero-copy sharing between hardware video decoders, capture devices, and GPU buffers on Linux. |
| **`vk_buffer` / `vk_image`** | GPU VRAM | Stays resident on the GPU across consecutive operators inside a fused island or chained GPU pipeline. |

### Colocation Enforcement
Hardware memory domains (`dmabuf_fd`, `vk_buffer`, `vk_image`) cannot be serialized over a network socket automatically. Pre-Flight enforces **single-node colocation** for any edge carrying hardware domains—rejecting cross-node placement unless an explicit host/network transfer adapter is inserted into the pipeline.

---

## 3. Subgraph Island Fusion & Error Semantics

Dispatching one GPU command buffer per individual item destroys throughput. Instead, `GraphBatchDriver` fuses adjacent GPU-compatible operators into a compiled **island**:

```text
  CPU / Network Domain        Boundary Channel           GPU Domain (`GraphBatchDriver`)
  ┌───────────────────┐       (dmabuf / shm_ring)       ┌────────────────────────────────────┐
  │ Ingest / Decode   ├────────────────────────────────►│ Fused Island (`atomic`)            │
  │ (`rt.Io` / CPU)   │                                 │  [ Resize ] ─► [ Filter ] ─► [ AI ]│
  └───────────────────┘                                 │  (stays in VRAM: `vk_image`/`vk_buf`)
                                                        └─────────────────┬──────────────────┘
                                                                          │ SyncPoint fence
                                                                          ▼
                                                        Downstream Consumer (CPU / Display / CAS)
```

- **`atomic` Island Semantics (Mandatory for GPU):** A fused GPU island executes all-or-nothing. If an internal transient failure occurs, the backend aborts the island, releases ephemeral VRAM buffers, and reports the failing inner node ID for telemetry.
- **Side-Effect Guardrail:** Pre-Flight allows `pure` and `idempotent` operators freely inside an `atomic` island, but permits an `at_most_once` operator **only as a terminal node** (no fused successors that could trigger a whole-island retry).
- **Live Mutation (`apply_epoch`):** When a topology update affects a fused island, the driver defuses and recompiles the island at its safe `mutation_barrier` (or rejects the mutation if `strict_realtime` would violate `realtime_budget_ns`).

---

## 4. Safety, Determinism & Checkpointing Guardrails

Pre-Flight automatically enforces four hardware-aware rules so GPU workloads cannot silently violate security or reliability guarantees:

1. **Security & Trust Isolation:** `untrusted` plugins are **strictly forbidden** from direct GPU access (`L2`/`L3` enforcement). Only `first_party` or explicitly authorized `verified` workloads may bind GPU backends.
2. **Determinism Ceiling:** Floating-point GPU shaders often provide `tolerance_bounded` or `nondeterministic` execution rather than `bit_exact` reproducibility. If a pipeline sets `determinism: bit_exact` (e.g., strict forensic analysis), Pre-Flight rejects binding it to a `tolerance_bounded` or `nondeterministic` GPU backend.
3. **Checkpointing Compatibility:** `aligned` checkpoints work cleanly with GPU domains (flushing fences at barrier alignment), while `unaligned` checkpoints are **rejected at pre-flight** on edges carrying non-serializable hardware domains (`dmabuf_fd`, `vk_*`).
4. **Realtime Pairing:** For live 60 FPS video/AI apps, pair a dedicated realtime `FramePacedDriver` domain (or `GraphBatchDriver` with `realtime_budget_ns`) with a separate network/UI domain (`rt.Io`) coupled via `latest_only`/`drop_oldest` boundary channels so network bursts never stall GPU frame pacing.
