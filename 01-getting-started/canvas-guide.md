# Canvas Guide

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/canvas.md

## Overview

The macOS app embeds an agent-controlled **Canvas panel** using `WKWebView`. Canvas is a lightweight visual workspace for HTML/CSS/JS, A2UI components, and small interactive UI surfaces.

Canvas is supported on **macOS** (and Android via its app). It is distinct from the Control UI — Canvas is an agent-driven visual output area, while the Control UI is the management dashboard.

---

## Where Canvas Lives

Canvas state is stored under Application Support:

```
~/Library/Application Support/OpenClaw/canvas/<session>/...
```

Files are served via a custom URL scheme:

```
openclaw-canvas://<session>/<path>
```

**Examples:**

| URL | Resolved Path |
|-----|--------------|
| `openclaw-canvas://main/` | `<canvasRoot>/main/index.html` |
| `openclaw-canvas://main/assets/app.css` | `<canvasRoot>/main/assets/app.css` |
| `openclaw-canvas://main/widgets/todo/` | `<canvasRoot>/main/widgets/todo/index.html` |

If no `index.html` exists at the root, the app shows a built-in scaffold page.

---

## Panel Behavior

- Borderless, resizable panel anchored near the menu bar (or mouse cursor)
- Remembers size/position per session
- Auto-reloads when local canvas files change
- Only one Canvas panel visible at a time (session is switched as needed)
- Can be disabled from **Settings → Allow Canvas**
  - When disabled, canvas node commands return `CANVAS_DISABLED`

---

## Agent API Surface

Canvas is exposed via the **Gateway WebSocket**. The agent can:

### CLI Examples

```bash
# Show/hide the Canvas panel
openclaw nodes canvas present --node <id>

# Navigate to a path or URL
openclaw nodes canvas navigate --node <id> --url "/"

# Evaluate JavaScript in Canvas
openclaw nodes canvas eval --node <id> --js "document.title"

# Capture a snapshot image
openclaw nodes canvas snapshot --node <id>
```

### canvas.navigate Accepts

- **Local canvas paths** (e.g., `"/"`, `"/widgets/todo/"`)
- **`http(s)` URLs** (external sites)
- **`file://` URLs**

---

## A2UI in Canvas

A2UI is a structured UI component system hosted by the Gateway and rendered inside Canvas. When the Gateway advertises a Canvas host, the macOS app auto-navigates to the A2UI host page on first open.

**Default A2UI host URL:**
```
http://<gateway-host>:18789/__openclaw__/a2ui/
```

### A2UI Commands (v0.8)

Canvas currently accepts **A2UI v0.8** server→client messages:

| Message | Description |
|---------|-------------|
| `beginRendering` | Start rendering a surface |
| `surfaceUpdate` | Update components on a surface |
| `dataModelUpdate` | Update the data model |
| `deleteSurface` | Remove a surface |

Note: `createSurface` (v0.9) is **not yet supported**.

### CLI Push Examples

**Full JSONL push:**
```bash
cat > /tmp/a2ui-v0.8.jsonl <<'EOFA2'
{"surfaceUpdate":{"surfaceId":"main","components":[{"id":"root","component":{"Column":{"children":{"explicitList":["title","content"]}}}},{"id":"title","component":{"Text":{"text":{"literalString":"Canvas (A2UI v0.8)"},"usageHint":"h1"}}},{"id":"content","component":{"Text":{"text":{"literalString":"If you can read this, A2UI push works."},"usageHint":"body"}}}]}}
{"beginRendering":{"surfaceId":"main","root":"root"}}
EOFA2

openclaw nodes canvas a2ui push --jsonl /tmp/a2ui-v0.8.jsonl --node <id>
```

**Quick text smoke test:**
```bash
openclaw nodes canvas a2ui push --node <id> --text "Hello from A2UI"
```

---

## Triggering Agent Runs from Canvas

Canvas content can trigger new agent runs via deep links:

```javascript
window.location.href = "openclaw://agent?message=Review%20this%20design";
```

The app prompts for confirmation unless a valid key is provided.

---

## Security Notes

- Canvas scheme blocks **directory traversal** — files must live under the session root
- Local canvas content uses a custom URL scheme (no loopback server required)
- External `http(s)` URLs are only allowed when explicitly navigated
- No automatic external URL loading from canvas files

---

## Related Topics
- [nodes-guide.md](nodes-guide.md) — Node capabilities including canvas
- [macos-companion.md](macos-companion.md) — macOS menu bar app overview
- [android-companion.md](android-companion.md) — Android canvas support
