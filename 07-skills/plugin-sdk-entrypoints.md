# Plugin SDK: Entry Points

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/sdk-entrypoints.md

---

## Overview

Every plugin exports a default entry object. The SDK provides three helpers for creating them.

---

## `definePluginEntry`

**Import:** `openclaw/plugin-sdk/plugin-entry`

For provider plugins, tool plugins, hook plugins, and anything that is **not** a messaging channel.

```typescript
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";

export default definePluginEntry({
  id: "my-plugin",
  name: "My Plugin",
  description: "Short summary",
  register(api) {
    api.registerProvider({ /* ... */ });
    api.registerTool({ /* ... */ });
  },
});
```

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `id` | `string` | Yes | — |
| `name` | `string` | Yes | — |
| `description` | `string` | Yes | — |
| `kind` | `string` | No | — |
| `configSchema` | `OpenClawPluginConfigSchema \| () => OpenClawPluginConfigSchema` | No | Empty object schema |
| `register` | `(api: OpenClawPluginApi) => void` | Yes | — |

**Notes:**
- `id` must match your `openclaw.plugin.json` manifest
- `kind` is for exclusive slots: `"memory"` or `"context-engine"`
- `configSchema` can be a function for lazy evaluation. OpenClaw resolves and memoizes that schema on first access.

---

## `defineChannelPluginEntry`

**Import:** `openclaw/plugin-sdk/channel-core`

Wraps `definePluginEntry` with channel-specific wiring. Automatically calls `api.registerChannel({ plugin })`, exposes an optional root-help CLI metadata seam, and gates `registerFull` on registration mode.

```typescript
import { defineChannelPluginEntry } from "openclaw/plugin-sdk/channel-core";

export default defineChannelPluginEntry({
  id: "my-channel",
  name: "My Channel",
  description: "Short summary",
  plugin: myChannelPlugin,
  setRuntime: setMyRuntime,
  registerCliMetadata(api) {
    api.registerCli(/* ... */);
  },
  registerFull(api) {
    api.registerGatewayMethod(/* ... */);
  },
});
```

| Field | Type | Required | Default |
|-------|------|----------|---------|
| `id` | `string` | Yes | — |
| `name` | `string` | Yes | — |
| `description` | `string` | Yes | — |
| `plugin` | `ChannelPlugin` | Yes | — |
| `configSchema` | `OpenClawPluginConfigSchema \| () => OpenClawPluginConfigSchema` | No | Empty object schema |
| `setRuntime` | `(runtime: PluginRuntime) => void` | No | — |
| `registerCliMetadata` | `(api: OpenClawPluginApi) => void` | No | — |
| `registerFull` | `(api: OpenClawPluginApi) => void` | No | — |

**Notes:**
- `setRuntime` is called during registration so you can store the runtime reference (typically via `createPluginRuntimeStore`). It is skipped during CLI metadata capture.
- `registerCliMetadata` runs during both `"cli-metadata"` and `"full"` modes. Use it for channel-owned CLI descriptors.
- `registerFull` only runs when `api.registrationMode === "full"`. Skipped during setup-only loading.
- Reserved core admin namespaces (`config.*`, `exec.approvals.*`, `wizard.*`, `update.*`) are always coerced to `operator.admin`.

---

## `defineSetupPluginEntry`

**Import:** `openclaw/plugin-sdk/channel-core`

For the lightweight `setup-entry.ts` file. Returns just `{ plugin }` with no runtime or CLI wiring.

```typescript
import { defineSetupPluginEntry } from "openclaw/plugin-sdk/channel-core";

export default defineSetupPluginEntry(myChannelPlugin);
```

OpenClaw loads this instead of the full entry when a channel is disabled, unconfigured, or when deferred loading is enabled.

Pair with:
- `openclaw/plugin-sdk/setup-runtime` — runtime-safe setup helpers
- `openclaw/plugin-sdk/channel-setup` — optional-install setup surfaces
- `openclaw/plugin-sdk/setup-tools` — setup/install CLI/archive/docs helpers

Keep heavy SDKs, CLI registration, and long-lived runtime services in the full entry.

---

## Registration Mode

`api.registrationMode` tells your plugin how it was loaded:

| Mode | When | What to register |
|------|------|-----------------|
| `"full"` | Normal gateway startup | Everything |
| `"setup-only"` | Disabled/unconfigured channel | Channel registration only |
| `"setup-runtime"` | Setup flow with runtime available | Channel registration + lightweight runtime needed before full entry loads |
| `"cli-metadata"` | Root help / CLI metadata capture | CLI descriptors only |

`defineChannelPluginEntry` handles this split automatically. If you use `definePluginEntry` directly for a channel, check mode yourself:

```typescript
register(api) {
  if (api.registrationMode === "cli-metadata" || api.registrationMode === "full") {
    api.registerCli(/* ... */);
    if (api.registrationMode === "cli-metadata") return;
  }

  api.registerChannel({ plugin: myPlugin });
  if (api.registrationMode !== "full") return;

  // Heavy runtime-only registrations
  api.registerService(/* ... */);
}
```

Treat `"setup-runtime"` as the window where setup-only startup surfaces must exist without re-entering the full bundled channel runtime. Good fits: channel registration, setup-safe HTTP routes, setup-safe gateway methods, and delegated setup helpers.

---

## CLI Registration Best Practices

- Use `descriptors` when the registrar owns one or more root commands and you want OpenClaw to lazy-load the real CLI module on first invocation
- Make sure descriptors cover every top-level command root exposed by the registrar
- Use `commands` alone only for eager compatibility paths

---

## Plugin Shapes

OpenClaw classifies loaded plugins by their registration behavior:

| Shape | Description |
|-------|-------------|
| `plain-capability` | One capability type (e.g. provider-only) |
| `hybrid-capability` | Multiple capability types (e.g. provider + speech) |
| `hook-only` | Only hooks, no capabilities |
| `non-capability` | Tools/commands/services but no capabilities |

Inspect: `openclaw plugins inspect <id>`
