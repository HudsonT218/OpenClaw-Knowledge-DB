# Canvas (macOS App)

The macOS app embeds an agent-controlled **Canvas panel** using `WKWebView`. It is a lightweight visual workspace for HTML/CSS/JS, A2UI, and small interactive UI surfaces.

---

## Where Canvas Lives

Canvas state is stored under Application Support:

```
~/Library/Application Support/OpenClaw/canvas/<session>/...
```

The Canvas panel serves files via a **custom URL scheme**:

```
openclaw-canvas://<session>/<path>
```

Examples:
- `openclaw-canvas://main/` → `<canvasRoot>/main/index.html`
- `openclaw-canvas://main/assets/app.css` → `<canvasRoot>/main/assets/app.css`
- `openclaw-canvas://main/widgets/todo/` → `<canvasRoot>/main/widgets/todo/index.html`

If no `index.html` exists at the root, the app shows a built-in scaffold page.

---

## Panel Behavior

- Borderless, resizable panel anchored near the menu bar (or mouse cursor)
- Remembers size/position per session
- Auto-reloads when local canvas files change
- Only one Canvas panel is visible at a time (session is switched as needed)
- Can be disabled from **Settings → Allow Canvas** (disabling returns `CANVAS_DISABLED` to canvas node commands)

---

## Agent API Surface

Canvas is exposed via the **Gateway WebSocket**, so the agent can:

| Operation | Description |
|-----------|-------------|
| Show/hide panel | Control visibility |
| Navigate to a path or URL | Load local canvas files or external URLs |
| Evaluate JavaScript | Run JS in the WebView |
| Capture a snapshot image | Take a screenshot of the Canvas |

### CLI Examples

```bash
openclaw nodes canvas present --node <id>
openclaw nodes canvas navigate --node <id> --url "/"
openclaw nodes canvas eval --node <id> --js "document.title"
openclaw nodes canvas snapshot --node <id>
```

**Navigation targets accepted by `canvas.navigate`:**
- Local canvas paths (e.g., `"/"`, `"/widgets/chart"`)
- `http(s)` URLs
- `file://` URLs

---

## A2UI in Canvas

A2UI is hosted by the Gateway canvas host and rendered inside the Canvas panel. When the Gateway advertises a Canvas host, the macOS app auto-navigates to the A2UI host page on first open.

**Default A2UI host URL:**
```
http://<gateway-host>:18789/__openclaw__/a2ui/
```

### A2UI Commands (v0.8)

Canvas accepts these A2UI v0.8 server→client messages:

| Message | Description |
|---------|-------------|
| `beginRendering` | Initialize rendering |
| `surfaceUpdate` | Update a surface |
| `dataModelUpdate` | Update the data model |
| `deleteSurface` | Remove a surface |

---

## Related

- [Canvas guide](canvas-guide.md) — general Canvas guide (browser workspace, agent API, A2UI v0.8, security)
- [Nodes guide](nodes-guide.md) — node capabilities including canvas commands
