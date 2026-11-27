# Network Plane, Middlewares & Observability

[← Back to Engine Guide](./README.md)

Network connectivity, security enforcement, packet/protocol observability, and runtime APM profiling live in **pluggable Extensions** backed by near-zero-overhead kernel hooks.

---

## 1. Network Adapters & Traffic Modes

Every application, domain, or plugin declares its network posture explicitly. The engine enforces traffic directionality at the adapter and broker boundaries so no component can silently open unauthorized sockets:

| Network Mode | Behavior | Typical Use Cases |
| :--- | :--- | :--- |
| **`isolated`** | **Zero network access.** No inbound listeners and no outbound egress capabilities granted (`net.connect` denied). | Offline forensic analyzers, deterministic media decoders, untrusted `L1`/`L2` parsers |
| **`ingress`** | Accepts inbound requests through registered inbound transport extensions (HTTP/gRPC/WS, TUI, CLI) routed through the `Interceptor` chain, with **outbound egress blocked**. | Pure API/compute services, local UI/TUI controllers, air-gapped query gateways |
| **`egress`** | Outbound-only connectivity enforced strictly through **`NetBroker`** (DNS recording, capability checks, TLS, quota leases); exposes no listening ports. | Downloaders, cloud sync workers (S3/GDrive/SFTP), outbound-only `agent` telemetry collectors |
| **`duplex`** | Both inbound transport listeners and outbound `NetBroker` egress enabled, each governed by its own policies, quotas, and interceptors. | Gateways, distributed VFS nodes, live streaming ingest/egress proxies, multi-node cluster peers |

---

## 2. Composable Middleware (`Interceptor`) Chain & Optional Security

The kernel provides the **`Interceptor` pipeline mechanism**—but **no middleware is mandatory**. **The application is in control**: its manifest declares which middlewares to activate (both reusable ones provided by Extensions/Services and custom ones written by the app itself) and in what order, on both inbound transports and outbound `NetBroker` calls.

```text
  Crawling / Local App:   Call ──► [ rate_limit ] ──► [ app: cookie_jar / user_agent ] ──► [ retry ] ──► Handler
  Multi-Tenant Gateway:   Call ──► [ authn ] ──► [ authz ] ──► [ rate_limit ] ──► [ app: hmac ] ──► [ audit ] ──► Handler
```

- **App-Defined Middlewares:** Apps can plug in custom middlewares directly (e.g., crawler politeness/headers, HMAC/webhook signing, payload normalization, custom caching, or domain-specific retries) without modifying Core or Services.
- **Opt-In Security Extensions:** When an app enables security extensions, it gets ready-made middlewares out of the box:
  - **Two-Level Grants (`authn` / `authz`):** Coarse *Session Grants* checked once at `open()`; attenuated *Handle Grants* carrying an EdDSA signature, expiry, and control-plane revocation epoch (`rev_epoch`) for fast, revocable high-rate I/O.
  - **Secrets & Tamper-Evident Audit:** AEAD-encrypted secrets leased sealed to target node keys (auto-redacted from logs/captures) and per-node hash-chained audit logs.
- **Distributed Quota Leases (`Governor`):** Optional rate-limiting middleware coordinating `node:` and `cluster:` scopes via short quota leases (`1–5 s`) with adaptive `429`/`Retry-After` feedback and pluggable `QuotaPolicy` strategies (default: EWMA demand-weighted Weighted Fair scheduling).
- **Cluster Transport (`NodeLink`):** Node-to-node traffic runs over a priority/credit-multiplexed transport (`control`, `interactive`, `bulk`) using `Noise_XX_25519_ChaChaPoly_SHA256` by default (pure Zig crypto, zero third-party deps) with an optional `mTLS`/SPIFFE adapter.

---

## 3. Two-Plane OSI Network Observability (L2–L7)

To provide Wireshark-grade visibility from raw Ethernet/TCP frames up to decrypted HTTP/gRPC/SQL/SSH payloads—**without** giving the kernel root privileges or coupling it to a single protocol—capture operates on two cooperating planes:

