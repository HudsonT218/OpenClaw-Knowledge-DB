# macOS WebChat (Native)

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/webchat.md

## Overview

The macOS menu bar app integrates WebChat as a native **SwiftUI component** — a sandboxed chat interface connected directly to the Gateway WebSocket. It uses the **main session** for the selected agent by default.

---

## Connection Modes

| Mode | Data Plane |
|------|-----------|
| **Local mode** | Direct connection to the local Gateway WebSocket |
| **Remote mode** | Gateway control port forwarded via SSH tunnel |

---

## Session Behavior

- Defaults to the **primary session** (`main` or `global`) for the chosen agent
- Users can switch between sessions as needed
- Onboarding uses a separate dedicated session
- Chat history returns normalized transcript rows: directive tags, tool-call XML, and control tokens are stripped

---

## Gateway WebSocket Methods Used

| Method | Purpose |
|--------|---------|
| `chat.history` | Fetch conversation history (normalized) |
| `chat.send` | Send a message |
| `chat.abort` | Abort the current agent turn |
| `chat.inject` | Inject a message without triggering agent |

Events subscribed to: `chat`, `agent`, `presence`, `tick`, `health`

---

## Launching WebChat

From the menu bar: **Lobster menu → Open Web Chat**

From CLI (for debugging):
```bash
dist/OpenClaw.app/Contents/MacOS/OpenClaw --webchat
```

---

## Debugging

```bash
# Stream WebChat Swift UI logs
./scripts/clawlog.sh
# Subsystem: ai.openclaw, category: WebChatSwiftUI

log stream --predicate 'subsystem == "ai.openclaw" AND category CONTAINS "WebChatSwiftUI"'
```

---

## Limitations

- Remote mode restricts forwarding to the **Gateway WebSocket control port only**
- The native UI is optimized for chat sessions, not full browser sandboxing
- Unlike the browser-based WebChat at `/web/webchat`, the native view is a SwiftUI component with fewer customization options

---

## Related

- [webchat-guide.md](../03-optimal-setups/webchat-guide.md) — Full WebChat reference (all platforms)
- [macos-remote-control.md](macos-remote-control.md) — Remote SSH/WS control
- [macos-overview.md](macos-overview.md) — macOS platform overview
- [canvas-guide.md](canvas-guide.md) — Canvas panel for rich agent UIs
