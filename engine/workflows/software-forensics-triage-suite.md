# E2E Workflow: Automated Software Forensics & Supply-Chain Triage Suite

[← Back to Example Workflows](./README.md) · [Engine Guide](../README.md)

This walkthrough demonstrates a **reproducible, air-gap-capable (`Cell D0`) to cluster-scale (`D1–D3`) defensive software forensics pipeline** for enterprise SOCs, CERTs, and supply-chain security teams. It ingests untrusted software artifacts (APKs, ELF/PE/Mach-O executables, archives, documents, container images), runs hermetic static triage + isolated dynamic behavioral observation, and emits cryptographically signed threat-intelligence dossiers (STIX 2.1 / SARIF / `pcapng` DSB) with **zero kernel modifications**.

---

## 1. Dual-Domain Defense-in-Depth Architecture

Static inspection and dynamic detonation never share an Execution Domain or network policy ([Domains & Concurrency](../domains-and-concurrency.md)):

| Domain | Paradigm | Isolation | `network_mode` | Determinism | Purpose |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **`static_triage`** | `graph_batch` | `L1` (`sandbox_process`) / `L2` (`wasm`) | **`isolated`** (0 sockets) | `bit_exact` | Unpacking, format metadata (APK/ELF/PE/Mach-O), certs/SBOM, YARA rules, entropy/packer detection, static IOC extraction |
| **`dynamic_sandbox`** | `graph_batch` | `L3` (microVM / `vsock`) | **`egress`** (strictly via `NetBroker` lab sinkhole) | `nondeterministic` | Controlled execution, syscall/FS/process behavioral trace (`services/sandbox`), L2–L7 `capture-agent` + `ProtocolDissector` + `pcapng` DSB |

---

## 2. Declarative YAML Blueprint (`pipeline.w9_artifact_triage.yaml`)

```yaml
pipeline:
  name: software_forensics_triage_suite
  domains:

    # ── Domain 1: Hermetic Static Triage (zero network, bit-exact) ────────────
    static_triage:
      paradigm: graph_batch
      policy:
        determinism: bit_exact
        provenance: full
        isolation_min: L1               # hostile parsers isolated in L1/L2
        network_mode: isolated          # zero inbound/outbound network access
        capture: off
      datasources:
        intake_cas:
          role: source
          driver: file_store
        evidence_cas:
          role: sink
          driver: file_store
      steps:
        classify_and_unpack:
          operator: sec/format_unpacker # APK, ELF, PE, Mach-O, ZIP/TAR, OCI layers
          input_from: intake_cas
          on_poison: quarantine_dlq     # corrupted/zip-bomb samples quarantined cleanly
        extract_manifest_sbom:
          operator: sec/metadata_sbom   # permissions, certs, imported libs, SBOM
        yara_and_ioc_scan:
          operator: sec/yara_ioc_engine # pinned YARA ruleset digest + entropy/packer flags
        static_report:
          operator: sec/static_scorer
          output_to: evidence_cas

    # ── Domain 2: Dynamic Behavioral Detonation (L3 microVM + L2-L7 Capture) ──
    dynamic_sandbox:
      paradigm: graph_batch
      policy:
        determinism: nondeterministic
        provenance: full
        isolation_min: L3               # hardware/microVM isolation via vsock
        network_mode: egress            # strictly routed through NetBroker lab sinkhole
        capture: full                   # requires elevated capture.full_dsb capability + audit
        capture_wire: required          # mandates Plane 1 capture-agent
        capture_attribution_cgroup: true
      networks:
        lab_sinkhole:
          mode: egress
          block_private_ranges: true
          allow_rules:
            - host: "*.lab-sinkhole.internal"
      steps:
        detonate_sample:
          operator: sec/microvm_runner
          networks: [lab_sinkhole]
          config:
            timeout_sec: 120
            sandbox_telemetry:          # services/sandbox (seccomp-notify / eBPF tracepoints)
              trace_syscalls: true
              trace_fs_access: true
              trace_child_procs: true
              stream_to_cas: true       # never raw syscall events on EventBus
        correlate_dossier:
          operator: sec/threat_dossier_builder # merges static + behavioral + net.proto.* + pcapng DSB
          output_to: evidence_cas       # STIX 2.1 + SARIF + encrypted pcapng with legal_hold
```

---

## 3. End-to-End Execution Flow

```mermaid
flowchart TD
    IN["Untrusted Artifact\nAPK / ELF / PE / Archive"] --> CAS["CAS Intake (artifact_ref)\nSHA-256 + legal_hold pin"]
    CAS --> PF["Pre-Flight Validation\nisolated static / L3 dynamic / capture.full_dsb"]
    PF --> D1["Domain 1: static_triage (L1/L2, isolated, bit_exact)"]
    D1 --> S1["Unpack + Metadata/Certs/SBOM"]
    D1 --> S2["YARA + Entropy + Static IOCs"]
    S1 & S2 --> SR["Static Verdict (artifact_ref)"]
    SR -->|"escalate to dynamic"| D2["Domain 2: dynamic_sandbox (L3 microVM)"]
    D2 --> SB["services/sandbox Telemetry\nsyscalls, FS, child procs -> CAS"]
    D2 --> NB["NetBroker Sinkhole (Plane 2)\nProtocolDissector + NSS Key Log"]
    NB --> CA["capture-agent (Plane 1, L2-L4)\nAF_PACKET/eBPF -> pcapng + DSB"]
    SR & SB & CA --> DOS["Signed Threat Dossier\nSTIX 2.1 / SARIF / pcapng + Provenance"]
    DOS --> UI["SOC Analyst TUI / Desktop / SIEM\nipc_local / webview_bridge / OTLP"]
```

### Key Guarantees for Security & Compliance Teams
1. **Strict Hostile-Parser Containment:** Malformed APKs, ELF/PE binaries, or ZIP bombs execute inside `L1`/`L2` sandboxes with `network_mode: isolated` and cgroup limits; crashes route cleanly to `on_poison: quarantine_dlq`.
2. **Unified Behavioral + Network Forensics:** During `L3` microVM detonation, `services/sandbox` streams syscall, filesystem, and child-process traces directly to CAS while Two-Plane capture (`capture-agent` + `NetBroker`) produces a Wireshark-ready, encrypted `pcapng` with Decryption Secrets Blocks (DSB).
3. **Verifiable Provenance & `pb replay`:** Every dossier embeds immutable CAS digests of the input artifact, pinned YARA ruleset, unpacker/runner versions, and `PlanIR` epoch, plus hash-chained audit logs and `legal_hold` pins.
4. **Air-Gapped `Cell D0` to SOC Cluster (`D1–D3`):** Runs identically on an offline air-gapped workstation (controlled via `ipc_local`/`webview_bridge` with zero open TCP ports) or scales across a multi-node SOC cluster with `data_residency` placement constraints.

---

## 4. Related Guides
- [Execution Backends & Isolation Levels](../backends-and-isolation.md)
- [Network Plane, Middlewares & Observability](../network-and-observability.md)
- [Execution Domains & Concurrency](../domains-and-concurrency.md)
- [Developer Ergonomics: Datasources & Codegen](../developer-ergonomics.md)
