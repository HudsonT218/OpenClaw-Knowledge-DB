# Plugin Bundles

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/bundles.md (2026-04-07)

---

## Overview

**Bundles** are content packs that map external plugin formats into native OpenClaw features. They allow OpenClaw to integrate plugins from other AI ecosystems (Codex, Claude, Cursor) without requiring authors to rewrite them for OpenClaw's plugin API.

> OpenClaw detects these external formats and maps their supported content into the native feature set.

---

## What Bundles Are

Unlike native plugins (which run in-process with full API access), bundles operate within a **narrower trust boundary**:
- No arbitrary runtime module loading
- Path boundaries enforced for skills and settings files
- Selective feature mapping — only supported formats are activated

---

## Supported External Formats

| External Format | Maps To |
|----------------|---------|
| Skill content | Standard OpenClaw skills |
| Claude `commands/` | OpenClaw skill roots |
| Cursor `.cursor/commands/` | OpenClaw skill roots |
| MCP tools | Embedded Pi settings |
| LSP servers | Pi defaults |
| Settings files | Pi defaults merge |
| Hook packs (compatible layouts) | OpenClaw hooks |

---

## Unsupported / Detected-but-Not-Executed

OpenClaw detects but does **not** execute:
- Claude agents
- `hooks.json` automation
- Cursor rules
- Various output styling features

These are logged during install for awareness but do not affect operation.

---

## Installing a Bundle

Bundles install from local directories, archives, or marketplaces:

```bash
# From a local directory
openclaw plugins install ./path/to/bundle-dir

# From an archive
openclaw plugins install ./my-bundle.zip

# From a marketplace (if listed)
openclaw plugins install @clawhub/some-bundle
```

After installation:
1. **Verify detection**: `openclaw plugins list` — confirm the bundle appears and features were mapped.
2. **Restart the gateway**: `openclaw gateway restart` — activate mapped features.

---

## Verifying a Bundle

```bash
# List installed plugins and bundles
openclaw plugins list

# Inspect what a bundle mapped
openclaw plugins inspect <bundle-id>
```

The inspect output shows which features were successfully mapped and which were skipped (with reasons).

---

## Security Model

Bundles have restricted access compared to native plugins:

| Capability | Native Plugin | Bundle |
|-----------|--------------|--------|
| Runtime module loading | Yes | No |
| Full plugin API access | Yes | No |
| Skill file access | Yes | Yes (path-bounded) |
| Settings file merge | Yes | Yes (path-bounded) |
| Hook execution | Yes | Yes (compatible layouts only) |
| MCP tool registration | Yes | Via Pi settings merge |

---

## Difference from Native Plugins

| Aspect | Native Plugin | Bundle |
|--------|--------------|--------|
| Written for | OpenClaw | Another ecosystem |
| Runtime access | Full `api.runtime` | None |
| Trust boundary | Operator-trusted | Narrower |
| Installation | `openclaw plugins install` | `openclaw plugins install` |
| Format | `openclaw.plugin.json` manifest | Ecosystem-native format |

---

## Related Guides

- [Plugin Architecture](./plugin-architecture.md) — load pipeline and capability shapes
- [Plugin Building Guide](./plugin-building-guide.md) — creating native plugins
- [Plugin Manifest](./plugin-manifest.md) — `openclaw.plugin.json` reference
- [ClawHub Catalog](./clawhub-catalog.md) — community skill and plugin registry
