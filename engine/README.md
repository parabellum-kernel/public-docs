# Parabellum Engine — Architecture & Developer Guide

Welcome to the **Parabellum Engine** guide for **developers** and **power users**.

Parabellum is an **app-agnostic, extensible, distributed-ready execution kernel**. Its core contains zero third-party dependencies and makes no assumptions about whether you are building a desktop media analyzer, a high-throughput web/VFS server, a live realtime streaming app, or a multi-node cluster. Everything from schedulers and HTTP servers to sandboxes, persistence drivers, and application logic plugs into clean extension points.

> **Who is this guide for?**  
> Developers building plugins, extensions, or custom pipelines, and power users configuring topologies, isolation, or observability. End users of a specific Parabellum-based application should refer to that application's own documentation.

---

## 1. High-Level Architecture

Parabellum is organized into three strict layers:

```text
+---------------------------------------------------------------------------------------+
|                              APPS & APPLICATION PLUGINS                               |
|  Composable domain plugins (e.g., stream-site manager + realtime video forensics,     |
|  manga downloader, VFS volumes, AI pipelines) declared via manifests & pipelines      |
+-------------------------------------------+-------------------------------------------+
                                            |
                                            v
+---------------------------------------------------------------------------------------+
|                          EXTENSIONS / SERVICES ("SUPERPOWERS")                        |
|  Pluggable capabilities behind kernel contracts — zero kernel modifications needed:   |
|  • Inbound/Outbound Adapters: HTTP/gRPC/WS server, TUI, NetBroker, Cloud connectors   |
|  • Execution & Data: Concrete Schedulers/Drivers, Durable Workflows, Quota Governor   |
|  • Persistence Drivers: Embedded KV/CAS, SQLite, PostgreSQL, etcd, Kubernetes Lease   |
|  • Isolation & Runtimes: Linux Sandbox (L1), WASM (L2), OCI (L2), K8s / GPU (L3)      |
|  • Observability: Protocol Dissectors (L5–L7), Wire Capture (L2–L4), pcapng, OTLP     |
+-------------------------------------------+-------------------------------------------+
                                            |
                                            v
+---------------------------------------------------------------------------------------+
|                             PARABELLUM KERNEL (CORE)                                  |
|  Zero third-party code • Small, stable, location-transparent (1 node = cluster of 1)  |
|                                                                                       |
|  [ Execution Domains ]  [ Pre-Flight Validator ]  [ ChannelBus & Unified Event Bus ]  |
|  [ ExecutionDriver SPI ] [ ExecutionBackend SPI ] [ OperatorLifecycle & ABS Barriers ]|
|  [ Runtime (rt): Io (Event Loop/Fibers), ThreadPool, Clock, Allocator, APM Hooks ]    |
+---------------------------------------------------------------------------------------+
```

### Core Design Principles
1. **Mechanism in the Kernel, Superpowers in Extensions:** The kernel provides execution domains, channels, leases, pre-flight validation, and low-overhead instrumentation hooks. Policies, network servers, TUIs, databases, and sandboxes live in **Extensions (Services)**.
2. **Local-First, Cluster-Ready:** A single desktop machine runs the exact same execution and durability code paths as a multi-node cluster ("a cluster of one"). Pipelines never hardcode node names.
3. **Zero-Mutex Plugin Development:** App developers write ordinary single-threaded operators. The engine handles multi-core parallelism, isolation, sharding, and zero-copy transport.
4. **Fail-Closed Pre-Flight Validation:** Before a pipeline executes a single item, the kernel verifies that the graph topology, routing modes, state modes, isolation levels, and latency budgets are compatible with the chosen driver and backend.

---

## 2. Topic Directory (Guide Index)

Use this directory to jump directly to the subsystem you want to understand or configure:

