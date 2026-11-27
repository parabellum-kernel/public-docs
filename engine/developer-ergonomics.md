# Developer Ergonomics: Datasources, Schema Bootstrap & Multi-Protocol Codegen

[← Back to Engine Guide](./README.md)

While the Parabellum kernel stays lean and zero-dependency, its **Extensions (Services)** provide practical, day-to-day developer ergonomics so you can build full applications quickly—without writing repetitive database DDL, SQL/NoSQL boilerplate, API client SDKs, or network server plumbing by hand.

---

## 1. Three-Level External Communication (Least Privilege by Default)

External I/O is declared cleanly at three levels—**Networks**, **Datasources**, and **Operators**—so plugins remain isolated unless explicitly granted connectivity:

1. **Named Network Adapters (`networks:`):** Declare virtual adapters with a traffic mode (`isolated`, `ingress`, `egress`, or `duplex`, bounded by the domain's `policy.network_mode` ceiling), ACL rules (`allow_rules`, `block_private_ranges`), interpolated headers, optional rate limits, and the exact app/service middlewares you want.
2. **Datasources (`datasources:`):** Declare a **`role`** (`source` read-only, `sink` write-only, or `duplex` read-write), a persistence or protocol **`driver`** (`memory`, `sqlite`, `postgres`, `file_store`, `ssh_store`, `s3_store`, `rest_api`, `grpc_api`, `ws_stream`, `sse_stream`, `graphql_api`, `nosql_*`), and—when remote—bind it to a named network adapter.
3. **Operators (`steps:`):** Plugins are collections of focused operators (e.g., `mkv_to_ir`, `check_cve`, `build_cbz`). Every operator defaults to **`isolated`** (no network). Only operators that explicitly bind `networks: [...]` (or use a network-backed datasource) gain access, verified fail-closed before execution begins.

```yaml
networks:
  external_api:
    driver: egress
    policy:
      block_private_ranges: true
      allow_rules:
        - schemes: [https]
          hosts: ["api.example.org"]
          operations: [GET, POST]
    rate_limit:
      requests_per_second: 30

datasources:
  catalog_db:
    driver: sqlite
    role: duplex
    path: "./output/catalog.db"
    schema: "./configs/schemas.yaml"

  remote_catalog:
    driver: rest_api
    role: source
    network: external_api
    spec: "./configs/api.example.yaml"
```

---

## 2. Schema-Driven Database Initialization & Seeding

Instead of maintaining manual SQL setup scripts for every backend, you define your data model **once**—either declaratively in **`schemas.yaml`** or **code-first** in Zig structs:

- **Rich Schema Modeling:** Tables/collections, column types, single or composite primary keys, foreign keys (`ref`, `on_delete: cascade`), defaults, nullability, secondary indexes, and canonical lookup **`seeds`**.
- **Automatic Idempotent Bootstrap:** On startup, any persistence datasource (`sqlite`, `postgres`, `memory`, or NoSQL/document stores) automatically creates missing tables/collections, builds indexes, and populates `seeds` idempotently.
- **Role Enforcement:** Pre-Flight rejects writes to a `source`-only datasource or reads from a `sink`-only datasource before a single item executes.

---

## 3. Automatic SQL & NoSQL Query Generation

From the exact same schema (`schemas.yaml` or code-first structs), the engine's persistence and codegen extensions generate dialect-specific data-access operations automatically:

- **SQL Backends (SQLite, PostgreSQL, etc.):** Parameterized `SELECT`, `INSERT`, `UPSERT`, `UPDATE`, `DELETE`, batch writes, and indexed lookups adapted to the target SQL dialect.
- **NoSQL / KV / Document Backends:** Translates the same logical operations into native key-value or document queries.
- **Safe Telemetry Built In:** Every generated query automatically passes through the deterministic `QueryFingerprinter` so literals never explode metric cardinality or leak sensitive values into traces.

---

## 4. Multi-Protocol Declarative Clients & Network Adapters

You do not need to hand-write HTTP/gRPC/WebSocket client SDKs or inbound server boilerplate for every service:

### Outbound Declarative Clients
Point a datasource at a protocol specification (`api.*.yaml`, OpenAPI, `.proto`, GraphQL SDL) or a code-first contract to generate typed outbound clients and built-in call steps (e.g., `api/call`):
- Supports **HTTP/REST** (`rest_api`), **gRPC** (`grpc_api`), **WebSocket** (`ws_stream`), **SSE** (`sse_stream`), **GraphQL** (`graphql_api`), and storage/transfer protocols (`ssh_store`, `s3_store`).
- Automatically inherits the bound `networks:` adapter's ACLs, rate limits, TLS settings, and custom app middlewares (such as crawler headers, cookie jars, or HMAC signing).

### Inbound Multi-Protocol Network Adapters
From your application's capability definitions, codegen produces ready-to-run inbound adapters across multiple protocols—not just HTTP:
- Supports **HTTP/REST**, **gRPC**, **WebSocket**, **SSE**, **TUI** (`tui_inbound`), and extensible **custom TCP/binary** protocol adapters.
- Every generated adapter plugs directly into the **app-defined `Interceptor` middleware chain** (no mandatory engine middlewares—enable only what your app needs).

---

## 5. Planned Developer Experience (DX) Tooling

To make building, debugging, and operating Parabellum apps even faster without adding complexity to the kernel, the following tooling is planned in the CLI, SDK, and Extensions:

- **Developer CLI (`pb`):**
  - `pb check` / `pb plan --explain`: offline Pre-Flight validation with actionable diagnostics and exported topology diagrams (ASCII / Mermaid / DOT) showing domains, boundary channels, and cycle guards.
  - `pb dev`: live hot-reload for `.zig` plugins and `pipeline.yaml` using live `epoch` updates on a local Cell.
  - `pb init`: one-command scaffolding for new apps, plugins, extensions, and drivers.
- **Time-Travel Replay & DLQ Inspector:**
  - `pb replay <job_id>`: deterministically replay a failed production or staging run locally using its immutable CAS inputs and simulated clock/network.
  - **Dead-Letter Queue (DLQ) Inspector:** inspect failed items in TUI or Desktop WebView and re-inject them into a target step without re-running the entire pipeline.
- **Fast Offline Testing (`parabellum_sdk.testing`):**
  - **VCR / Network Cassettes:** record `NetBroker` traffic (or reuse `HAR`/`pcapng` captures) to run offline unit tests for crawlers and API integrations.
  - **One-Line Chaos Testing:** inject rate limits (`429`), network partitions, and worker crashes into app pipelines inside `zig build test`.
- **IDE & Schema Tooling:**
  - **Official JSON Schemas** for `pipeline.yaml`, `schemas.yaml`, and `api.*.yaml` (instant autocomplete and validation in VS Code, Zed, and Neovim).
  - **Startup `.env` / Config Validation** and **`pb schema diff`** to preview safe database migrations before rollout.
- **Visual Live Inspector & Capability Playground:**
  - Real-time topology view in TUI and Desktop WebView showing consumer lag, backpressure heatmaps, stream throughput, and live memory per operator, paired with an auto-generated interactive Capability Playground.
- **Multi-Language Plugin SDKs:**
  - Lightweight SDKs over the versioned C-ABI and `wasm` (`L2`) backend (e.g., Rust, Python, TypeScript) for non-hot-path plugins alongside native Zig operators.
