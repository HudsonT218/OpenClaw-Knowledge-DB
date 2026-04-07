# Dashboard Guide

The Gateway dashboard is the browser-based Control UI served at `/` on the gateway port (default: `http://127.0.0.1:18789/`).

> **Security note:** The Control UI is an **admin surface** — chat, config, and exec approvals. Do not expose it publicly. The UI stores dashboard tokens in `sessionStorage` (current browser tab only), not `localStorage`, and strips them from the URL after load.

## Quick open

```bash
openclaw dashboard
```

This copies a clean (non-tokenized) link and opens a browser. On headless environments, it prints the link with SSH tunnel guidance.

For a SecretRef-managed token, `openclaw dashboard` intentionally prints a non-tokenized URL (avoids exposing externally managed tokens in shell logs, clipboard history, or browser-launch arguments).

## Access methods

| Scenario | Recommended method |
|----------|--------------------|
| Local gateway | `http://127.0.0.1:18789/` directly |
| Remote (secure) | Tailscale Serve (HTTPS) |
| Remote (admin) | SSH tunnel: `ssh -N -L 18789:127.0.0.1:18789 user@host` |
| Reverse proxy | Trusted-proxy mode (`gateway.auth.mode: "trusted-proxy"`) |

Prefer localhost, Tailscale Serve, or an SSH tunnel. Avoid public HTTP exposure.

## Authentication

The dashboard authenticates at the WebSocket handshake. Supported auth paths:

| Method | Config key | Notes |
|--------|-----------|-------|
| Shared-secret token | `gateway.auth.token` / `OPENCLAW_GATEWAY_TOKEN` | Copy-paste into Control UI settings |
| Shared-secret password | `gateway.auth.password` / `OPENCLAW_GATEWAY_PASSWORD` | Not persisted across page reloads |
| Tailscale identity | `gateway.auth.allowTailscale: true` | No manual secret needed |
| Trusted proxy | `gateway.auth.mode: "trusted-proxy"` | Reverse proxy supplies identity headers |

Connect auth precedence: explicit shared token/password → explicit device token → stored device token → bootstrap token.

## Troubleshooting "unauthorized" / 1008 errors

**Step 1 — Verify gateway is reachable:**
```bash
openclaw status           # local
# For remote: SSH tunnel first, then check http://127.0.0.1:18789/
```

**Step 2 — Retrieve the shared secret:**
```bash
# Token
openclaw config get gateway.auth.token

# Password (if configured)
# Resolve OPENCLAW_GATEWAY_PASSWORD in your shell

# No shared secret configured?
openclaw doctor --generate-gateway-token
```

**Step 3 — Paste the token/password** into the dashboard settings auth field, then connect.

**Token drift (`AUTH_TOKEN_MISMATCH`):**
- Clients do one automatic trusted retry with a cached device token when the gateway sends retry hints.
- If auth still fails after retry, follow the [Token drift recovery checklist](../03-optimal-setups/cli-devices.md#token-drift-recovery-checklist).

**Tailscale async path note:** On the Tailscale Serve Control UI path, failed concurrent retry attempts for the same `{scope, ip}` are serialized; the second concurrent bad retry may already see `retry later`.

## Configuration reference

```json5
{
  gateway: {
    port: 18789,
    bind: "local",          // "local" | "lan" | "all"
    controlUi: {
      basePath: "/",        // override if behind a sub-path proxy
    },
    auth: {
      mode: "token",        // "token" | "password" | "trusted-proxy" | "none"
      token: "...",         // or use OPENCLAW_GATEWAY_TOKEN env var
      password: "...",      // or use OPENCLAW_GATEWAY_PASSWORD env var
      allowTailscale: false,
    },
    remote: {
      url: "ws://...",      // remote gateway WebSocket URL
      token: "...",
      password: "...",
    },
  },
}
```

## Language picker

The UI language picker is at **Overview → Gateway Access → Language** (part of the access card, not the Appearance section).

Supported languages: English, Chinese (simplified/traditional), Portuguese, German, Spanish, Japanese, Korean, French, Turkish, Ukrainian, Indonesian, Polish.

## See also

- [Control UI guide](../01-getting-started/control-ui-guide.md) — features: chat, channels, sessions, cron, config, skills
- [WebChat guide](webchat-guide.md)
- [Trusted proxy auth](trusted-proxy-auth.md)
- [Tailscale integration](tailscale-integration.md)
- [Remote access](remote-access.md)
- [CLI devices](cli-devices.md) (token drift recovery)
