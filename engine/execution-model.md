# Engine Execution Model: Drivers, Backends, Routing & `ChannelBus`

[← Back to Engine Guide](./README.md)

This page explains **how the Parabellum engine actually executes a pipeline inside an Execution Domain**—breaking down every moving part (`ExecutionDriver`, `ExecutionBackend`, `EdgeRouter`, `EdgePartitioner`, `ChannelBus`, and `Operator`), who owns control flow, and how they interact without code duplication or leaking internal engine details to userspace.

---

## 1. End-to-End Domain Execution Diagram

```text
  ========================================= USERSPACE (DECLARATIVE) =========================================
  Pipeline Manifest (`pipeline.yaml`)
    • Domain paradigm (`batch_dag`, `streaming`, `frame_paced`, …) & PolicyProfile
    • Operators (plugin, state_mode, isolation_min, network_mode)
    • Per-edge config (`routing`, `partitioning`, `demand`, `overflow`, `delivery`, `stream_spec`)
                                                    │
                                                    v
  ====================================== PRE-FLIGHT & PLAN COMPILER =========================================
  Validates PlanRequirements × DriverDescriptor × BackendDescriptors × NodeCapabilities (fail-closed).
  Produces `PlanView` (immutable graph IR) + selects the internal `ExecutionDriver` & per-node `Backends`.
                                                    │
                                                    v
  ==================================== EXECUTION DOMAIN (SINGLE NODE) =======================================
  ┌─────────────────────────────────────────────────────────────────────────────────────────────────────────┐
  │                         ExecutionDriver  (THE CONDUCTOR — owns the domain loop)                         │
  │  • Decides WHEN and HOW LONG to run (`drive(budget_ns)`), scheduling, backpressure & ticks              │
  │  • Coordinates checkpoints (per-step or in-band ABS barriers) and live `epoch` mutations                │
  │  • Never runs operator code directly — delegates execution to per-operator `ExecutionBackend`s          │
  │                                                                                                         │
  │         (1) Dequeue ready items / barriers                     (4) Receive emitted outputs (`port_id`)  │
  │                         ▲                                                       │                       │
  │                         │                                                       v                       │
  │                         │                                    ┌───────────────────────────────────────┐  │
  │                         │                                    │   Driver-Owned Internal Helpers       │  │
  │                         │                                    │                                       │  │
  │                         │                                    │  [ EdgeRouter ] (rule on `port_id`)   │  │
  │                         │                                    │   directed | type_driven |            │  │
  │                         │                                    │   dynamic_pubsub | guarded_fsm        │  │
  │                         │                                    │      └─► selects target edge(s)       │  │
  │                         │                                    │                   │                   │  │
  │                         │                                    │                   v                   │  │
  │                         │                                    │  [ EdgePartitioner ] (rule on edge)   │  │
  │                         │                                    │   key_partitioned | round_robin |     │  │
  │                         │                                    │   broadcast | least_loaded            │  │
  │                         │                                    │      └─► selects target shard / lane  │  │
  │                         │                                    └───────────────────┬───────────────────┘  │
  │                         │                                                        │ (5) push(lane, item) │
  │                         │                                                        v                      │
  │  ┌──────────────────────┴────────────────────────────────────────────────────────┴───────────────────┐  │
  │  │                                    ChannelBus  (DATA & CONTROL FABRIC)                            │  │
  │  │  • FIFO lanes per edge/replica • `push_credit` / `pull_demand` (`initial_credits = 0`)            │  │
  │  │  • Overflow (`bounded_block` | `drop_oldest` | `latest_only`) • Delivery (`local|lossy|durable`)  │  │
  │  │  • Carries `inline_bytes`, `stream_ref` (`shm_ring`), `artifact_ref`, and in-band ABS barriers    │  │
  │  │  • Bridges cross-node edges transparently over `RemoteLink` / `NodeLink`                          │  │
  │  └───────────────────────────────────────────────────────────────────────────────────────────────────┘  │
  │                                                                                                         │
  │         (2) Dispatch activation (`submit` / `submit_batch`)      (3) Operator emits (`ctx.emit`)        │
  │                         │                                                       ▲                       │
  │                         v                                                       │                       │
  │  ┌──────────────────────┴──────────────────┐  ┌─────────────────────────────────┴────────────────────┐  │
  │  │   ExecutionBackend A  (e.g., L0 / L1)   │  │   ExecutionBackend B  (e.g., L2 WASM/OCI / L3 GPU)   │  │
  │  │  • Owns runtime & isolation boundary    │  │  • Owns runtime & isolation boundary                 │  │
  │  │  • Invokes Operator `on_input` / timer  │  │  • Speaks RunnerProtocol / shm_ring / Vulkan / OCI   │  │
  │  │  ┌────────────────────────────────────┐ │  │  ┌────────────────────────────────────────────────┐  │  │
  │  │  │ Operator (topology-blind plugin)   │ │  │  │ Operator (topology-blind plugin / GPU island)  │  │  │
  │  │  │ Only sees inputs + `ctx.emit(p, x)`│ │  │  │ Only sees inputs + `ctx.emit(p, x)`            │  │  │
  │  │  └────────────────────────────────────┘ │  │  └────────────────────────────────────────────────┘  │  │
  │  └─────────────────────────────────────────┘  └──────────────────────────────────────────────────────┘  │
  └─────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Components & Strict Responsibilities

Each component has a single, non-overlapping boundary. Keeping these boundaries strict is what prevents code duplication and allows new schedulers, routers, or runtimes to be added with zero kernel changes:

| Component | Role | Owns | Never Knows About |
| :--- | :--- | :--- | :--- |
| **Pre-Flight & Plan Compiler** | Admission gate & resolver | Validates manifest + `PolicyProfile` against descriptors; produces `PlanView`; selects internal `ExecutionDriver` and per-operator `ExecutionBackend`s. | Runtime I/O, active channel queues, or operator internals. |
| **`ExecutionDriver`** *(Core SPI, internal)* | **The Conductor** of the domain | Scheduling loop (`drive(budget_ns)`), activation readiness, backpressure, dispatching to `ExecutionBackend`, orchestrating `EdgeRouter` / `EdgePartitioner`, checkpointing (per-step or ABS barriers), and `epoch` transitions. | How sandboxes, WASM, OCI, or GPUs actually execute code; business logic inside operators. |
| **`ExecutionBackend`** *(Core SPI)* | **The Executor / Runtime** | *Where and how* an activation (or compiled island) runs: `L0 in_process`, `L1 sandbox_process`, `L2 wasm`/`oci`, `L3 k8s`/`remote_worker`/`gpu`; isolation, `RunnerProtocol`, `shm_ring`, `compile_island`. | The pipeline graph, upstream/downstream operators, routing rules, or whether the domain is `batch_dag` or `streaming`. |
| **`Operator`** *(App / Plugin)* | **Business Logic** | Processing `items` on `on_input` / `on_timer`, managing its own `state_mode`, and calling `ctx.emit(port_id, out_item)`. | Who is upstream/downstream, how many replicas exist, routing/partitioning rules, or which node it runs on. |
| **`EdgeRouter`** *(Internal helper owned by Driver)* | **Topology Resolver** (per output port) | Given `(port_id, out_item)` and the port's rule in `PlanView`, resolves *which logical downstream edge(s)* receive the item (`directed`, `type_driven`, `dynamic_pubsub`, `guarded_fsm`). | Scheduling, threads, sandboxes, or physical shard/lane counts. |
| **`EdgePartitioner`** *(Internal helper owned by Driver)* | **Shard / Lane Selector** (per edge) | Given `(edge_id, out_item)` and the edge's rule in `PlanView`, resolves *which physical replica/lane* receives the item (`key_partitioned`, `round_robin`, `broadcast`, `least_loaded`). | Graph topology, payload business logic, or execution runtimes. |
| **`ChannelBus`** *(Core fabric)* | **Data & Control Transport** | Bounded FIFO queues/lanes, `push_credit` / `pull_demand` credits, overflow policies, delivery guarantees (`local`, `lossy`, `durable`), `inline_bytes` / `stream_ref` / `artifact_ref` transport, in-band ABS barriers, and `RemoteLink` cross-node bridging. | Scheduling decisions, routing predicates, or operator lifecycles. |

> **Key Ownership Rule:** There is **no centralized router outside the domain**, and **operators never choose where their outputs go**. `EdgeRouter` and `EdgePartitioner` are passive internal helpers invoked by the `ExecutionDriver` according to the per-port/per-edge configuration compiled into `PlanView`.

---

## 3. Lifecycle of an Item (Step-by-Step)

When a pipeline is running inside an Execution Domain, a single item follows this exact path:

1. **Schedule & Dequeue (`ExecutionDriver` ← `ChannelBus`):**
   The `ExecutionDriver`'s `drive(budget_ns)` loop inspects ready input channels (or dependency readiness in `batch_dag`, or clock ticks in `frame_paced`) and dequeues an `Item` or micro-batch from `ChannelBus`.
2. **Dispatch (`ExecutionDriver` → `ExecutionBackend`):**
   The driver looks up the target operator's assigned `ExecutionBackend` (bound via `BackendBindings` during `bind()`) and calls `backend.submit(activation, completion_sink)` (or `submit_batch` for fused islands).
3. **Execute (`ExecutionBackend` → `Operator`):**
   The backend runs the operator inside its isolation boundary (`L0` direct call, `L1` sandbox over `RunnerProtocol`/`shm_ring`, `L2` WASM/OCI, `L3` remote/GPU). The operator processes the input and emits zero or more outputs via `ctx.emit(port_id, out_item)`.
4. **Route (`ExecutionDriver` → `EdgeRouter`):**
   The driver receives each emitted `(port_id, out_item)` via its `CompletionSink` / emit hook and invokes `EdgeRouter` with the routing policy configured for `port_id` in `PlanView`, yielding the target downstream edge(s).
5. **Partition (`ExecutionDriver` → `EdgePartitioner`):**
   For each target edge, the driver invokes `EdgePartitioner` with the edge's partitioning policy (`key_partitioned`, `round_robin`, `broadcast`, `least_loaded`) to select the exact destination shard/lane.
6. **Enqueue & Flow Control (`ExecutionDriver` → `ChannelBus`):**
   The driver pushes `out_item` into the selected `ChannelBus` lane, which enforces `push_credit` / `pull_demand`, overflow policy, delivery durability, and—if the downstream replica lives on another node—forwards it over `RemoteLink`/`NodeLink`.

---

## 4. Why Drivers, Backends, and Per-Edge Routing Are Orthogonal

### 4.1 One Driver, Multiple Backends (Heterogeneous Isolation)
Because `ExecutionDriver` owns the graph while `ExecutionBackend` owns the execution environment, **one single domain can mix isolation levels and runtimes cleanly**.

For example, in a **Forensic Video Pipeline**:
- A single **`BatchDagDriver`** coordinates the entire DAG and per-step checkpoints.
- `mkv_parser` (hostile untrusted bitstream) runs on **`SandboxProcessBackend` (`L1`)**.
- `video_decoder` (pinned external codec) runs on **`OciBackend` (`L2`)**.
- `report_signer` (trusted first-party logic) runs on **`InProcessBackend` (`L0`)**.

Adding a new backend (`wasm`, `kubernetes`, `gpu`) works immediately with every compatible driver without multiplying driver implementations.

### 4.2 One Driver, Mixed Per-Edge Routing & Partitioning
Real pipelines rarely use one global routing or partitioning rule across every step. Because `EdgeRouter` and `EdgePartitioner` are configured **per port/edge in `PlanView`** rather than fixed globally on the driver:
- `ingest → parse` (stateless workers): `directed` + `round_robin`
- `parse → session_aggregator` (stateful replicas): `directed` + `key_partitioned` (by `flow_id`)
- `session_aggregator → alert_sinks`: `type_driven` + `broadcast`

All three edges coexist naturally inside one `StreamingDriver` (or `BatchDagDriver`) domain with **zero code duplication** across drivers.

---

## 5. Why `ExecutionDriver` Stays Internal (Hidden From Userspace)

Users and app developers **never write `driver: parabellum.streaming` in a manifest**. Instead, manifests declare:
- The domain's execution paradigm (`batch_dag`, `streaming`, `frame_paced`, etc.) and `PolicyProfile`
- Per-edge `routing`, `partitioning`, `demand`, and `delivery`
- Per-operator `state_mode` and isolation/network constraints

Pre-Flight automatically selects the right internal `ExecutionDriver` implementation based on its `DriverDescriptor`:

| Internal `ExecutionDriver` | Execution Loop & Checkpointing Model | Uses `EdgeRouter` / `EdgePartitioner`? | Rollout |
| :--- | :--- | :---: | :---: |
| **`BatchDagDriver`** | Finite topological dependency scheduling; per-step checkpoint pointers. | Yes (shared helpers) | M0 |
| **`StreamingDriver`** | Continuous data/credit-driven loop; in-band ABS barriers + `guarded_fsm` back-edge recording. | Yes (shared helpers) | M0 / M2 |
| **`EventLoopDriver`** | Non-blocking reactive event loop over `rt.Io` without per-entity actor mailboxes. | Direct / reactive | M0+ |
| **`ActorLoopDriver`** | Non-reentrant entity mailbox loop (mailbox acts as both routing target and scheduling queue). | Mailbox-coupled | M0+ |
| **`FramePacedDriver`** | Monotonic clock-tick loop with strict jitter budget, zero-alloc hot path, `latest_only` reads. | Optional / bypassed on tick path | M7+ |
| **`GraphBatchDriver`** | Subgraph island compilation (`compile_island`) and `submit_batch` dispatch (GPU / heterogeneous). | At island boundaries | M7+ |

This gives the engine two properties at once:
1. **Zero combinatorial explosion and zero duplication** for general-purpose pipelines (`BatchDagDriver` and `StreamingDriver` share the exact same `EdgeRouter`, `EdgePartitioner`, and `ChannelBus` code).
2. **True paradigm extensibility (Open-Closed kernel):** specialized loops (`EventLoopDriver`, `ActorLoopDriver`, `FramePacedDriver`, `GraphBatchDriver`) plug into the same `ExecutionDriver` SPI without forcing compromises into the general-purpose loop or modifying Core.