| Guide | What You Will Learn |
| :--- | :--- |
| **[High-Level Architecture Overview](./architecture-overview.md)** | Full end-to-end runtime diagram: frontends (CLI, TUI, Daemon, HTTP/gRPC, Desktop WebView), external producers/Beats, Execution Domains, data & telemetry buses, and how Services, Drivers, and Plugins assemble into a real app. |
| **[Engine Execution Model](./execution-model.md)** | How an Execution Domain operates internally: exact roles and interaction diagram for `ExecutionDriver`, `ExecutionBackend`, `EdgeRouter`, `EdgePartitioner`, `ChannelBus`, and topology-blind `Operator`s. |
| **[Execution Domains & Concurrency](./domains-and-concurrency.md)** | What Execution Domains are, how incompatible pipelines communicate safely via boundary channels, and how `rt.Io` (event loop / M:N fibers), `rt.ThreadPool`, and dedicated RT threads work together. |
| **[Schedulers & Execution Drivers](./schedulers.md)** | How the engine supports `sequential`, `batch_dag`, continuous `streaming`, `event_loop`, `actor_loop`, realtime `frame_paced`, and heterogeneous `graph_batch` execution without paradigm lock-in. |
| **[Routing & Flow Control](./routing.md)** | The three orthogonal routing axes: Topology (`directed`, `type_driven`, `hybrid`, `dynamic_pubsub`, `guarded_fsm`), Partitioning (`key_partitioned`, `round_robin`, `broadcast`, `least_loaded`), and Demand (`push_credit` vs. `pull_demand`). |
| **[Dataflow, Streams & Three-Tier Transport](./dataflow-and-streams.md)** | `ChannelBus` (`data` vs. `control`), delivery classes (`local`, `lossy`, `durable`), `inline_bytes` vs. `stream_ref` (`shm_ring`) vs. `artifact_ref` (CAS), memory domains, and how to write efficient plugins. |
| **[State, Checkpointing (ABS) & Persistence](./state-and-checkpointing.md)** | Operator state modes (`stateless`, `opaque_blob`, `managed_keyed`), Asynchronous Barrier Snapshotting (**ABS**), Chandy-Lamport cycle recording, effect classes, and persistence drivers. |
| **[Execution Backends & Isolation Levels](./backends-and-isolation.md)** | How work runs across `L0` (`in_process`), `L1` (`sandbox_process`), `L2` (`wasm`, `oci`), and `L3` (microVM, `kubernetes`, `remote_worker`, `gpu`), plus trust levels and cross-OS desktop behavior. |
| **[Distributed Computing & High Availability (HA)](./distributed-and-ha.md)** | Scaling from a single-node Cell to multi-process single-machine, multi-node HA clusters, and federation: `ClusterStore` HA, self-fencing, `Placer`, sharding, `NodeLink`, and partition semantics. |
| **[GPU & Heterogeneous Computing](./gpu-and-heterogeneous.md)** | Vulkan/GPU acceleration via `GraphBatchDriver`, zero-copy hardware memory domains (`dmabuf_fd`, `vk_buffer`, `vk_image`), `atomic` island fusion, and determinism/security guardrails. |
| **[Network Plane, Middlewares & Observability](./network-and-observability.md)** | Network modes (`ingress`, `egress`, `duplex`, `isolated`), middleware/`Interceptor` chains, `NetBroker`, two-plane L2–L7 capture (`capture-agent` + protocol dissectors + `pcapng`), and Zig-native APM hooks. |
| **[Extensions (Services) & Composable App Plugins](./extensions-and-plugins.md)** | How Extensions give the engine superpowers (HTTP/gRPC servers, TUI, `pcapng`, workflows) and how multiple independent App Plugins compose into complex applications. |
| **[Developer Ergonomics: Datasources & Codegen](./developer-ergonomics.md)** | Three-level network/datasource/operator bindings, schema-driven DB initialization & seeding (`schemas.yaml` or code-first), automatic SQL/NoSQL query generation, and multi-protocol declarative API clients & network adapters. |
| **[End-to-End Example Workflows](./workflows/README.md)** | Real-world E2E blueprints from YAML to execution: heterogeneous 2-PC AI training (RTX 3070 Ti + RX 570 with thermal protection & live probes) and an automated defensive software forensics & supply-chain triage suite. |

---

## 3. Quick Mental Model: How a Request or Pipeline Flows

1. **Ingress / Trigger:** An inbound extension (e.g., HTTP/gRPC server, TUI, CLI, or a scheduled timer) passes a request through the app's configured **Interceptor (middleware) chain** (combining custom app middlewares with optional extension middlewares such as rate limiting, `authn`/`authz`, audit, or tracing).
2. **Pre-Flight Check:** The kernel validates the target pipeline manifest and policy profile against the bound **ExecutionDriver**, **ExecutionBackend**, and node capabilities. Invalid combinations fail immediately with structured diagnostics and remediation hints.
3. **Domain Execution:** Each **Execution Domain** runs its operators using its configured scheduler, routing rules, and isolated concurrency pool (`rt.Io`, `rt.ThreadPool`, or dedicated RT thread).
4. **Data Movement:** Operators exchange data over `ChannelBus` using the lightest payload tier that fits: small messages (`inline_bytes`), continuous zero-copy streams (`stream_ref`), or immutable content-addressed blobs (`artifact_ref`).
5. **Cross-Pipeline Composition:** When two parts of an app have incompatible requirements (e.g., a 60 FPS realtime video loop feeding a durable forensic analyzer), they run in **separate Execution Domains** decoupled by lock-free boundary channels.
6. **Durability & Observability:** Checkpoints (step pointers or in-band **ABS** barriers) commit atomically to the configured **Persistence Driver** (`ClusterStore` + Artifact Store), while non-blocking telemetry and capture rings export metrics, traces, and `pcapng` files without ever stalling execution.
