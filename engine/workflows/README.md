# End-to-End Example Workflows

[← Back to Engine Guide](../README.md)

These end-to-end (E2E) workflow blueprints show how Parabellum's declarative YAML manifests, Pre-Flight validation, Execution Domains, sandboxing, transport tiers, and observability assemble into real-world applications—with **zero kernel modifications**.

| Workflow | Domain | Highlights |
| :--- | :--- | :--- |
| **[Heterogeneous 2-PC AI Training (RTX 3070 Ti + RX 570)](./heterogeneous-2pc-ai-training.md)** | Distributed AI (`W6`) | Mixed NVIDIA + AMD GPUs over home LAN (`nodelink_ring`), ~4:1 `adaptive_weighted` batch balancing, 3-layer thermal protection (`power1_cap`, `hwmon`, elastic park), `FlightRecorder`, and hot-pluggable `L1`/`L2` `ModelTap` researcher probes |
| **[Automated Software Forensics & Supply-Chain Triage Suite](./software-forensics-triage-suite.md)** | Defensive Security / SOC (`W9`) | Dual-domain architecture: air-gap-ready `bit_exact` static triage (`L1`/`L2`, `network_mode: isolated`) + `L3` microVM dynamic behavioral observation (`services/sandbox` trace + L2–L7 `pcapng` DSB), signed STIX/SARIF dossiers, and `pb replay` |
| **[Cloud Hardware Emulation & Interactive Electronics Lab](./hardware-emulation-and-circuit-lab.md)** | Realtime Simulation & EdTech (`W4` / `W12`) | Three-domain composition: web store/catalog (`schemas.yaml` + Postgres + CAS), 60 Hz `FramePacedDriver` (`L2` WASM, `isolated`, `bit_exact`) for console cores or Arduino Uno R3 + circuit solvers, `latest_only` browser streaming, and instant `opaque_blob` save-states/rewind |
