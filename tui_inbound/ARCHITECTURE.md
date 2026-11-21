# `tui_inbound` — Architecture & Functional Specification

> Autonomous Terminal User Interface (TUI) inbound transport extension for Parabellum (`ARCH-044D`), built in 100% Zig with zero external UI dependencies, differential ANSI rendering, TTY/stderr isolation, and declarative `CapabilityCatalog` integration.

---

## 1. Scope: What Belongs to `tui_inbound` vs. Host / App Plugins

- **`tui_inbound` responsibility** (`extension/tui_inbound/`):
  1. **C-ABI Extension & Inbound Transport** (`plugin.zig`): registers `"tui"` and `"tui_inbound"` inbound transports, subscribes to kernel telemetry, fetches `CapabilityCatalog`, and runs `TuiApp`.
  2. **Raw Terminal & Differential Renderer** (`terminal.zig`): manages POSIX `termios` raw mode, alternate screen buffer, `TIOCGWINSZ` sizing, `stderr` pipe isolation, `poll()`-based event loop, and cell-diff ANSI output (`Screen` / `PanelSurface`).
  3. **Non-Blocking Telemetry Buffer** (`event_ring.zig`): bounded 256-slot `EventRing` with optional `EventFilterVTable` and `wakeup_fd` pipe signaling so kernel workers never block on UI rendering.
  4. **Declarative Catalog & Form/Result State** (`catalog_state.zig`): builds grouped capability lists, validates typed `FormFieldState` inputs (including path autocompletion and secret masking), and parses `ResultView` envelopes (`.scalar`, `.record`, `.table`, `.tree`, `.document`, `.media_blob`, `.log_stream`).
  5. **Compositor & Interaction Loop** (`tui_app.zig`): dock-based panel layout, focus management, modals (command palette, help, contextual `ActionLink`s), navigation history, and app-level customization hooks (`Config`, `CustomPanel`, `CustomRenderer`, `KeymapVTable`).
- **Host / App Plugin responsibility** (e.g., `vault/src/tui_plugin.zig`):
  1. Defining domain capabilities in `capabilities.yaml` and backend pipelines in `pipeline.yaml`.
  2. Optionally importing the `tui_inbound` Zig module to supply custom panels (`CustomPanel`), custom result renderers (`CustomRenderer`), event filters (`EventFilterVTable`), keymaps (`KeymapVTable`), or lifecycle callbacks (`on_start`, `on_tick`, `on_capability_complete`).

---

## 2. Process & Module Architecture

```text
+-------------------------------------------------------------------+
|                        Parabellum Kernel                          |
|  - CapabilityCatalog (JSON over KernelApiVTable_ABI)              |
|  - HostDispatcher (executes capability routes -> status + body)   |
|  - TelemetryBus (emits TelemetryEvent_ABI to subscribers)         |
+----------------+--------------------------------+-----------------+
                 |                                |
                 | register_inbound_transport     | subscribe_telemetry
                 v                                v
+--------------------------------+   +------------------------------+
|     plugin.zig (C-ABI)         |   |    EventRing (256 slots)     |
|  - exports parabellum_ext_v1   |-->|  - EventFilterVTable         |
|  - registers "tui",            |   |  - mutex + drop-oldest       |
|    "tui_inbound"               |   |  - writes wakeup_fd pipe     |
+----------------+---------------+   +--------------+---------------+
                 |                                  |
                 v                                  v
+-------------------------------------------------------------------+
|                      TuiApp (tui_app.zig)                         |
|  - Dock Layout: left | main_top | main_bottom | right | bottom    |
|  - CatalogState: Sidebar + FormFieldState + ResultView + History  |
|  - Modals: Command Palette (: /), Help (?), ActionLinks (a)       |
+----------------+--------------------------------+-----------------+
                 |                                ^
                 | renderDiff (ANSI)              | pollRead (100ms)
                 v                                |
+-------------------------------------------------------------------+
|                   RawTerminal & Screen (terminal.zig)             |
|  - stdin (raw termios) + wakeup_fd + stderr_pipe (dup2 isolation) |
|  - Double-buffered Cell grid -> minimal ANSI escape diffs         |
+-------------------------------------------------------------------+
```

**TTY Isolation Invariant**: Upon entering raw mode (`RawTerminal.enter`), `STDERR_FILENO` is redirected via `pipe()` + `dup2()` into `stderr_pipe`. Any unexpected engine or driver output written to `stderr` is captured by `pollRead` and converted into `.task_log` events in `EventRing`, preventing terminal corruption.

---

## 3. Layout & Panel System

`TuiApp` arranges built-in and custom panels across five `PanelDock` regions:

