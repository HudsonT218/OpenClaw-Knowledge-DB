# Plugin SDK Migration Guide

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/sdk-migration.md

## Overview

OpenClaw has transitioned from broad backwards-compatibility surfaces to a modern plugin architecture with focused, documented imports. This guide helps plugins built before the new architecture migrate to the current SDK.

---

## What Is Changing

Two old import surfaces are **deprecated** (still work at runtime, but new plugins must not use them; existing plugins should migrate before the next major release removes them):

| Old Surface | Description |
|-------------|-------------|
| `openclaw/plugin-sdk/compat` | Single import re-exporting dozens of helpers |
| `openclaw/extension-api` | Bridge providing direct access to host-side helpers like the embedded agent runner |

> **Warning**: "The backwards-compatibility layer will be removed in a future major release. Plugins that still import from these surfaces will break when that happens."

### Why This Changed

| Problem | Impact |
|---------|--------|
| Slow startup | Importing one helper loaded dozens of unrelated modules |
| Circular dependencies | Broad re-exports made import cycles easy |
| Unclear API surface | No distinction between stable and internal exports |

---

## Migration Steps

### Step 1: Audit Windows Wrapper Fallback

If your plugin uses `openclaw/plugin-sdk/windows-spawn`, update the call:

```typescript
// Before
const program = applyWindowsSpawnProgramPolicy({ candidate });

// After — explicitly opt into shell fallback only if intentional
const program = applyWindowsSpawnProgramPolicy({
  candidate,
  allowShellFallback: true,  // only if you intentionally need this
});
```

### Step 2: Find Deprecated Imports

```bash
grep -r "plugin-sdk/compat" my-plugin/
grep -r "openclaw/extension-api" my-plugin/
```

### Step 3: Replace with Focused Imports

```typescript
// Before (deprecated backwards-compatibility layer)
import {
  createChannelReplyPipeline,
  createPluginRuntimeStore,
  resolveControlCommandGate,
} from "openclaw/plugin-sdk/compat";

// After (modern focused imports)
import { createChannelReplyPipeline } from "openclaw/plugin-sdk/channel-reply-pipeline";
import { createPluginRuntimeStore } from "openclaw/plugin-sdk/runtime-store";
import { resolveControlCommandGate } from "openclaw/plugin-sdk/command-auth";
```

For host-side helpers (extension-api bridge):

```typescript
// Before (deprecated extension-api bridge)
import { runEmbeddedPiAgent } from "openclaw/extension-api";
const result = await runEmbeddedPiAgent({ sessionId, prompt });

// After (injected runtime)
const result = await api.runtime.agent.runEmbeddedPiAgent({ sessionId, prompt });
```

### Step 4: Build and Test

```bash
pnpm build
pnpm test -- my-plugin/
```

---

## Extension-API Migration Table

| Old import | Modern equivalent |
|-----------|------------------|
| `resolveAgentDir` | `api.runtime.agent.resolveAgentDir` |
| `resolveAgentWorkspaceDir` | `api.runtime.agent.resolveAgentWorkspaceDir` |
| `resolveAgentIdentity` | `api.runtime.agent.resolveAgentIdentity` |
| `resolveThinkingDefault` | `api.runtime.agent.resolveThinkingDefault` |
| `resolveAgentTimeoutMs` | `api.runtime.agent.resolveAgentTimeoutMs` |
| `ensureAgentWorkspace` | `api.runtime.agent.ensureAgentWorkspace` |
| Session store helpers | `api.runtime.agent.session.*` |

---

## Key Import Path Reference

| Import path | Purpose |
|-------------|---------|
| `plugin-sdk/plugin-entry` | Canonical plugin entry (`definePluginEntry`) |
| `plugin-sdk/channel-core` | Channel entry definitions and builders |
| `plugin-sdk/provider-entry` | Single-provider entry (`defineSingleProviderPluginEntry`) |
| `plugin-sdk/runtime-store` | Persistent plugin storage (`createPluginRuntimeStore`) |
| `plugin-sdk/command-auth` | Command gating (`resolveControlCommandGate`) |
| `plugin-sdk/channel-reply-pipeline` | Reply prefix + typing wiring |
| `plugin-sdk/runtime` | Broad runtime helpers |
| `plugin-sdk/security-runtime` | Trust, DM gating, external-content helpers |
| `plugin-sdk/testing` | Test utilities (Vitest) |
| `plugin-sdk/zod` | Re-exported `zod` for plugin consumers |

The full list of 200+ entrypoints is in `scripts/lib/plugin-sdk-entrypoints.json`.

---

## Deprecated Channel Seams

The following channel-branded helper seams are **removed** (were private mono-repo shortcuts):
- `openclaw/plugin-sdk/slack`
- `openclaw/plugin-sdk/discord`
- `openclaw/plugin-sdk/signal`
- `openclaw/plugin-sdk/whatsapp`
- `openclaw/plugin-sdk/telegram-core`

Use narrow generic SDK subpaths instead.

---

## Temporarily Suppress Warnings

While migrating, suppress deprecation warnings:

```bash
OPENCLAW_SUPPRESS_PLUGIN_SDK_COMPAT_WARNING=1 openclaw gateway run
OPENCLAW_SUPPRESS_EXTENSION_API_WARNING=1 openclaw gateway run
```

> This is a temporary escape hatch only. Remove before shipping.

---

## Removal Timeline

| When | What Happens |
|------|-------------|
| **Now** | Deprecated surfaces emit runtime warnings |
| **Next major release** | Deprecated surfaces removed; plugins using them will fail |

All core bundled plugins have already been migrated.

---

## Related

- [plugin-sdk-overview.md](plugin-sdk-overview.md) — Full subpath import reference
- [plugin-building-guide.md](plugin-building-guide.md) — Getting started with plugins
- [plugin-sdk-channel-plugins.md](plugin-sdk-channel-plugins.md) — Channel plugin SDK
- [plugin-sdk-provider-plugins.md](plugin-sdk-provider-plugins.md) — Provider plugin SDK
- [plugin-sdk-setup-config.md](plugin-sdk-setup-config.md) — Package metadata and manifest setup
