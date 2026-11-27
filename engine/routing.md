# Routing & Flow Control

[← Back to Engine Guide](./README.md)

Rather than forcing every routing behavior into one rigid enum, Parabellum decomposes routing into **three orthogonal, composable axes**:

1. **Topology (`routing_modes`):** *Which* logical downstream operator(s) receive an item.
2. **Partitioning (`partition_policies`):** *Which* physical shard or parallel instance receives it.
3. **Demand (`demand_protocols`):** *Who* initiates transfer (push vs. pull).

---

## 1. Axis 1: Topology (`routing_modes`)

| Mode | How It Routes | Typical Use Cases |
| :--- | :--- | :--- |
| **`directed`** | Static edges wired explicitly from output port A to input port B in the pipeline manifest. | Classic DAGs, deterministic media/forensic pipelines, linear processing |
| **`type_driven`** | Routes items dynamically based on their declared payload/message type or schema tag. | Multi-format ingest pipelines, heterogeneous event handlers |
| **`hybrid`** *(multi-mode bitmask)* | Combines compatible modes per edge/port within the same domain (e.g., `directed` main path + `type_driven` error/sideband ports). Enabled automatically because `routing_modes` is a bitmask. | Pipelines with deterministic core flow plus typed side-channel routing |
| **`dynamic_pubsub`** | Topic-based publish/subscribe over the unified bus fabric; subscribers attach and detach dynamically at runtime. | Live dashboards, extensible alerting, dynamic fan-out aggregators |
| **`guarded_fsm`** *(hot-path cycles)* | Supports bounded cyclic transitions (`graph_shape = bounded_cycles`) for microsecond-latency loops. Protected at pre-flight by mandatory `Item.hop_ttl` bounds (anti-livelock) and back-edge tagging for checkpointing. | Iterative AI/agent refinement loops, bounded protocol/parser retries |

### Dual Model for State Machines (FSMs)
Parabellum distinguishes between two very different kinds of state machines:
- **Hot-Path Cyclic FSMs (`guarded_fsm`):** Microsecond transitions in memory over `ChannelBus`, bounded by `hop_ttl`.
- **Long-Running Business Workflows (`workflow` Extension):** Minutes-to-days sagas with human-in-the-loop pauses (`waiting_input`), scheduled timers, and compensations. These persist FSM state in a store and dispatch strictly acyclic `batch_dag` steps so multi-hour waits never pin open in-memory channels or checkpoint barriers.

---

## 2. Axis 2: Partitioning & Affinity (`partition_policies`)

When an operator runs with `parallelism > 1` (across CPU threads or cluster nodes), the partitioner determines which replica processes each item:

| Policy | Behavior | Preserves Ordering / State Affinity? |
| :--- | :--- | :---: |
| **`key_partitioned`** | Hashes an item key (e.g., `track_id`, `tenant_id`, `user_id`) into deterministic logical **key-groups** mapped to shards. Enables zero-mutex stateful parallelism and elastic cluster resharding at epoch boundaries. | **Yes (per key)** — required for stateful/actor parallelism > 1 |
| **`round_robin`** | Distributes items evenly across replicas in rotation. | No (stateless operators only) |
| **`least_loaded`** | Sends items to the replica with the shortest queue / most available credits. | No (stateless operators only) |
| **`broadcast`** | Delivers a copy of every item to all replicas of the downstream operator (e.g., configuration updates or control signals). | **Yes (all replicas)** |

> **Pre-Flight Safety Guard:** Attempting to pair `round_robin` or `least_loaded` with a stateful (`opaque_blob` / `managed_keyed`) or `actor_isolated` operator at `parallelism > 1` is automatically rejected before execution.

---

## 3. Axis 3: Demand & Flow Control (`demand_protocols`)

Flow control is unified at the `ChannelBus` edge so both local channels and cross-node `RemoteLink`s share the exact same credit machinery:

- **`push_credit` (Producer-Initiated with Backpressure):** Downstream grants credits (`Credits(n)`) upfront. Producers push items as long as credits remain; if downstream slows down, the channel applies its configured overflow policy (`bounded_block`, `drop_oldest`, or `latest_only`).
- **`pull_demand` (Consumer-Initiated / Lazy):** Structurally dual to `push_credit` with **`initial_credits = 0`**. Producers stay idle until downstream explicitly sends `request(n)` upstream. Ideal for VFS streaming reads, paginated APIs, and lazy on-demand data sources.

---

## 4. Putting the 3 Axes Together (Example)

Because the axes are orthogonal, you can declare exact combinations per edge in your manifest:

```yaml
edges:
  - from: mkv_demuxer.packets
    to: track_analyzer.in
    routing: directed
    partition: key_partitioned   # key = track_id -> each track stays in order
    demand: push_credit
    overflow: bounded_block

  - from: vfs_reader.blocks
    to: http_stream_sink.in
    routing: directed
    demand: pull_demand          # lazy read driven by client download speed
```
