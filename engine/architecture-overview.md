# High-Level Architecture Overview: Putting It All Together

[← Back to Engine Guide](./README.md)

This page provides a **bird's-eye view** of a running Parabellum application—showing how **transport frontends**, **external producers (Beats/agents)**, **Execution Domains**, **data & telemetry buses**, **Extensions (Services)**, **Persistence Drivers**, and **App Plugins** connect around the kernel.

---

## 1. End-to-End Runtime Architecture Diagram

```text
  ========================================= ENTRY & EXTERNAL PRODUCERS =========================================

  [ Transport Frontends (Inbound Extensions) ]               [ External Producers / Beats (`agent` role) ]
  ┌──────────────────────────────────────────┐               ┌───────────────────────────────────────────┐
  │ • CLI / Headless Daemon (UDS / IPC)      │               │ • Host / cgroup v2 PSI Beats              │
  │ • TUI (`tui_inbound` terminal UI)        │               │ • Log / File-Watcher / Webhook Producers  │
  │ • Desktop WebView (`parabellum-desktop`) │               │ • L2–L4 Wire `capture-agent` (Plane 1)    │
  │ • HTTP / REST · gRPC · WebSocket · SSE   │               │ • External Job / Event Collectors         │
  └────────────────────┬─────────────────────┘               └─────────────────────┬─────────────────────┘
                       │                                                           │
                       v                                                           │
          [ App-Configured `Interceptor` Chain ]                                   │
          (Custom App Middlewares + Opt-In Services:                               │
           rate_limit, authn/authz, audit, tracing)                                │
                       │                                                           │
                       v                                                           v
  ======================================= PARABELLUM KERNEL (CORE) =============================================
  ┌────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
  │                                  Pre-Flight Validator & Plan Compiler                                      │
  │                     (Validates Manifests, PolicyProfiles, Isolation & Network Modes)                       │
  ├────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
  │                                                                                                            │
  │  ┌── Execution Domain A ───────┐   ChannelBus (`data`)   ┌── Execution Domain B ───────┐                   │
  │  │ Driver: streaming / dag     │   (lock-free boundary:  │ Driver: FramePaced / GPU    │                   │
  │  │ Substrate: rt.Io / Pool     ├── `inline_bytes`,       │ Substrate: RT Thread / `vk` │                   │
  │  │ Operators: App Plugin 1     │   `stream_ref` shm_ring,│ Operators: App Plugin 2     │                   │
  │  │ Isolation: L0 / L1 / L2     │   `artifact_ref` CAS)   │ Isolation: L0 / L1 / L3     │                   │
  │  └──────────────┬──────────────┘                         └──────────────┬──────────────┘                   │
  │                 │                                                       │                                  │
  │                 └──────────────────────────┬────────────────────────────┘                                  │
  │                                            │                                                               │
  │         ┌──────────────────────────────────┴───────────────────────────────────┐                           │
  │         v                                                                      v                           │
  │  [ Unified Bus Fabric — `event` Profile ]               [ Dedicated High-Rate Zero-Copy Paths ]            │
  │  • Lifecycle, metrics_tick, alerts, `net.proto.*`       • Raw L2–L4 packets (capture-agent -> CAS)         │
  │  • Non-blocking; atomic zero-cost when unsubscribed     • TLS `ProfilerContext` (read by eBPF/perf)        │
  │  • Feeds TUI, WebView, OTLP, Prometheus, Audit          • NEVER traverses the general `event` bus          │
  └───────────────────┬────────────────────────────────────────────┬──────────────────────────┬────────────────┘
                      │                                            │                          │
                      v                                            v                          v
  ==================================== EXTENSIONS, DRIVERS & EXTERNAL I/O ======================================

  [ Outbound Network (`NetBroker`) ]      [ Persistence & Storage Drivers ]     [ Telemetry & Capture Exporters ]
  ┌────────────────────────────────┐      ┌───────────────────────────────┐     ┌───────────────────────────────┐
  │ • Enforces `networks:` ACLs    │      │ • `ClusterStore` (embedded,   │     │ • OTLP / Prometheus / JSONL   │
  │ • App outbound middlewares     │      │   Postgres, etcd, K8s Lease)  │     │ • `pcapng` (DSB + Upper-PDU)  │
  │ • `Governor` quota leases      │      │ • CAS Artifact Store (blobs)  │     │ • HAR exporter                │
  │ • Declarative REST/gRPC/WS     │      │ • SQLite / Postgres / NoSQL   │     │ • External Profilers (Parca,  │
  │ • Off-hot-path Dissectors L5–7 │      │   (auto-DDL, seeds, queries)  │     │   Pyroscope, OTel eBPF)       │
  │ • `NodeLink` (cluster peers)   │      │ • `file_store` / `ssh_store`  │     │ • Live TUI / WebView streams  │
  └────────────────────────────────┘      └───────────────────────────────┘     └───────────────────────────────┘
```

