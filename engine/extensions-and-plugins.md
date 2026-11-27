# Extensions (Services) & Composable App Plugins

[← Back to Engine Guide](./README.md)

Parabellum stays small, clean, and app-agnostic by drawing a sharp line between **the Kernel**, **Extensions (Services)** that give the engine superpowers, and **App Plugins** that implement domain logic and compose together into full applications.

---

## 1. Extensions / Services: Giving the Engine Superpowers

An **Extension** (also referred to as a **Service**) plugs into a kernel contract to add reusable platform capabilities—**without ever modifying the kernel**.

| Category | Examples of Extensions / Services | What They Add |
| :--- | :--- | :--- |
| **Inbound Transports & UI** | `http_server`, `grpc_server`, `ws_server`, `tui_inbound` | Expose any pipeline or capability over REST/JSON, gRPC, WebSockets, SSE, or an interactive terminal UI (TUI). |
| **Network & Protocols** | `NetBroker`, `ProtocolDissector`s (HTTP/2, WS, gRPC, GraphQL, SQL, SSH, Redis, Kafka), `TlsTapAdapter` | Controlled outbound egress, TLS management, and multi-protocol L5–L7 observability. |
| **Capture & APM Exporters** | `capture-agent` (L2–L4), `pcapng` (DSB & Upper-PDU), HAR, OTLP, Prometheus, host/PSI `agent` | Wireshark-ready decrypted captures, metrics, traces, and continuous profiling integration. |
| **Persistence & State** | Embedded CAS Artifact Store, WAL journal, SQLite, PostgreSQL, etcd, Kubernetes Lease, `managed_keyed` KV | Durable queues, checkpoints, out-of-core operator state, and HA cluster coordination. |
| **Orchestration & Governance** | `workflow` (durable sagas/timers/`waiting_input`), `Governor` (`QuotaPolicy`), `Placer`, `NodeLink` | Long-running business workflows, distributed rate limiting, cluster scheduling, and encrypted multi-node links. |
| **Isolation & Runtimes** | `sandbox_process` (L1), `wasm` (L2), `oci` (L2), `kubernetes` (L3), `remote_worker`, `vk`/GPU | Sandboxed execution, containerized tools, remote offload, and hardware acceleration. |
| **Shared Utilities** | `archive` (ZIP/CBZ/TAR), `img`, `media/decode` adapter, `Tee` stream fan-out, `StreamVerifier` | Reusable non-domain building blocks shared across multiple apps. |

### Rule of Thumb for Extensions vs. App Plugins
- If a capability is reusable across multiple applications (or provides durability, security, transport, or observability) → **Extension / Service**.
- If it encodes domain-specific logic (a specific website API, a specific media forensic rule set, a specific cloud storage client) → **App Plugin**.

---

## 2. Composable App Plugins: Building Complex Apps From Independent Pieces

In Parabellum, an application is rarely one giant monolithic binary. Instead, **multiple independent App Plugins** can be loaded into the same engine and wired together declaratively through manifests and channels—even when they require completely different schedulers or isolation levels.

### Concrete Example: Realtime Stream-Site Manager + Live Forensic Video Malware Detection

Suppose you want an application that manages live video streams from streaming platforms **and** inspects incoming video streams in real time to detect malicious payloads, steganographic exploits, or corrupted/weaponized bitstreams before forwarding or saving them.

Instead of writing a monolithic app, you compose **two independent App Plugins** plus **standard Extensions**:

```text
  [ Extensions Loaded ]
    • tui_inbound / http_server   (UI & control API)
    • NetBroker + capture/pcapng  (egress, rate limits, optional traffic capture)
    • sandbox_process (L1) / wasm (L2)  (hostile parser isolation)

  [ App Plugin 1: Stream-Site Manager ]           [ App Plugin 2: Video Forensics & Threat Detector ]
  ┌─────────────────────────────────────┐         ┌─────────────────────────────────────────────────┐
  │ Domain A (`streaming` / `rt.Io`)    │         │ Domain B (`streaming` / `L1` sandbox + `L0`)    │
  │ • Manages stream URLs, auth, chat   │         │ • Parses container & H.264/HEVC/AV1 bitstreams  │
  │ • Pulls live video via NetBroker    │         │   inside L1 sandbox (`isolated` network mode!)  │
  │ • Emits live `stream_ref` (`shm_ring`)        │ • Scans NALUs / metadata / anomalies in realtime│
  └──────────────────┬──────────────────┘         └────────────────────────┬────────────────────────┘
                     │                                                     │
                     │   Boundary Channel (`stream_ref`, `Tee` fan-out,    │
                     │   `drop_oldest` or backpressure-coupled)            │
                     └────────────────────────►────────────────────────────┤
                                                                           │
                                        ┌──────────────────────────────────┴──────────────────┐
                                        ▼                                                     ▼
                          [ Clean Stream Forward ]                             [ Alert / Quarantine ]
                          Domain C (`FramePacedDriver` RT                      Publishes `security.alert`
                          playback or local CAS recording)                     to TUI/HTTP + triggers
                                                                               `StreamCancel` upstream!
```

### Why This Composition Works So Cleanly
1. **Zero Coupling Between Plugins:** The *Stream-Site Manager* plugin does not import or know about the *Video Forensics* plugin. It simply publishes a typed `stream_ref` on its output port; the pipeline manifest wires it through a `Tee` operator into the forensics plugin.
2. **Mixed Isolation Levels:** The *Stream-Site Manager* runs with `egress` network access via `NetBroker`, while the *Video Forensics* bitstream parser runs in **`L1` (`sandbox_process`)** or **`L2` (`wasm`)** with **`isolated`** network mode—so even a zero-day exploit inside a weaponized video frame cannot escape the sandbox or make outbound network calls.
3. **Instant Reaction (`StreamCancel`):** If the forensic plugin detects a malicious payload mid-stream, it publishes an alert to the `tui_inbound` / `http_server` extension **and** sends a bidirectional `StreamCancel(threat_detected)` upstream, immediately stopping the download and cutting off the live playback domain.
4. **Zero-Copy Performance:** Video bytes flow from Plugin 1 to Plugin 2 over a lock-free `shm_ring` (`stream_ref`) without disk round-trips or buffer copies, while the user monitors everything live in the TUI or web UI provided by standard extensions.
