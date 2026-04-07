# Plugin SDK: Setup and Configuration

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/sdk-setup.md

## Overview

This reference covers plugin packaging (`package.json` metadata), manifests (`openclaw.plugin.json`), setup entries, and config schemas — the static structure that OpenClaw reads before loading plugin code.

---

## Package Metadata (`package.json`)

Every plugin needs an `openclaw` field in `package.json`:

### Channel Plugin

```json
{
  "name": "@myorg/openclaw-my-channel",
  "version": "1.0.0",
  "type": "module",
  "openclaw": {
    "extensions": ["./index.ts"],
    "setupEntry": "./setup-entry.ts",
    "channel": {
      "id": "my-channel",
      "label": "My Channel",
      "blurb": "Short description of the channel."
    }
  }
}
```

### Provider Plugin / ClawHub Publish Baseline

```json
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

> **ClawHub requirement**: The `compat` and `build` fields are required for external ClawHub publications.

### `openclaw` Fields Reference

| Field | Type | Description |
|-------|------|-------------|
| `extensions` | `string[]` | Entry point files (relative to package root) |
| `setupEntry` | `string` | Lightweight setup-only entry (optional) |
| `channel` | `object` | Channel catalog metadata for setup/picker/status surfaces |
| `providers` | `string[]` | Provider IDs registered by this plugin |
| `install` | `object` | Install hints: `npmSpec`, `localPath`, `defaultChoice`, `minHostVersion` |
| `startup` | `object` | Startup behavior flags |

### `openclaw.channel` Fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | `string` | Canonical channel ID |
| `label` | `string` | Primary display label |
| `blurb` | `string` | Short onboarding/catalog description |
| `order` | `number` | Sort order in channel catalogs |
| `markdownCapable` | `boolean` | Marks channel as markdown-capable for outbound formatting |
| `exposure.configured` | `boolean` | Include in configured/status listing surfaces |
| `exposure.setup` | `boolean` | Include in interactive setup/configure pickers |
| `exposure.docs` | `boolean` | Mark as public-facing in docs/navigation |
| `quickstartAllowFrom` | `boolean` | Opt into standard quickstart `allowFrom` setup flow |

### Deferred Loading

For channels with heavy runtime dependencies, defer full load until after gateway listen:

```json
{
  "openclaw": {
    "startup": {
      "deferConfiguredChannelFullLoadUntilAfterListen": true
    }
  }
}
```

> Only enable if `setupEntry` registers everything the gateway needs before it starts listening.

---

## Plugin Manifest (`openclaw.plugin.json`)

Every native plugin must ship an `openclaw.plugin.json` in the package root. OpenClaw uses this to validate config without executing plugin code.

### Minimal Plugin Manifest

```json
{
  "id": "my-plugin",
  "name": "My Plugin",
  "description": "Adds My Plugin capabilities to OpenClaw",
  "configSchema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {
      "webhookSecret": {
        "type": "string",
        "description": "Webhook verification secret"
      }
    }
  }
}
```

### Channel Plugin Manifest

```json
{
  "id": "my-channel",
  "kind": "channel",
  "channels": ["my-channel"],
  "configSchema": {
    "type": "object",
    "additionalProperties": false,
    "properties": {}
  }
}
```

> Even plugins with no config must ship a schema. An empty schema is valid.

---

## Setup Entry (`setup-entry.ts`)

The setup entry is a lightweight alternative to `index.ts` that OpenClaw loads when it only needs setup surfaces (onboarding, config repair, disabled channel inspection):

```typescript
// setup-entry.ts
import { defineSetupPluginEntry } from "openclaw/plugin-sdk/channel-core";
import { myChannelPlugin } from "./src/channel.js";

export default defineSetupPluginEntry(myChannelPlugin);
```

**When OpenClaw uses `setupEntry` instead of the full entry:**
- Channel is disabled but needs setup/onboarding surfaces
- Channel is enabled but unconfigured
- Deferred loading is enabled

**What `setupEntry` MUST register:** channel plugin object, any HTTP routes required before listen, any gateway methods needed during startup

**What `setupEntry` should NOT include:** CLI registrations, background services, heavy runtime imports, methods only needed post-startup

---

## Config Schema

Plugin config is validated against the JSON Schema in your manifest. Users configure plugins in `openclaw.json`:

```json5
{
  "plugins": {
    "entries": {
      "my-plugin": {
        "config": {
          "webhookSecret": "abc123"
        }
      }
    }
  }
}
```

Your plugin receives this as `api.pluginConfig` during registration.

### Building Channel Config Schemas

```typescript
import { z } from "zod";
import { buildChannelConfigSchema } from "openclaw/plugin-sdk/core";

const accountSchema = z.object({
  token: z.string().optional(),
  allowFrom: z.array(z.string()).optional(),
});

const configSchema = buildChannelConfigSchema(accountSchema);
```

---

## Setup Wizards

Channel plugins can provide interactive setup wizards for `openclaw onboard`:

```typescript
import type { ChannelSetupWizard } from "openclaw/plugin-sdk/channel-setup";

const setupWizard: ChannelSetupWizard = {
  channel: "my-channel",
  status: {
    configuredLabel: "Connected",
    unconfiguredLabel: "Not configured",
    resolveConfigured: ({ cfg }) => Boolean(cfg.channels?.["my-channel"]?.token),
  },
  credentials: [
    {
      inputKey: "token",
      credentialLabel: "Bot token",
      preferredEnvVar: "MY_CHANNEL_BOT_TOKEN",
      inputPrompt: "Enter your bot token:",
      inspect: ({ cfg }) => ({
        accountConfigured: Boolean(cfg.channels?.["my-channel"]?.token),
        hasConfiguredValue: Boolean(cfg.channels?.["my-channel"]?.token),
      }),
    },
  ],
};
```

---

## Publishing and Installing

```bash
# Publish to ClawHub
clawhub package publish your-org/your-plugin

# Install from ClawHub (or npm fallback)
openclaw plugins install @myorg/openclaw-my-plugin

# Force ClawHub source
openclaw plugins install clawhub:@myorg/openclaw-my-plugin
```

> `openclaw plugins install` runs `npm install --ignore-scripts`. Keep dependency trees pure JS/TS — avoid packages requiring `postinstall` builds.

---

## Related

- [plugin-building-guide.md](plugin-building-guide.md) — Step-by-step plugin development walkthrough
- [plugin-manifest.md](plugin-manifest.md) — Full manifest schema reference
- [plugin-sdk-entrypoints.md](plugin-sdk-entrypoints.md) — `definePluginEntry` and entry point patterns
- [plugin-sdk-migration.md](plugin-sdk-migration.md) — Migrating from deprecated SDK surfaces
- [clawhub-cli.md](clawhub-cli.md) — ClawHub CLI for publishing
