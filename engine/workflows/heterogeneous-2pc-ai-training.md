# E2E Workflow: Heterogeneous AI Training Across 2 PCs (RTX 3070 Ti + RX 570 8GB)

[← Back to Example Workflows](./README.md) · [Engine Guide](../README.md)

This walkthrough demonstrates how to go from a **declarative YAML manifest** to **distributed AI training/fine-tuning** across two heterogeneous consumer PCs—solving three real-world constraints without touching the kernel: **mixed NVIDIA + AMD GPUs**, **~4:1 compute asymmetry**, and **strict thermal protection on a server with limited airflow**.

---

## 1. Hardware Topology & Challenges

| Node | Cluster Role | GPU / Compute | VRAM | Primary Constraint |
| :--- | :--- | :--- | :---: | :--- |
| **PC 1 (`node-workstation`)** | `voter`, `gateway`, `worker` (`rank 0`) | NVIDIA RTX 3070 Ti (Ampere, ~21.7 TFLOPS FP32) | 8 GB | Standard cooling |
| **PC 2 (`node-server`)** | `worker`, `agent` (`rank 1`) | AMD Sapphire RX 570 (Polaris, ~5.1 TFLOPS FP32) | 8 GB | **Limited airflow** (CPU cooler + rear exhaust fan only; cannot sustain 150W TDP continuously) |
| **Link** | Home LAN | 1 Gbps / 2.5 Gbps Ethernet (~115–280 MB/s) | — | No NVLink or InfiniBand |

### How Parabellum Solves These Constraints

1. **Mixed NVIDIA + AMD GPUs (no NCCL/RCCL):**
   - NCCL is NVIDIA-only and RCCL is AMD-only. Parabellum runs **`CollectiveBackend: nodelink_ring`** (T0 ring-AllReduce over encrypted `NodeLink`) paired with a vendor-agnostic compute backend (**Vulkan-Compute** or per-node native CUDA/Vulkan exchanging gradients via `BufferHandle`). See [GPU & Heterogeneous Computing](../gpu-and-heterogeneous.md).
2. **~4:1 Compute Asymmetry Without Stragglers:**
   - Equal-batch DDP (`32 + 32`) leaves the 3070 Ti idle 75% of the time waiting for the RX 570.
   - Parabellum's **`adaptive_weighted` micro-batching** splits a global batch of 64 proportionally to effective throughput (e.g., **52 samples on PC 1 / 12 samples on PC 2**) and performs a sample-weighted `AllReduce`:
     $$\bar{g} = \frac{n_0 \cdot g_0 + n_1 \cdot g_1}{n_0 + n_1}$$
     The resulting gradient is **mathematically identical** to uniform DDP while keeping the 3070 Ti fully utilized.
3. **3-Layer Thermal Protection on PC 2:**
   - **Hardware power cap (`power1_cap`):** `services/agent` caps the RX 570 via Linux `sysfs` (`80–85 W` instead of `150 W`), cutting heat output nearly in half.
   - **Closed-loop thermal throttling:** `services/agent` publishes `hwmon` temperatures (`infra.host.thermal`). Above `70–76 °C`, `Governor` applies GPU duty-cycling and shifts micro-batch weight toward PC 1 automatically (`52/12 → 56/8 → 60/4`).
   - **Elastic park safety cutoff:** Above `82 °C`, PC 2 drains its current step and parks (`elastic_resize` to `world_size = 1`). **PC 1 continues training uninterrupted**, and PC 2 rejoins automatically once it cools below `65 °C`.
4. **1 Gbps LAN Efficiency:**
   - Gradient accumulation (`sync_every_micro_steps: 16`) + FP16 LoRA adapters (~10–50 MB) ride `NodeLink`'s `bulk` priority class without ever starving `control` heartbeats or leases.

---

## 2. Declarative YAML Configuration

### 2.1 Server Node Thermal Profile (`node-server.yaml`)

```yaml
node:
  id: node-server
  roles: [worker, agent]
  node_trust: standard
  labels:
    gpu_vendor: amd
    gpu_model: rx570_8g
    airflow: limited_exhaust_only
  hardware_limits:
    gpu_power_cap_watts: 85          # applied by agent via /sys/class/drm/.../power1_cap
    thermal_policy:
      sensor_gpu: amdgpu_edge
      sensor_cpu: k10temp_tctl
      temp_target_c: 70
      temp_throttle_c: 76            # starts duty-cycling and shifting batch_weight to PC 1
      temp_pause_c: 82               # elastic park (weight=0) without stopping the run
      temp_resume_c: 65              # hysteresis before rejoining
      duty_cycle_max: 0.65           # max 65% active GPU duty cycle
```

### 2.2 Training Pipeline Manifest (`pipeline.w6_hetero_train.yaml`)

