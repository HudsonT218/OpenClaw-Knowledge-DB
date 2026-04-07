# RPC Adapters

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/rpc.md (2026-04-07)

---

## Overview

OpenClaw integrates external command-line tools through JSON-RPC interfaces using two distinct patterns: HTTP daemon (for signal-cli) and stdio child process (for legacy iMessage).

---

## Pattern A: HTTP Daemon (Signal CLI)

Signal uses `signal-cli` running as a background service with HTTP-based JSON-RPC communication.

**Key characteristics:**
- Server-Sent Events at `/api/v1/events` for streaming updates
- Health check endpoint at `/api/v1/check`
- When `channels.signal.autoStart=true`, OpenClaw owns the service lifecycle (starts/stops signal-cli automatically)

See the [Signal channel guide](../01-getting-started/channel-signal.md) for complete setup details.

---

## Pattern B: Stdio Child Process (Legacy iMessage)

The older iMessage RPC adapter spawns `imsg rpc` as a subprocess. JSON-RPC is line-delimited over stdin/stdout — one JSON object per line. No network daemon or TCP port required.

### Core Methods

| Method | Purpose |
|--------|---------|
| `watch.subscribe` | Receive notifications with `method: "message"` |
| `watch.unsubscribe` | Stop watching |
| `send` | Send a message |
| `chats.list` | List chats (for diagnostics) |

> **Recommendation:** Use BlueBubbles for new iMessage integrations. The stdio RPC adapter is the legacy method and is no longer the recommended path.

---

## General Adapter Principles

These apply to all RPC adapters:
- The Gateway controls process lifecycle (not the user manually)
- Clients should implement resilience patterns: timeouts, restart logic
- Prefer stable identifiers like `chat_id` over display names (display names can change)

---

## Related Docs

- [Signal Channel](../01-getting-started/channel-signal.md) — Signal setup with signal-cli HTTP daemon
- [iMessage Channel](../01-getting-started/channel-imessage.md) — iMessage via BlueBubbles (recommended) or legacy imsg
- [BlueBubbles Channel](../01-getting-started/channel-bluebubbles.md) — modern iMessage integration
