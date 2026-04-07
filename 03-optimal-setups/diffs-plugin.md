# Diffs Plugin

**Last Updated**: 2026-04-07 (Session 9 — Diffs plugin reference from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/diffs

---

## Overview

`diffs` is an optional plugin tool that turns change content into a read-only diff artifact. It accepts either:
- `before` and `after` text, or
- a unified `patch`

It can return:
- A **gateway viewer URL** for canvas presentation
- A **rendered file path** (PNG or PDF) for message delivery
- Both outputs in one call

When enabled, the plugin prepends concise usage guidance into system-prompt space and exposes a detailed skill for the agent.

---

## Enable the Plugin

```json5
{
  plugins: {
    entries: {
      diffs: {
        enabled: true,
      },
    },
  },
}
```

---

## Quick Start

1. Enable the plugin.
2. Call `diffs` with `mode: "view"` for canvas-first flows.
3. Call `diffs` with `mode: "file"` for chat file delivery flows.
4. Call `diffs` with `mode: "both"` when you need both artifacts.

**Typical agent workflow:**
1. Agent calls `diffs`.
2. Agent reads `details` fields.
3. Agent either:
   - Opens `details.viewerUrl` with `canvas present`
   - Sends `details.filePath` with `message` using `path` or `filePath`
   - Does both

---

## Input Examples

**Before and after:**
```json
{
  "before": "# Hello\n\nOne",
  "after": "# Hello\n\nTwo",
  "path": "docs/example.md",
  "mode": "view"
}
```

**Patch:**
```json
{
  "patch": "diff --git a/src/example.ts b/src/example.ts\n--- a/src/example.ts\n+++ b/src/example.ts\n@@ -1 +1 @@\n-const x = 1;\n+const x = 2;\n",
  "mode": "both"
}
```

---

## Tool Input Reference

| Parameter | Type | Description |
|-----------|------|-------------|
| `before` | `string` | Original text. Required with `after` when `patch` is omitted. Max 512 KiB. |
| `after` | `string` | Updated text. Required with `before` when `patch` is omitted. Max 512 KiB. |
| `patch` | `string` | Unified diff text. Mutually exclusive with `before`/`after`. Max 2 MiB. |
| `path` | `string` | Display filename (before/after mode). Max 2048 bytes. |
| `lang` | `string` | Language override hint. Max 128 bytes. |
| `title` | `string` | Viewer title override. Max 1024 bytes. |
| `mode` | `"view"\|"file"\|"both"` | Output mode. Default: plugin default `defaults.mode`. |
| `theme` | `"light"\|"dark"` | Viewer theme. |
| `layout` | `"unified"\|"split"` | Diff layout. |
| `expandUnchanged` | `boolean` | Expand unchanged sections when context available. |
| `fileFormat` | `"png"\|"pdf"` | Rendered file format. |
| `fileQuality` | `"standard"\|"hq"\|"print"` | Quality preset for PNG or PDF rendering. |
| `fileScale` | `number` | Device scale override (1–4). |
| `fileMaxWidth` | `number` | Max render width in CSS pixels (640–2400). |
| `ttlSeconds` | `number` | Artifact TTL in seconds. Default 1800, max 21600. |
| `baseUrl` | `string` | Viewer URL origin override. Must be `http` or `https`, no query/hash. |

**Validation limits:**
- `before`/`after`: each max 512 KiB
- `patch`: max 2 MiB, max 128 files, max 120,000 total lines
- File rendering safety limits:
  - `"standard"`: max 8 MP
  - `"hq"`: max 14 MP
  - `"print"`: max 24 MP; PDF max 50 pages

---

## Plugin Defaults

Configure plugin-wide defaults in `~/.openclaw/openclaw.json`:

```json5
{
  plugins: {
    entries: {
      diffs: {
        enabled: true,
        config: {
          defaults: {
            fontFamily: "Fira Code",
            fontSize: 15,
            lineSpacing: 1.6,
            layout: "unified",
            showLineNumbers: true,
            diffIndicators: "bars",
            wordWrap: true,
            background: true,
            theme: "dark",
            fileFormat: "png",
            fileQuality: "standard",
            fileScale: 2,
            fileMaxWidth: 960,
            mode: "both",
          },
        },
      },
    },
  },
}
```

---

## Artifact Lifecycle and Storage

- Artifacts stored under: `$TMPDIR/openclaw-diffs`
- Viewer artifact contains: random artifact ID (20 hex chars), random token (48 hex chars), `createdAt`, `expiresAt`, `viewer.html` path
- Default TTL: 30 minutes
- Maximum viewer TTL: 6 hours
- Cleanup runs opportunistically after artifact creation
- Fallback cleanup removes stale folders older than 24 hours

---

## Security Model

**Viewer hardening:**
- Loopback-only by default (requires `security.allowRemoteViewer: true` for remote access)
- Tokenized viewer paths with strict ID and token validation
- Viewer response CSP: `default-src 'none'`, scripts/assets only from self, no outbound `connect-src`
- Remote miss throttling (when enabled): 40 failures per 60s, 60s lockout

**`security.allowRemoteViewer`** config (default `false`):
```json5
{
  plugins: {
    entries: {
      diffs: {
        config: {
          security: {
            allowRemoteViewer: false,  // set true for remote access scenarios
          },
        },
      },
    },
  },
}
```

---

## Browser Requirements for File Mode

`mode: "file"` and `mode: "both"` need a Chromium-compatible browser. Resolution order:

1. `browser.executablePath` in OpenClaw config
2. Environment variables: `OPENCLAW_BROWSER_EXECUTABLE_PATH`, `BROWSER_EXECUTABLE_PATH`, `PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH`
3. Platform command/path discovery fallback

Common failure text: `Diff PNG/PDF rendering requires a Chromium-compatible browser...`

---

## Operational Guidance

- Prefer `mode: "view"` for local interactive reviews in canvas.
- Prefer `mode: "file"` for outbound chat channels that need an attachment.
- Keep `allowRemoteViewer` disabled unless your deployment requires remote viewer URLs.
- Set explicit short `ttlSeconds` for sensitive diffs.
- Avoid sending secrets in diff input when not required.
- For channels that compress images aggressively (Telegram, WhatsApp), prefer `fileFormat: "pdf"`.

---

## Disable Built-in System Guidance

To keep the `diffs` tool enabled but disable its built-in system-prompt guidance:

```json5
{
  plugins: {
    entries: {
      diffs: {
        enabled: true,
        hooks: {
          allowPromptInjection: false,
        },
      },
    },
  },
}
```

This blocks the `before_prompt_build` hook while keeping the plugin, tool, and companion skill available.

---

## Powered By

Diff rendering engine powered by [Diffs](https://diffs.com/).

---

## Related

- [Tools Overview](tools-reference.md)
- [Browser Tool](browser-tool.md) — required for `mode: "file"` rendering