```yaml
pipeline:
  name: lora_finetune_hetero_2pc
  paradigm: training_loop

policy:
  determinism: tolerance_bounded
  provenance: full
  isolation_min: L1                  # compute operator runs in L1 sandbox
  network_mode: isolated             # operators have no direct internet access
  capture: meta

placement_group:
  mode: gang
  min_replicas: 1                    # allows PC 1 to continue solo if PC 2 parks due to heat
  max_replicas: 2
  topology_affinity: none
  batch_balancing:
    strategy: adaptive_weighted      # dynamic split based on (step_time, thermal_state)
    global_batch_size: 64
    micro_batch_size: 4
    rebalance_interval_steps: 5
  on_rank_failure: elastic_resize

collectives:
  backend: nodelink_ring             # T0 over NodeLink (NVIDIA + AMD compatible)
  dtype: fp16
  weighted_average: true             # AllReduce weighted by sample count n_i
  sync_every_micro_steps: 16

datasources:
  dataset_cas:
    role: source
    driver: file_store
  checkpoints_cas:
    role: sink
    driver: file_store

steps:
  data_loader:
    operator: ai/deterministic_batch_loader
    input_from: dataset_cas
    stream_spec:
      direction: uni
      ownership: exclusive_1to1
      durability: replay_producer
      io_model: async_poll
      priority: bulk
    config:
      base_seed: 42
      seq_len: 1024

  train_step:
    operator: ai/vulkan_lora_trainer
    state:
      mode: opaque_blob              # sharded VRAM -> pinned RAM -> CAS
      checkpoint_every_n_steps: 100
    output_to: checkpoints_cas
    observability:
      flight_recorder:
        ring_steps: 32
        trigger_on_nan: true
        loss_spike_sigma: 4.0
      model_taps:                    # 0% overhead when inactive
        - layer.last.grad_norm
        - lora.adapter.activation_hist
```

---

## 3. End-to-End Runtime Flow

```mermaid
flowchart TD
    Y["1. YAML (node-server.yaml + pipeline.yaml)"] --> C["2. Plan Compiler & Desugaring"]
    C --> PF["3. Pre-Flight Validation\nIsolation, device_buffer + nodelink_ring"]
    PF --> PL["4. Placer & ClusterStore\nPlacementGroup (rank 0: 3070Ti, rank 1: RX570)"]
    PL --> BS["5. Runtime Bootstrap\nNodeLink (Noise_XX) + L1 Runners + CAS Weights"]
    BS --> LOOP["6. TrainingLoopDriver\nPC1: ~52 samples | PC2: ~12 samples"]
    AGENT["services/agent (hwmon + PSI)"] -->|"infra.host.thermal"| GOV["Governor + Adaptive Balancer"]
    GOV -->|"weight / duty_cycle / elastic park"| LOOP
    LOOP -->|"every 16 micro-steps"| COLL["CollectiveBackend (nodelink_ring)\nWeighted AllReduce FP16"]
    COLL --> LOOP
    LOOP -->|"every 100 steps"| CKPT["Sharded Async Checkpoint\nVRAM -> Pinned RAM -> CAS"]
    LOOP -->|"NaN / spike"| FR["FlightRecorder -> CAS Bundle -> pb replay"]
    UI["TUI / Desktop WebView\nin_process / ipc_local / webview_bridge"] <-->|"0 HTTP ports"| LOOP
```

### Live Researcher Observability & Hot-Pluggable Probes
- **Socketless Local UI:** Monitor loss, per-GPU samples/s, `52/12` weight split, RX 570 temperature, and `NodeLink` saturation in the TUI or `parabellum-desktop` via `ipc_local` / `webview_bridge` (0 open HTTP ports).
- **Anomaly Flight Recorder:** On a `NaN` or loss spike, the recorder freezes the offending batch digest, RNG state, and pre-step checkpoint into CAS so you can debug the exact step locally via `pb replay`.
- **Hot-Pluggable Custom Probes (`TapConsumer` in `L1`/`L2`):** Mid-run, without restarting training, attach a custom analysis plugin (e.g., Sparse Autoencoder, CKA similarity, or World Model/NCM latent-state probe) via `pb tap attach my_probe.wasm --tap lora.adapter.activation_hist --every 25`. Because it consumes a `lossy`/`drop_oldest` boundary channel inside an isolated `L1`/`L2` sandbox, even a buggy or OOMing probe **never stalls or crashes training**.

---

## 4. Related Guides
- [GPU & Heterogeneous Computing](../gpu-and-heterogeneous.md)
- [Distributed Computing & HA](../distributed-and-ha.md)
- [Dataflow, Streams & Three-Tier Transport](../dataflow-and-streams.md)
- [Network Plane, Middlewares & Observability](../network-and-observability.md)