```text
  ┌───────────────────────── PLANE 1: WIRE PLANE (L2–L4) ──────────────────────────┐
  │  Isolated privileged `capture-agent` (never holds privileges in Core/workers)  │
  │  Pluggable WireCaptureBackend (Linux AF_PACKET / eBPF cgroup attribution)      │
  │  Kernel BPF filter ──► Zero-copy ring ──► Local Segment CAS (NEVER on bus)     │
  │  Publishes ONLY `net.wire.summary` & anomalies (retransmits, resets, RTT)      │
  └───────────────────────────────────────┬────────────────────────────────────────┘
                                          │
                                          ▼  Merged on export via DSB
                                 [ pcapng Exporter ]
                                          ▲
                                          │  Ephemeral TLS keys (NSS Key Log)
  ┌──────────────────────── PLANE 2: SESSION & APP PLANE (L5–L7) ──────────────────┐
  │  `NetBroker` (single egress, DNS, quotas, outbound TLS, principal/TraceContext)│
  │  Non-blocking lossy tap ──► `ProtocolDissector` SPI (L1 sandbox for untrusted) │
  │  HTTP/1.1 · HTTP/2 · WS · gRPC · GraphQL · SSH · PostgreSQL · Redis · Kafka    │
  │  Publishes OpenTelemetry-aligned `net.proto.<name>` events (redacted by policy)│
  └────────────────────────────────────────────────────────────────────────────────┘
```

- **Plane 1 (L2–L4, Linux Tier-1):** Runs in a minimal, separate `capture-agent` process (`af_packet_v3` baseline, `ebpf` for cgroup-level multi-tenant attribution). On Windows and macOS desktops, capture degrades cleanly to unprivileged Plane 2 Upper-PDU mode without requiring admin rights or bundled Npcap drivers.
- **Plane 2 (L5–L7, Cross-OS):** `NetBroker` feeds a bounded, non-blocking tap to pluggable **`ProtocolDissector`** extensions (running in `L1` sandboxes for hostile binary protocols) and exports ephemeral TLS secrets (NSS Key Log) over a capability-gated channel. External binaries route egress through `NetBroker` by default (with an optional `TlsTapAdapter` SPI for Linux eBPF `uprobes`).
- **Unified `pcapng` & HAR Export:** At **`capture: full`** (requires elevated `capture.full_dsb` capability and audit), combines Plane 1 wire frames with Plane 2 TLS keys using **Decryption Secrets Blocks (DSB)**, including nanosecond timestamps, drop statistics, and clock uncertainty. At **`capture: headers_redacted`**, DSB keys are **never** attached to encrypted Plane 1 wire frames (since AEAD ciphertext cannot be redacted in place); exports emit redacted Upper-PDU plaintext (with rolling chunk-boundary secret redaction) or unkeyed L2–L4 wire frames for TCP/RTT diagnostics.
- **Privacy-by-Default:** Capture defaults to **`off`**. When enabled without an explicit tier, it defaults to **`headers_redacted`** (auto-masking `Authorization`, cookies, token params, and active secrets) with bounded retention TTLs and encrypted, audit-logged CAS exports.

---

## 4. Built-In Low-Overhead APM & Telemetry Hooks

Core does **not** embed an APM backend; instead, it exposes five near-zero-cost runtime hooks consumed by external exporters (OTLP, Prometheus, Parca, Pyroscope, OpenTelemetry eBPF Profiler):

1. **Native Memory Tracking (`rt.InstrumentedAllocator`):** Exploits Zig's explicit allocator passing to track exact thread-local live bytes, peak usage, alloc/free rates, and domain-teardown leaks per `(tenant, domain, component)` (`< 2 ns` overhead; optional `sampled_stacks` mode for allocation profiling).
2. **Continuous Profiling (`ProfilerContext` TLS):** A 64-byte cache-line-aligned lock-free SeqLock struct updated on operator transitions, read asynchronously by external `perf`/eBPF profilers alongside production frame pointers and split DWARF debuginfo.
3. **Dynamic Probes (`rt.probe`):** Emits static ELF USDT probes on Linux (compiling to a single `NOP` when inactive) for zero-restart production `uprobes`, and compiles to a zero-instruction no-op on Windows/macOS (extensible to ETW/`os_signpost`).
4. **Distributed Tracing & Cost Attribution:** W3C `TraceContext` + HLC propagate automatically across `Item`, `StreamOpen`, `NodeLink`, `RunnerProtocol`, and `Interceptor` boundaries alongside pervasive `tenant_id` and `workload_id` tags.
5. **Data Stream & DB Telemetry:** Lock-free consumer lag, queue-wait histograms, credit starvation counters, mandatory SQL query fingerprinting, and out-of-core host/cgroup v2 PSI metrics via the `agent` node role.
