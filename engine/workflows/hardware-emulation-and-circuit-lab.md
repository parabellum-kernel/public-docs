# E2E Workflow: Cloud Hardware Emulation & Interactive Electronics Lab

[← Back to Example Workflows](./README.md) · [Engine Guide](../README.md)

This walkthrough demonstrates a **multi-tenant web platform** (store + catalog + live hardware simulation) that runs both **realtime console/architecture emulation** (e.g., Game Boy, PS2) and **educational electronics labs** (e.g., an Arduino Uno R3 wired to virtual circuits, LEDs, sensors, and an oscilloscope)—with **zero kernel modifications**, deterministic save-states/rewind, and strict `L2` sandboxing for user-uploaded firmware and third-party cores.

---

## 1. Three-Domain Architecture

A web-hosted hardware simulator mixes three incompatible execution profiles that Parabellum isolates into **three Execution Domains** coupled via lock-free boundary channels ([Domains & Concurrency](../domains-and-concurrency.md)):

| Domain | Paradigm / Driver | Isolation | `network_mode` | Responsibility |
| :--- | :--- | :---: | :---: | :--- |
| **`store_catalog`** | `graph_batch` + Service hot path | `L1` | `duplex` (HTTP/WS) | Store/catalog DB (`schemas.yaml`), IAM `Interceptor`, CAS `artifact_ref` for cores, firmware & save-states |
| **`sim_core_rt`** | `frame_paced` (`zero_alloc_hotpath`) | `L2` (`wasm`) / `L1` | **`isolated`** (0 sockets) | 60 Hz cycle-accurate CPU/MCU + circuit solver, `opaque_blob` instant save-states & rewind |
| **`browser_io`** | `streaming` (`rt.Io`) | `L1` | `ingress` (WS / WebRTC) | `latest_only` boundary channels, `stream_ref` (`interactive`) video/audio/oscilloscope, instant `StreamCancel` on tab close |

---

## 2. Declarative YAML Blueprint (`pipeline.hw_sim_platform.yaml`)

```yaml
pipeline:
  name: hardware_emulation_and_circuit_lab
  domains:

    # ── Domain 1: Store, Catalog & Firmware/Core Registry ─────────────────────
    store_catalog:
      paradigm: graph_batch
      policy:
        determinism: nondeterministic
        isolation_min: L1
        network_mode: duplex
      datasources:
        catalog_db:
          role: duplex
          driver: postgres            # auto-DDL + seeds + QueryFingerprinter
        assets_cas:
          role: duplex
          driver: file_store          # verified cores, student firmware (.hex/.elf), save-states
      steps:
        compile_student_firmware:
          operator: edu/avr_gcc_builder
          policy_override:
            isolation_min: L2         # untrusted student C/C++ compiled with zero network
            network_mode: isolated
          output_to: assets_cas

    # ── Domain 2: Realtime Simulation Core (60 Hz, zero-alloc, isolated) ──────
    sim_core_rt:
      paradigm: frame_paced
      policy:
        determinism: bit_exact        # deterministic replay & debugging
        isolation_min: L2             # WASM sandbox for third-party cores & student firmware
        network_mode: isolated        # simulator cores NEVER touch the network
        realtime_budget_ns: 16666666  # 60 Hz tick ceiling
      steps:
        hardware_step:
          operator: sim/arch_or_circuit_core # e.g., gb_core.wasm, ps2_core, arduino_uno_spice.wasm
          state:
            mode: opaque_blob         # CoW state -> instant save-states & rewind
            checkpoint_interval_ms: 5000

    # ── Domain 3: Browser Streaming & Input Gateway ───────────────────────────
    browser_io:
      paradigm: streaming
      policy:
        isolation_min: L1
        network_mode: ingress
      steps:
        session_gateway:
          operator: net/session_mux
          stream_spec:
            direction: uni
            ownership: exclusive_1to1
            durability: ephemeral
            io_model: async_poll
            priority: interactive

  boundary_channels:
    sim_to_browser_frame:
      from: sim_core_rt.hardware_step
      to: browser_io.session_gateway
      overflow: latest_only           # slow browser NEVER stalls the 60 Hz simulation loop
      delivery: local                 # zero-copy shm_fd / dmabuf_fd on same node
    browser_to_sim_input:
      from: browser_io.session_gateway
      to: sim_core_rt.hardware_step
      partition: key_partitioned      # routes inputs to the owning session
      overflow: drop_oldest
```

---

## 3. End-to-End Runtime Flow

```mermaid
flowchart TD
    WEB["Browser Frontend\nStore UI · Canvas/WebRTC · Breadboard & Oscilloscope"] -->|"HTTP/REST"| CAT["Domain 1: store_catalog\nPostgres + CAS artifact_ref + IAM"]
    CAT -->|"loads verified core & firmware digest"| SIM["Domain 2: sim_core_rt (FramePacedDriver)\nL2 WASM · isolated · 60 Hz zero-alloc\nGB/PS2 Core OR Arduino Uno R3 + Circuit Solver"]
    WEB <-->|"WS / WebRTC interactive"| IO["Domain 3: browser_io (StreamingDriver)\nrt.Io · key_partitioned by session_id"]
    IO -->|"browser_to_sim_input: gamepad, switches, pots"| SIM
    SIM -->|"sim_to_browser_frame (latest_only): video/audio or GPIO/voltages"| IO
    SIM -->|"opaque_blob snapshot"| CAS["CAS Artifact Store\nSave-States · 30s Rewind · pb replay"]
```

### Key Architectural Highlights
- **Zero-Stall Realtime Decoupling:** `sim_to_browser_frame` uses `latest_only` across a boundary channel so a laggy browser never slows down the 60 Hz emulator or Arduino/SPICE clock.
- **Instant Save-States, Rewind & `pb replay`:** `opaque_blob` CoW snapshots persist CPU registers, RAM, and circuit states to CAS asynchronously—enabling 30-second rewind, shareable classroom save-states, and `bit_exact` local replay.
- **Safe Multi-Tenant Execution (`L2` WASM):** Third-party emulator cores and student-submitted Arduino firmware execute inside `L2` sandboxes with `network_mode: isolated`.
- **Cloud Web or Local Desktop (`Cell D0`):** The exact same cores run in a cloud cluster over WebSocket/WebRTC **or** locally in `parabellum-desktop` over `webview_bridge` / `in_process` with zero sockets.

---

## 4. Related Guides
- [Execution Domains & Concurrency](../domains-and-concurrency.md)
- [Schedulers & Execution Drivers](../schedulers.md)
- [Execution Backends & Isolation Levels](../backends-and-isolation.md)
- [State, Checkpointing (ABS) & Persistence](../state-and-checkpointing.md)
