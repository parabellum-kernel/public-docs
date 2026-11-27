# Execution Domains & Concurrency Model

[← Back to Engine Guide](./README.md)

Parabellum avoids a monolithic "one-size-fits-all" runtime by dividing work into **Execution Domains**. Each domain is an isolated execution unit with its own scheduler, resource budgets, memory accounting, and concurrency substrate.

---

## 1. What Is an Execution Domain?

An **Execution Domain** is the boundary of scheduling and policy enforcement:

- **One Driver per Domain:** Every domain binds exactly one `ExecutionDriver` (e.g., `batch_dag`, `streaming`, `actor_loop`, or `frame_paced`).
- **Dedicated Resources:** Each domain owns its own concurrency pool, injected `Clock`, `InstrumentedAllocator` (for per-domain memory tracking and leak checks), and quota budgets from the node governor.
- **Node-Scoped, Channel-Connected:** A domain never spans multiple machines. Scaling out across a cluster means running **shards** of a domain on different nodes, connected by transparent remote channels.
- **Policy Profile:** Every domain runs under a declarative policy controlling determinism, provenance, minimum isolation level (`L0–L3`), data residency, network capture level, checkpoint alignment, and optional realtime tick budgets.

```yaml
policy:
  determinism: bit_exact        # bit_exact | tolerance_bounded | nondeterministic
  provenance: full              # full | digests | none
  isolation_min: L1             # L0 | L1 | L2 | L3
  network_mode: isolated        # domain ceiling: isolated (default) | ingress | egress | duplex
  data_residency: [eu]
  capture: off                  # off (default) | meta | headers_redacted | full
  realtime_budget_ns: null      # e.g., 16666666 for 60 FPS realtime domains
  checkpoint_alignment: aligned # aligned | unaligned
```

---

## 2. Mixing Incompatible Pipelines (Inter-Domain Composition)

Complex applications frequently combine workloads whose guarantees contradict each other—for example, a **60 FPS realtime video loop** (`zero_alloc_hotpath`, strict jitter budget) and a **durable batch/streaming pipeline** (disk I/O, retries, checkpoints, HTTP uploads).

Parabellum handles this cleanly with two rules:

1. **Intra-Domain (Inside One Domain):** A single domain may combine compatible routing modes per edge (e.g., `directed` + `type_driven` *hybrid routing*), but it **never** mixes incompatible scheduling paradigms. Pre-Flight rejects mixing blocking or out-of-core operators into a realtime domain.
2. **Inter-Domain (Across Incompatible Pipelines):** Incompatible pipelines live in **separate Execution Domains** connected by **boundary channels** (`ChannelBus`, `event` topics, or `artifact_ref` blobs).

```text
  ┌── Domain 1: Network & Control ────────┐   Lock-Free Boundary   ┌── Domain 2: Realtime Engine ───┐
  │  Driver: streaming / actor_loop       │   Channel (local,      │  Driver: FramePacedDriver      │
  │  Substrate: rt.Io (Event Loop/Fibers) │   latest_only /        │  Substrate: Dedicated RT Thread│
  │                                       ├── drop_oldest) ───────►│  zero_alloc_hotpath = true     │
  │  • RTMP / WebRTC / HTTP / WS sockets  │                        │  • Fixed 16.6 ms tick (60 FPS) │
  │  • Chat, scene commands, metrics      │◄─ shm_ring /           │  • Frame composition & filters │
  │  • Disk recording / network egress    │   drop_oldest ─────────┤  • Zero network syscalls       │
  └───────────────────────────────────────┘                        └────────────────────────────────┘
```

### How Boundary Channels Protect Both Sides
- **Bilateral Pre-Flight Validation:** The kernel validates the producer side and consumer side of every boundary channel against each domain's driver capabilities. For example, a realtime `FramePacedDriver` producer is forbidden from writing to a `bounded_block` boundary channel—it must use `latest_only` or `drop_oldest` so a slow downstream consumer can never stall the realtime tick.
- **Domain-Scoped Checkpoints:** Checkpoint barriers do not cross incompatible domain boundaries. From the perspective of a downstream `streaming` domain, the boundary channel behaves as a regular data source.

---

## 3. Concurrency Model: Threads, Event Loops & M:N Fibers

Parabellum separates **I/O concurrency** (handling thousands of simultaneous sockets or streams) from **CPU parallelism** (saturating multiple cores for heavy computation and blocking calls) inside its runtime layer (`rt`):

| Substrate | Best For | How It Works |
| :--- | :--- | :--- |
| **`rt.Io` (Event Loop + Optional M:N Fibers)** | High-concurrency I/O: HTTP/gRPC/WS servers, `NetBroker`, VFS clients, `NodeLink` streams | Starts as a non-blocking OS event loop (`io_uring` / `epoll` / `kqueue` / `IOCP`, plus a deterministic `SimIo` for simulation tests). Supports plugging in an **M:N fiber pool** behind `rt.Io` so thousands of lightweight user-space fibers multiplex over a small set of OS threads without blocking cores on socket waits. |
| **`rt.ThreadPool` (CPU / Blocking Pool)** | Multi-core CPU computation (bitstream parsing, hashing, compression, image decode) and blocking syscalls / C-FFI (`SQLite`, `fsync`) | Bounded OS thread pools with priority classes per domain. Heavy CPU work and C-FFI libraries always run on real OS stacks so they never overflow small fiber stacks or starve I/O event loops. |
| **Dedicated RT OS Threads** | Hard/soft realtime ticks (`FramePacedDriver`) | Isolated OS threads driven by a monotonic clock with pre-allocated memory arenas. Never shared with network event loops or blocking pools. |

> **Observability Safety:** Any M:N fiber backend plugged behind `rt.Io` automatically saves and restores the thread-local `ProfilerContext` on every fiber yield, keeping continuous CPU profiling attribution accurate per operator and tenant.

---

## 4. Live Topology Updates (Epochs)

Pipelines are compiled into immutable, versioned **Plans** identified by a monotonic `epoch`. Modifying a running topology does **not** trigger a global stop-the-world pause:

- Each domain applies validated plan diffs at its driver's safe **`mutation_barrier`**:
  - `immutable` — no live changes allowed.
  - `between_runs` — applied before the next batch run (`batch_dag`).
  - `tick_boundary` — applied cleanly between realtime ticks (`frame_paced`), rejecting mutations that would violate `realtime_budget_ns`.
  - `quiescent_point` — applied once in-flight items drain past an inline epoch marker (`streaming`, `actor_loop`).
- Across nodes, remote channels switch epochs cleanly on inline epoch markers without dropping or reordering in-flight items.