---

## 2. How Buses & Telemetry Paths Work Together

Parabellum deliberately separates **data movement**, **observational telemetry**, and **ultra-high-rate diagnostics** so observability never degrades application performance:

| Path | What Flows Through It | Guarantees & Backpressure |
| :--- | :--- | :--- |
| **`ChannelBus` (`data` profile)** | Pipeline `Item`s, `stream_ref` handles (`shm_ring`), `artifact_ref` pointers, and in-band **ABS** checkpoint barriers. | Strictly FIFO per channel/lane; explicit `push_credit` / `pull_demand` and `local` / `lossy` / `durable` delivery. |
| **`ChannelBus` (`control` class)** | Commands, topology `epoch` transactions, `input_required` pauses, and shutdown signals. | Always lossless and prioritized; never starved by bulk data. |
| **Unified `event` Bus (Telemetry)** | Aggregated `metrics_tick`, lifecycle events, security alerts, `net.proto.*` summaries, and `net.wire.summary`. | Non-blocking, observational fan-out; feeds TUI, Desktop WebView, OTLP, and Prometheus. Zero-cost atomic skip when no subscriber is attached. |
| **Bypass Rings (Zero-Copy)** | Raw L2–L4 wire packets (`capture-agent`) and per-sample CPU stacks (`ProfilerContext` TLS). | Completely outside the `event` bus to avoid saturating worker CPUs at multi-Gbps or high sampling rates. |

---

## 3. External Producers & Beats (`agent` Role)

Just like **Elasticsearch Beats** ship lightweight telemetry or events from edge machines into a central pipeline, Parabellum supports **outbound-only external producers** running under the `agent` node role (or connecting via inbound transports):

- **Infrastructure & PSI Beats:** Lightweight collectors shipping CPU/RAM/IOPS and Linux cgroup v2 Pressure Stall Information (PSI) to `infra.host.metrics` (also consumed by the `Placer` for saturation-aware scheduling).
- **Wire Capture Agents:** Isolated privileged `capture-agent` processes writing filtered L2–L4 segments to CAS and publishing flow summaries (`net.wire.summary`).
- **Domain Collectors & Watchers:** External folder watchers, RSS/webhook pollers, or remote job feeders pushing work envelopes into a daemon or cluster gateway without needing voting rights or full worker footprints.

---

## 4. How Services, Drivers & Plugins Assemble Into a Real Application

A real Parabellum application is assembled declaratively from **four independent building blocks** wired around the same unchanged kernel:

```text
  Your Application Manifest (`pipeline.yaml` + `schemas.yaml` + `capabilities.yaml`)
     │
     ├── 1. Frontends & Extensions (Services)
     │      Choose how users & systems interact: `cli`, `tui_inbound`, `desktop-webview`,
     │      `http_server`, `grpc_server`, `NetBroker`, `pcapng`, `workflow`, `Governor`.
     │
     ├── 2. Persistence & Protocol Drivers
     │      Choose where state & data live: `memory`, `sqlite`, `postgres`, `file_store`,
     │      `ssh_store`, `rest_api`, `grpc_api`, `ws_stream` (auto-bootstrapped from schemas).
     │
     ├── 3. App Plugins (Operators)
     │      Load one or more independent operator bundles (e.g., Stream-Site Manager +
     │      Realtime Video Forensics + Manga Cataloger), each declaring its own isolation
     │      (`L0–L3`) and network mode (`isolated` by default).
     │
     └── 4. External Producers / Beats (Optional)
            Attach lightweight `agent` collectors or remote nodes over `NodeLink` to scale
            from a single desktop app to a distributed cluster with zero code changes.
```

### Example: Same Kernel, Three Very Different Apps
1. **Desktop Media Analyzer:** `desktop-webview` or `tui_inbound` + `sqlite` (auto-initialized from `schemas.yaml`) + `L1`/`L2` isolated video parser plugins + `isolated` network mode (zero sockets).
2. **Live Streaming Security Proxy:** `http_server` + `tui_inbound` + `NetBroker` (`duplex`) + Stream-Site Manager plugin (`rt.Io`) + Realtime Video Forensics plugin (`L1` sandbox over `shm_ring`) + `FramePacedDriver` playback domain + `pcapng` export.
3. **Distributed Multi-Tenant VFS / API Platform:** `gateway` nodes (`http`/`grpc` + opt-in `authn`/`authz`/`audit` middlewares) + `worker` nodes + `storage` nodes (CAS) + HA `ClusterStore` (PostgreSQL/etcd) + `agent` Beats for PSI/OTLP/capture.
