# Plugin Bundles

**Last Updated**: 2026-04-07 (Session 42)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/bundles.md (2026-04-07)

---

## Overview

**Bundles** are content packs that map external plugin formats into native OpenClaw features. They allow OpenClaw to integrate plugins from other AI ecosystems (Codex, Claude, Cursor) without requiring authors to rewrite them for OpenClaw's plugin API.

> Bundles are **not** the same as native OpenClaw plugins. Native plugins run in-process and can register any capability. Bundles are content packs with selective feature mapping and a narrower trust boundary.

---

## Installing a Bundle

```bash
# Local directory
openclaw plugins install ./my-bundle

# Archive
openclaw plugins install ./my-bundle.tgz

# Claude marketplace
openclaw plugins marketplace list <marketplace-name>
openclaw plugins install <plugin-name>@<marketplace-name>
```

After install, verify detection and restart:

```bash
openclaw plugins list
openclaw plugins inspect <id>
openclaw gateway restart
```

Bundles show as `Format: bundle` with a subtype of `codex`, `claude`, or `cursor`.

---

## What OpenClaw Maps from Bundles

### Supported Features

| Feature | How it maps | Applies to |
|---------|-------------|------------|
| Skill content | Bundle skill roots load as normal OpenClaw skills | All formats |
| Commands | `commands/` and `.cursor/commands/` treated as skill roots | Claude, Cursor |
| Hook packs | OpenClaw-style `HOOK.md` + `handler.ts` layouts | Codex |
| MCP tools | Bundle MCP config merged into embedded Pi settings; supported stdio and HTTP servers loaded | All formats |
| LSP servers | Claude `.lsp.json` and manifest-declared `lspServers` merged into embedded Pi LSP defaults | Claude |
| Settings | Claude `settings.json` imported as embedded Pi defaults | Claude |

#### Skill content
- Bundle skill roots load as normal OpenClaw skill roots (same resolution as workspace skills)

#### Hook packs
- Works **only** when using the normal OpenClaw hook-pack layout:
  - `HOOK.md`
  - `handler.ts` or `handler.js`
- This is primarily the Codex-compatible case

#### MCP for Pi

Enabled bundles can contribute MCP server config. OpenClaw merges bundle MCP config into the effective embedded Pi settings as `mcpServers`.

**Stdio** launches a child process:

```json
{
  "mcp": {
    "servers": {
      "my-server": {
        "command": "node",
        "args": ["server.js"],
        "env": { "PORT": "3000" }
      }
    }
  }
}
```

**HTTP** connects to a running MCP server:

```json
{
  "mcp": {
    "servers": {
      "my-server": {
        "url": "http://localhost:3100/mcp",
        "transport": "streamable-http",
        "headers": {
          "Authorization": "Bearer ${MY_SECRET_TOKEN}"
        },
        "connectionTimeoutMs": 30000
      }
    }
  }
}
```

- `transport`: `"streamable-http"` or `"sse"` (default when omitted)
- Only `http:` and `https:` URL schemes allowed
- `headers` values support `${ENV_VAR}` interpolation
- A server entry with both `command` and `url` is rejected
- URL credentials (userinfo and query params) are redacted from tool descriptions and logs
- `connectionTimeoutMs` overrides the default 30-second timeout (applies to both stdio and HTTP)

**MCP tool naming:** Bundle MCP tools are registered with provider-safe names in the form `serverName__toolName` (e.g., server `vigil-harbor` + tool `memory_search` → `vigil-harbor__memory_search`):
- Characters outside `A-Za-z0-9_-` replaced with `-`
- Server prefixes capped at 30 characters; full tool names capped at 64
- Empty server names fall back to `mcp`
- Colliding sanitized names are disambiguated with numeric suffixes
- Final exposed tool order is deterministic (sorted by safe name for prompt-cache stability)

#### Embedded Pi Settings

- Claude `settings.json` is imported as default embedded Pi settings when the bundle is enabled
- OpenClaw sanitizes shell override keys before applying:
  - `shellPath`
  - `shellCommandPrefix`

#### Embedded Pi LSP

