# Schedulers & Execution Drivers

[← Back to Engine Guide](./README.md)

Traditional workflow engines lock you into a single execution model (usually a static DAG or a single actor loop). Parabellum avoids paradigm lock-in by delegating domain execution to a pluggable **`ExecutionDriver`** contract.

---

## 1. Two-Level Execution Architecture

To deliver both flexibility and zero hot-path overhead, internal drivers follow a two-level design (selected automatically by Pre-Flight from your declarative manifest—never typed as a `driver:` field in userspace):

1. **General-Purpose Drivers (`BatchDagDriver`, `StreamingDriver`) + Per-Edge Helpers:** Share internal `EdgeRouter` (per output port) and `EdgePartitioner` (per edge) helpers so a single domain can mix routing and partitioning policies across edges with zero code duplication and zero combinatorial bloat.
2. **Specialized Drivers:** Paradigms with tight physical coupling (`EventLoopDriver`, `ActorLoopDriver`, `FramePacedDriver`, `GraphBatchDriver`) implement `ExecutionDriver` directly without paying for unused routing abstractions.

---

## 2. Supported Scheduler Paradigms

| Scheduler / Driver | Description | Ideal Workloads | State & Checkpointing |
| :--- | :--- | :--- | :--- |
| **Sequential** | Linear step-by-step execution (`batch_dag` with `parallelism = 1`). Simplest mental model when strict step ordering is desired. | Linear ETL, simple CLI scripts, sequential converters | `stateless` or `opaque_blob`; `per_step` checkpoints |
| **DAG (`batch_dag`)** | Acyclic directed graph with parallel fan-out/fan-in branches, retries, and resume from last completed step. | Media downloads, CBZ packaging, forensic batch analysis, report generation | `stateless` / `opaque_blob`; `per_step` / `on_effect` |
| **Continuous Streaming (`streaming`)** | Long-lived operators processing unbounded streams with timers, watermarks, windows, and continuous state. | Live telemetry aggregation, protocol dissection, stateful stream processing, realtime monitoring | `stateless`, `opaque_blob`, `managed_keyed`; in-band **ABS** barriers |
| **Event-Loop (`event_loop`)** | Non-blocking reactive event loop over `rt.Io` without per-entity actor mailboxes or streaming window overhead. | Lightweight I/O dispatchers, reactive proxies, low-overhead network/event handlers | `stateless` or `opaque_blob` |
| **Actor (`actor_loop`)** | Mailbox-driven execution guaranteeing **non-reentrant, run-to-completion** execution per entity/actor slot. Blocking work offloads to worker pools. | Stateful entity managers, VFS sessions, chat/room controllers, protocol state machines | `actor_isolated` (`opaque_blob` / `managed_keyed`) |
| **Clock / Time-Paced (`frame_paced`)** | Monotonic clock-driven ticks under strict latency/jitter budgets (`realtime_budget_ns`). Enforces `zero_alloc_hotpath` (verified in tests with a failing allocator). | Live video/audio processing (60 FPS), sensor fusion, interactive realtime pipelines | `stateless` or pre-allocated `opaque_blob`; `tick_snapshot` |
| **Heterogeneous / Target-Aware (`graph_batch`)** | Inspects subgraphs to compile fused **islands** targeting specialized hardware or chained runtimes (`compile_island` / `submit_batch`). | GPU shader/compute pipelines, AI inference batching, hardware-accelerated video filters | `atomic` islands (mandatory for GPU) or opt-in `partial_completion` on CPU |

---

## 3. Declarative Pre-Flight Capability Negotiation

Instead of maintaining fragile hardcoded compatibility tables, every `ExecutionDriver` publishes a serializable **`DriverDescriptor`** declaring its exact capabilities:

- **Topology:** `graph_shape` (`dag_only`, `bounded_cycles`, `arbitrary_cycles`), `mutation_barrier`, supported `routing_modes`, supported `partition_policies`, and `supports_island_fusion`.
- **Execution:** supported `operator_lifecycles`, `activation_granularity` (`single_item`, `micro_batch`, `island_batch`, `clock_tick`), `determinism_ceiling`, `checkpoint_modes`, and `zero_alloc_hotpath`.
- **Channels & Streams:** supported `demand_protocols`, `overflow_policies`, `delivery_classes`, and `stream_caps` (`ownership`, `durability`, `integrity`, `directions`, `io_models` including `blocking_sync`, `priorities`, and integrity algorithms).
- **Backend Requirements:** allowed locality (`node_local` vs. `remote`), maximum dispatch IPC latency, and required backend features.

### Two-Phase Pre-Flight Validation
Before a plan runs—and when the cluster **Placer** filters eligible nodes—the kernel runs a two-phase fail-closed check:

1. **Phase 1 (Algebraic Intersection):** Pure bitmask and scalar checks across `PlanRequirements × DriverDescriptor × BackendDescriptor × NodeCapabilities` with zero driver code execution. Examples:
   - `frame_paced` + `remote_worker` → **Rejected** (remote locality violates local-only requirement).
   - `blocking_sync` stream I/O on `event_loop`, `actor_loop`, or `frame_paced` → **Rejected** (prevents cooperative loop deadlock).
   - `determinism: bit_exact` on a `tolerance_bounded` or `nondeterministic` GPU backend → **Rejected**.
2. **Phase 2 (Structural Validation):** Graph-level relational checks over the plan IR:
   - Verifies finite `hop_ttl` bounds on every cycle in `guarded_fsm` to prevent livelocks.
   - Requires deterministic partitioning (`key_partitioned` or `broadcast`) for any stateful or actor operator with `parallelism > 1`.
   - Prevents co-located actors on a single-threaded loop from using `bounded_block` channels (deadlock guard).
   - Validates island fusion boundaries (`at_most_once` side effects allowed only on terminal nodes of an `atomic` island).

Every failure emits a structured diagnostic containing the rule ID, offending node/edge, required vs. provided capabilities, and a concrete remediation hint.
