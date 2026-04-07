# WebChat Guide

WebChat is a native chat interface built into the Gateway. It connects via Gateway WebSocket — no embedded browser or separate static server required.

## Access

Local gateway (default):
```
http://127.0.0.1:18789/
```

Remote gateway via SSH tunnel:
```bash
ssh -N -L 18789:127.0.0.1:18789 user@host
# then open http://127.0.0.1:18789/
```

Remote gateway via Tailscale Serve: connect to the Tailscale HTTPS URL.

## Core operations

WebChat uses three Gateway RPC operations:

| Operation | Purpose |
|-----------|---------|
| `chat.history` | Load conversation history for a session |
| `chat.send` | Send a message to the agent |
| `chat.inject` | Append a note directly to the transcript (no agent run triggered) |

## History bounds

The Gateway may:
- Truncate long text fields
- Omit heavy metadata
- Replace oversized entries with `[chat.history omitted: message too large]`

Control the truncation threshold with:

```json5
{
  gateway: {
    webchat: {
      chatHistoryMaxChars: 50000,   // default; increase for longer history
    },
  },
}
```

## Display normalization

WebChat strips certain content from the displayed transcript:
- Delivery directives
- Tool-call XML payloads
- Internal control tokens
- Entries containing only the silent token `NO_REPLY` / `no_reply` are hidden entirely

This is cosmetic only — the Gateway stores full history.

## Aborted runs

If a run is aborted mid-stream, partial output remains visible in the UI. The Gateway persists this aborted partial text to transcript history (with abort metadata). Aborted entries appear in both `chat.history` and the UI.

## Tools panel

The Control UI Tools panel (accessible from WebChat) has two views:

- **Available Right Now** — shows runtime-effective tools for the current agent/session
- **Tool Configuration** — displays tool profiles and catalog semantics

## Availability

WebChat becomes read-only when the gateway is unreachable. History fetching always goes to the Gateway (not a local cache), so offline access is not supported.

## Authentication

WebChat authenticates via the Gateway's standard auth paths:

| Method | Config key |
|--------|-----------|
| Shared-secret token | `gateway.auth.token` / `OPENCLAW_GATEWAY_TOKEN` |
| Shared-secret password | `gateway.auth.password` / `OPENCLAW_GATEWAY_PASSWORD` |
| Tailscale identity | `gateway.auth.allowTailscale: true` |
| Trusted proxy | `gateway.auth.mode: "trusted-proxy"` |

`openclaw dashboard` copies a clean (non-tokenized) link and opens a browser. For headless environments it prints the link with SSH tunnel guidance.

## Session routing

WebChat uses the same session routing rules as other channels. Replies deterministically return to WebChat — they do not leak to other channels. The session key for WebChat follows the standard agent session key format.

## Configuration reference

```json5
{
  gateway: {
    webchat: {
      chatHistoryMaxChars: 50000,
    },
    port: 18789,
    bind: "local",         // "local" | "lan" | "all"
    auth: {
      mode: "token",       // "token" | "password" | "trusted-proxy" | "none"
      token: "...",
      allowTailscale: false,
    },
  },
}
```

## See also

- [Dashboard](../03-optimal-setups/dashboard-guide.md)
- [TUI guide](tui-guide.md)
- [Control UI guide](../01-getting-started/control-ui-guide.md)
- [Gateway authentication](gateway-authentication.md)
- [Remote access](remote-access.md)
