# Building Plugins

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/building-plugins.md

---

## Overview

Plugins extend OpenClaw with new capabilities: channels, model providers, speech, realtime transcription, realtime voice, media understanding, image/video generation, web fetch, web search, agent tools, or any combination.

You do **not** need to add your plugin to the OpenClaw repository. Publish to [ClawHub](clawhub-catalog.md) or npm — users install with:

```bash
openclaw plugins install <package-name>
```

OpenClaw tries ClawHub first and falls back to npm automatically.

---

## Prerequisites

- Node >= 22 and a package manager (npm or pnpm)
- Familiarity with TypeScript (ESM)
- For in-repo plugins: repository cloned and `pnpm install` done

---

## What Kind of Plugin?

| Type | Description | Guide |
|------|-------------|-------|
| Channel plugin | Connect OpenClaw to a messaging platform | [SDK Channel Plugins](plugin-sdk-channel-plugins.md) |
| Provider plugin | Add a model provider (LLM, proxy, or custom endpoint) | [SDK Provider Plugins](plugin-sdk-provider-plugins.md) |
| Tool / hook plugin | Register agent tools, event hooks, or services | Continue below |

If a channel plugin is optional and may not be installed when onboarding runs, use `createOptionalChannelSetupSurface(...)` from `openclaw/plugin-sdk/channel-setup`. It produces a setup adapter + wizard pair that advertises the install requirement and fails closed on real config writes until the plugin is installed.

---

## Quick Start: Tool Plugin

### 1. Create the package and manifest

```json
// package.json
{
  "name": "@myorg/openclaw-my-plugin",
  "version": "1.0.0",
  "type": "module",
  "openclaw": {
    "extensions": ["./index.ts"],
    "compat": {
      "pluginApi": ">=2026.3.24-beta.2",
      "minGatewayVersion": "2026.3.24-beta.2"
    },
    "build": {
      "openclawVersion": "2026.3.24-beta.2",
      "pluginSdkVersion": "2026.3.24-beta.2"
    }
  }
}
```

```json
// openclaw.plugin.json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "description": "Adds a custom tool to OpenClaw",
  "configSchema": {
    "type": "object",
    "additionalProperties": false
  }
}
```

Every plugin needs a manifest, even with no config. The `compat` and `build` fields are required if publishing to ClawHub.

### 2. Write the entry point

```typescript
// index.ts
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
import { Type } from "@sinclair/typebox";

export default definePluginEntry({
  id: "my-plugin",
  name: "My Plugin",
  description: "Adds a custom tool to OpenClaw",
  configSchema: Type.Object({}),
  register(api) {
    api.registerTool({
      name: "my_tool",
      description: "Does something useful",
      inputSchema: Type.Object({
        query: Type.String({ description: "Input to the tool" })
      }),
      async run({ query }) {
        return { result: `Processed: ${query}` };
      }
    });
  }
});
```

### 3. Install locally for testing

```bash
openclaw plugins install ./path/to/my-plugin
openclaw status
```

---

## Plugin API Reference

### `api.registerTool(tool)`

Register an agent tool. The tool becomes available in the agent's tool palette.

```typescript
api.registerTool({
  name: "tool_name",
  description: "Tool description",
  inputSchema: Type.Object({ /* ... */ }),
  async run(input, context) {
    return { /* output */ };
  }
});
```

### `api.registerProvider(provider)`

Register a model provider. See [SDK Provider Plugins](plugin-sdk-provider-plugins.md) for full details.

### `api.registerChannel(channel)`

Register a channel plugin. See [SDK Channel Plugins](plugin-sdk-channel-plugins.md) for full details.

### `api.registerService(service)`

Register a long-lived background service.

### `api.registerCli(cli)`

Register CLI commands for the plugin.

### `api.registerGatewayMethod(method)`

Register Gateway RPC methods. Reserved core admin namespaces (`config.*`, `exec.approvals.*`, `wizard.*`, `update.*`) are always coerced to `operator.admin`.

---

## Plugin Shapes

OpenClaw classifies loaded plugins by their registration behavior:

| Shape | Description |
|-------|-------------|
| `plain-capability` | One capability type (e.g. provider-only) |
| `hybrid-capability` | Multiple capability types (e.g. provider + speech) |
| `hook-only` | Only hooks, no capabilities |
| `non-capability` | Tools/commands/services but no capabilities |

Inspect a plugin's shape:

```bash
openclaw plugins inspect <id>
```

---

## Publishing to ClawHub

1. Ensure `openclaw.compat` and `openclaw.build` fields are in `package.json`
2. Use canonical ClawHub publish snippets from `docs/snippets/plugin-publish/`
3. `npm publish` — OpenClaw finds it via ClawHub first, then npm fallback