- Enabled Claude bundles can contribute LSP server config
- OpenClaw loads `.lsp.json` plus any manifest-declared `lspServers` paths
- Bundle LSP config is merged into the effective embedded Pi LSP defaults
- Only supported stdio-backed LSP servers are runnable; unsupported transports still appear in `openclaw plugins inspect <id>`

---

### Detected but Not Executed

These are recognized and shown in diagnostics, but OpenClaw does not run them:

- Claude `agents`, `hooks.json` automation, `outputStyles`
- Cursor `.cursor/agents`, `.cursor/hooks.json`, `.cursor/rules`
- Codex inline/app metadata beyond capability reporting

---

## Bundle Formats

### Codex Bundles

- Marker: `.codex-plugin/plugin.json`
- Optional content: `skills/`, `hooks/`, `.mcp.json`, `.app.json`
- Best fit: skill roots and OpenClaw-style hook-pack directories (`HOOK.md` + `handler.ts`)

### Claude Bundles

Two detection modes:
- **Manifest-based:** `.claude-plugin/plugin.json`
- **Manifestless:** default Claude layout (`skills/`, `commands/`, `agents/`, `hooks/`, `.mcp.json`, `.lsp.json`, `settings.json`)

Claude-specific behavior:
- `commands/` treated as skill content
- `settings.json` imported into embedded Pi settings (shell override keys sanitized)
- `.mcp.json` exposes supported stdio tools to embedded Pi
- `.lsp.json` plus manifest-declared `lspServers` paths load into embedded Pi LSP defaults
- `hooks/hooks.json` is detected but not executed
- Custom component paths in the manifest are additive (they extend defaults, not replace them)

### Cursor Bundles

- Marker: `.cursor-plugin/plugin.json`
- Optional content: `skills/`, `.cursor/commands/`, `.cursor/agents/`, `.cursor/rules/`, `.cursor/hooks.json`, `.mcp.json`
- `.cursor/commands/` treated as skill content
- `.cursor/rules/`, `.cursor/agents/`, and `.cursor/hooks.json` are detect-only

---

## Detection Precedence

OpenClaw checks in this order:

1. `openclaw.plugin.json` or valid `package.json` with `openclaw.extensions` → **native plugin**
2. Bundle markers (`.codex-plugin/`, `.claude-plugin/`, or default Claude/Cursor layout) → **bundle**

If a directory contains both markers, OpenClaw uses the native path (prevents dual-format packages from being partially installed as bundles).

---

## Security

Bundles have a narrower trust boundary than native plugins:

| Capability | Native Plugin | Bundle |
|-----------|--------------|--------|
| Runtime module loading | Yes | No |
| Full plugin API access | Yes | No |
| Skill file access | Yes | Yes (path-bounded) |
| Settings file merge | Yes | Yes (path-bounded) |
| Hook execution | Yes | Yes (compatible layouts only) |
| MCP tool registration | Yes | Via Pi settings merge |

- Skills and hook-pack paths must stay inside the plugin root (boundary-checked)
- Settings files are read with the same boundary checks
- Supported stdio MCP servers may be launched as subprocesses

> Still treat third-party bundles as trusted content for the features they do expose.

---

## Troubleshooting

**Bundle is detected but capabilities do not run:**
Run `openclaw plugins inspect <id>`. If a capability is listed but marked as not wired, that is a product limit — not a broken install.

**Claude command files do not appear:**
Make sure the bundle is enabled and the markdown files are inside a detected `commands/` or `skills/` root.

**Claude settings do not apply:**
Only embedded Pi settings from `settings.json` are supported. OpenClaw does not treat bundle settings as raw config patches.

**Claude hooks do not execute:**
`hooks/hooks.json` is detect-only. For runnable hooks, use the OpenClaw hook-pack layout or ship a native plugin.

---

## Related Guides

- [Plugin Architecture](./plugin-architecture.md) — load pipeline and capability shapes
- [Plugin Building Guide](./plugin-building-guide.md) — creating native plugins
- [Plugin Manifest](./plugin-manifest.md) — `openclaw.plugin.json` reference
- [ClawHub Catalog](./clawhub-catalog.md) — community skill and plugin registry
