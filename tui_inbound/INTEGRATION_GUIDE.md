# `tui_inbound` — Integration & Customization Guide

> How to enable `tui_inbound` out of the box ("lazy mode") in `pipeline.yaml`, or build a custom domain-specific TUI plugin in Zig using `vault_tui` (`../vault/src/tui_plugin.zig`) as a reference.

---

## 1. Mode 1: Out-of-the-Box ("Lazy Mode") via `pipeline.yaml`

Any Parabellum project with a `capabilities.yaml` can launch an interactive TUI with zero Zig UI code by enabling `tui_inbound` in `pipeline.yaml`:

```yaml
version: 2

extensions:
  tui_inbound: {}

capabilities: ./configs/capabilities.yaml
```

### What You Get Automatically
1. `plugin.zig` registers both `"tui"` and `"tui_inbound"` as inbound transports.
2. On startup, `tuiServe` fetches the `CapabilityCatalog` from the kernel (`inbound.fetchCapabilityCatalog`) and subscribes to `TelemetryBus`.
3. `TuiApp` renders the default layout:
   - **Left**: `Capabilities` sidebar grouped by `CapabilitySpec.group`.
   - **Main Top**: Auto-generated `Form` from `FieldSpec[]`.
   - **Main Bottom**: `Output` renderer for `.scalar`, `.record`, `.table`, `.tree`, and `.document`.
   - **Bottom**: `Telemetry Logs` panel fed by `EventRing`.

### Building & Testing `tui_inbound`
From `extension/`:

```bash
zig build
zig build test
```

This builds `libext_tui_inbound.so` and exports the `tui_inbound` Zig module (defined in `extension/build.zig`).

---

## 2. Mode 2: Custom Domain TUI Plugin (Reference: `vault_tui`)

When a project needs domain-specific panels (e.g., a file explorer, quota meter, or hex viewer), it can import `tui_inbound` as a Zig module and wrap `TuiApp` in its own C-ABI extension plugin.

### Step 1: Depend on `tui_inbound` in `build.zig.zon` and `build.zig`
Add `extension` as a dependency in `build.zig.zon`, then import `"tui_inbound"` in your plugin's root module:

```zig
const tui_mod = ext_dep.module("tui_inbound");
plugin_so.root_module.addImport("tui_inbound", tui_mod);
```

### Step 2: Wire Telemetry & `TuiApp` in `serve`
In your plugin (see `vault/src/tui_plugin.zig`):

```zig
const std = @import("std");
const sdk = @import("parabellum_sdk");
const tui = @import("tui_inbound");
const abi = sdk.abi;
const inbound = sdk.transport.inbound;

var global_event_ring = tui.EventRing{};

fn onTelemetryEvent(_: *abi.extension.SubscriberCtx_ABI, ev: *const abi.TelemetryEvent_ABI) callconv(.c) void {
    global_event_ring.pushAbiEvent(ev);
}
```

Inside your `serve` function, configure `tui.TuiApp.init(...)` using `tui.Config`:

```zig
const panels = [_]tui.CustomPanel{
    .{
        .id = "explorer",
        .title = "Explorer",
        .dock = .left,
        .visible = true,
        .ctx = &explorer,
        .render = VaultExplorer.render,
        .handle_key = VaultExplorer.handleKey,
    },
    .{
        .id = "quota",
        .title = "Drive Quota",
        .dock = .left,
        .visible = true,
        .preferred_height = 9,
        .ctx = &quota,
        .render = VaultQuotaPanel.render,
        .handle_key = VaultQuotaPanel.handleKey,
    },
};

var app = try tui.TuiApp.init(alloc, catalog, &global_event_ring, .{
    .show_sidebar = false,       // replace default sidebar with custom left panels
    .form_on_demand = true,      // hide Form panel until a capability form is opened
    .logs_visible = false,       // start Telemetry Logs collapsed (Ctrl+L to open)
    .extra_panels = &panels,
    .on_start = VaultAppCtx.onStart,
    .on_start_ctx = &app_ctx,
    .on_tick = VaultAppCtx.onTick,
    .on_tick_ctx = &app_ctx,
    .on_capability_complete = VaultAppCtx.onCapabilityComplete,
    .on_capability_complete_ctx = &app_ctx,
});
defer app.deinit();

try app.run(dispatcher);
```

---

## 3. Customization Points (`tui.Config`)

| Field | Type | Purpose |
| :--- | :--- | :--- |
| `title` | `?[]const u8` | Optional title override for the TUI shell |
| `event_filter` | `?vtables.EventFilterVTable` | Filter/drop noisy kernel telemetry events before they enter `EventRing` |
| `keymap` | `[]const vtables.KeymapEntry` | Bind single-key shortcuts to a `capability_id` (opens its form) |
| `custom_renderers` | `[]const CustomRenderer` | Custom `RendererVTable` keyed by `capability_id` or `mime_type` |
| `extra_panels` | `[]const CustomPanel` | Custom interactive panels docked to `.left`, `.main_top`, `.main_bottom`, `.right`, or `.bottom` |
| `show_sidebar` | `bool` (default `true`) | Show/hide the built-in `Capabilities` sidebar |
| `show_menubar` | `bool` (default `true`) | Show/hide the top menubar |
| `form_on_demand` | `bool` (default `false`) | Keep `Form` hidden until a capability with fields is opened |
| `show_logs` / `logs_visible` | `bool` (default `true`) | Control presence and initial expanded state of `Telemetry Logs` |
| `on_start` / `on_tick` / `on_capability_complete` | Lifecycle callbacks | Hook startup initialization, periodic polling, and post-dispatch updates |

---

## 4. Writing a `CustomPanel`

Each `CustomPanel` receives a clipped `tui.PanelSurface` with local `(0, 0)` coordinates and a `focused: bool` flag:

```zig
fn render(ctx: ?*anyopaque, surface: tui.PanelSurface, focused: bool) void {
    _ = ctx;
    const style = tui.Style{
        .fg = if (focused) .bright_cyan else .white,
        .bold = focused,
    };
    surface.drawText(1, 0, surface.width -| 2, "Custom Panel Content", style);
}

fn handleKey(ctx: ?*anyopaque, key: tui.Key, dispatcher: inbound.HostDispatcher) anyerror!bool {
    _ = ctx;
    _ = dispatcher;
    switch (key) {
        .enter => {
            // Dispatch a capability via `dispatcher.dispatch(.{ ... })`
            return true;
        },
        else => return false,
    }
}
```

### Useful `TuiApp` Helper Methods for Custom Panels
- `app.focusPanelById("explorer")`: Make a panel visible and move focus to it.
- `app.setPanelVisible("hex_viewer", true)`: Show or hide a panel by `id`.
- `app.openCapabilityForm("upload", &.{ .{ .name = "parent_id", .value = id } })`: Open the `Form` panel pre-populated with context from the active selection.
- `app.dispatchCapabilityToOutput("cat", payload_json, dispatcher)`: Execute a capability directly and display its result in the `Output` panel.
- `app.setStatus("...")` / `app.setStatusFmt("...", .{ ... })`: Update the bottom status bar.