```text
+-------------------------------------------------------------------+
| Menubar (m): [Capabilities / Groups]                     [Status] |
+----------------+---------------------------------+----------------+
| .left          | .main_top                       | .right         |
|                |  (e.g., Form)                   |  (Custom       |
| (Sidebar or    +---------------------------------+   Panels)      |
|  Custom Panels)| .main_bottom                    |                |
|                |  (e.g., Output / Custom Panels) |                |
+----------------+---------------------------------+----------------+
| .bottom (Telemetry Logs - collapsible via Ctrl+L)                 |
+-------------------------------------------------------------------+
| Status Bar                                                        |
+-------------------------------------------------------------------+
```

### Built-in Panels (`PanelKind`)
1. **`.sidebar`** (`id: "capabilities"`): Capabilities grouped by `CapabilitySpec.group`. Hidden when `Config.show_sidebar = false`.
2. **`.form`** (`id: "form"`): Auto-generated form from `CapabilitySpec.input.fields`. Supports `.text`, `.int64`, `.uint64`, `.float64`, `.bool`, `.enum_type`, `.secret` (masked with `*`), `.file_path`, and `.dir_path` (filesystem autocompletion). Can be hidden until needed with `Config.form_on_demand = true`.
3. **`.output`** (`id: "output"`): Renders `ResultView` based on `OutputSpec.kind`:
   - `.scalar` / `.record`: key-value property sheet.
   - `.table`: scrollable table with column sorting (`s`).
   - `.tree`: collapsible hierarchical tree (`Left`/`Right`/`Space`/`Enter`).
   - `.document`: scrollable text/JSON/error viewer.
   - `.media_blob` / `.log_stream`: metadata/stream summary (or custom `RendererVTable`).
4. **`.logs`** (`id: "logs"`): Live tail of `EventRing` entries (`Ctrl+L` toggles collapse/expand).
5. **`.custom`**: Project-defined `CustomPanel` docked into any `PanelDock` and rendered inside a clipped `PanelSurface`.

---

## 4. Keybindings

### Global Shortcuts (when not typing in a text form field)
| Key | Action |
| :--- | :--- |
| `Ctrl+C`, `Ctrl+Q`, `q` | Quit TUI and restore terminal |
| `Tab` / `Shift+Tab` | Cycle focus across visible panels |
| `1`–`9` | Focus panel by index (1-based) |
| `Alt+1`–`Alt+9` | Toggle panel visibility by index |
| `z` | Zoom / restore focused panel |
| `m` | Toggle menubar focus (`Left`/`Right` or `h`/`l`, `Enter` to select, `Esc` to close) |
| `:` or `/` | Open command palette modal (live capability search) |
| `?` | Open help modal |
| `F5` | Execute active capability |
| `Ctrl+L` | Toggle / expand / collapse Telemetry Logs panel |

### Panel-Specific Shortcuts
- **Form (`.form`)**:
  - `Up` / `Down`: Move between fields and the Run button.
  - `Enter`: Toggle `.bool` or advance to next field; executes when on Run button.
  - `Left` / `Right`: Toggle `.bool`, cycle `.enum_type`, or (`Right`) autocomplete `.file_path` / `.dir_path`.
  - `Esc`: Close form (when `form_on_demand = true`) and focus `.output`.
- **Output (`.output`)**:
  - `Up` / `Down` / `PageUp` / `PageDown`: Navigate rows/lines.
  - `Enter`: Trigger single matching `ActionLink`, open `ActionLink` modal if multiple, or toggle `.tree` node.
  - `a`: Open contextual `ActionLink` modal.
  - `b` / `Backspace`: Navigate back through `nav_history` (up to 32 entries).
  - `s`: Cycle sort column (when rendering `.table`).
  - `Left` / `Right` / `Space`: Expand/collapse selected `.tree` node.

---

## 5. Module Reference (`tui_inbound/src/`)

| File | Primary Symbols | Responsibility |
| :--- | :--- | :--- |
| `root.zig` | Module re-exports | Public Zig API surface for external plugins (`vault_tui`, etc.) |
| `plugin.zig` | `manifest`, `tuiServe`, `registerTuiInbound` | C-ABI shared library (`libext_tui_inbound.so`) entry point |
| `terminal.zig` | `RawTerminal`, `Screen`, `PanelSurface`, `Key`, `parseKey` | Raw TTY, `stderr` isolation, `poll()`, cell-diff ANSI renderer |
| `event_ring.zig` | `EventRing`, `LogEntry` | 256-entry thread-safe ring buffer with `EventFilterVTable` and `wakeup_fd` |
| `catalog_state.zig` | `CatalogState`, `FormFieldState`, `ResultView`, `ResultKind` | Capability grouping, form validation, path completion, response parsing |
| `tui_app.zig` | `TuiApp`, `Config`, `CustomPanel`, `CustomRenderer`, `PanelDock` | Layout engine, input dispatch, modals, navigation history |
