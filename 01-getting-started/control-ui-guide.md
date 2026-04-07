# Control UI Guide

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/web/control-ui.md
- https://docs.openclaw.ai/web/webchat.md

## Overview

The **Control UI** is a browser-based dashboard served by the Gateway (Vite + Lit SPA). It speaks directly to the Gateway WebSocket and provides management access to all Gateway features.

**Default URL:** `http://<host>:18789/`

Optional path prefix: set `gateway.controlUi.basePath` (e.g. `/openclaw`).

---

## Quick Access (Local)

If the Gateway is running on the same machine:

- http://127.0.0.1:18789/ (or http://localhost:18789/)

If the page fails to load, start the Gateway first:
```bash
openclaw gateway
```

---

## Authentication

Auth is supplied during the WebSocket handshake:

- `connect.params.auth.token` — shared-secret token
- `connect.params.auth.password` — password
- Tailscale Serve identity headers (when `gateway.auth.allowTailscale: true`)
- Trusted-proxy identity headers (when `gateway.auth.mode: "trusted-proxy"`)

The dashboard settings panel keeps a token for the current browser tab session; passwords are not persisted. Onboarding generates a gateway token for shared-secret auth by default.

---

## Device Pairing (First Connection)

New browsers/devices require a **one-time pairing approval** — even on the same Tailnet.

**What you'll see:** `"disconnected (1008): pairing required"`

**To approve:**
```bash
# List pending requests
openclaw devices list

# Approve by request ID
openclaw devices approve <requestId>
```

If the browser retries with changed auth details, the previous request is superseded. Re-run `openclaw devices list` before approval.

**Rules:**
- Direct local loopback connections (`127.0.0.1` / `localhost`) are **auto-approved**
- Tailnet and LAN connects require explicit approval
- Each browser profile generates a unique device ID — switching browsers or clearing data requires re-pairing
- Revoke a device: `openclaw devices revoke --device <id> --role <role>`

---

## What the Control UI Can Do

### Chat
- Chat with the model via Gateway WebSocket (`chat.history`, `chat.send`, `chat.abort`, `chat.inject`)
- Stream tool calls + live tool output cards in real-time
- Stop button (calls `chat.abort`) or type `/stop`
- Aborted runs preserve partial assistant output in the UI and transcript

### Channels
- View built-in and plugin channel status
- QR login for channels that support it
- Per-channel config editing

### Sessions
- List sessions with per-session overrides for model, thinking, fast, verbose, reasoning

### Skills
- Status, enable/disable, install, API key updates for skills

### Cron Jobs
- List, add, edit, run, enable/disable cron jobs
- Run history per job
- Advanced: delete-after-run, best-effort delivery, model/thinking overrides per job

### Config Editor
- View/edit `~/.openclaw/openclaw.json`
- Form mode (rendered schema) or Raw JSON mode
- Apply + restart with validation
- Config writes include a base-hash guard to prevent concurrent-edit clobbering
- SecretRef values rendered read-only in form fields (prevents string corruption)
- Config writes preflight active SecretRef resolution before committing

### Nodes
- List nodes and their capabilities

### Exec Approvals
- Edit gateway or node allowlists
- Query ask policy for exec

### Dreams
- Enable/disable dreaming
- Read Dream Diary

### Debug
- Status, health, models snapshots
- Event log
- Manual RPC calls

### Logs
- Live tail of gateway file logs with filter and export

### Update
- Run package/git update + restart

---

## Cron Jobs Panel Notes

- Isolated jobs: delivery defaults to "announce summary" — switch to "none" for internal-only
- Channel/target fields appear when "announce" is selected
- Webhook mode: `delivery.mode = "webhook"`, `delivery.to` = HTTP(S) URL
- Set `cron.webhookToken` for bearer auth on webhook; omit to send without auth header
- Form validation is inline with field-level errors

---

## Chat Behavior Details

- `chat.send` is **non-blocking** — acks immediately with `{ runId, status: "started" }`
- Re-sending with same `idempotencyKey` returns `{ status: "in_flight" }` or `{ status: "ok" }` after completion
- `chat.history` strips: inline directive tags, plain-text tool-call XML, model control tokens, `NO_REPLY` entries
- `chat.history` is size-bounded for UI safety — oversized entries replaced with placeholder
- `chat.inject` appends an assistant note without triggering an agent run
- The chat header model/thinking pickers apply persistent session overrides via `sessions.patch`

---

## Language Support

Control UI localizes based on browser locale on first load.

**Supported locales:** `en`, `zh-CN`, `zh-TW`, `pt-BR`, `de`, `es`, `ja-JP`, `ko`, `fr`, `tr`, `uk`, `id`, `pl`

To change: **Overview → Gateway Access → Language**
- Non-English translations are lazy-loaded
- Selected locale saved in browser storage
- Missing keys fall back to English

---

## Tailnet Access (Recommended)

### Tailscale Serve (Preferred)

```bash
openclaw gateway --tailscale serve
```

Opens at `https://<magicdns>/` with HTTPS and optional tokenless auth via Tailscale identity.

### Bind to Tailnet + Token

```bash
openclaw gateway --bind tailnet --token "$(openssl rand -hex 32)"
```

Open at `http://<tailscale-ip>:18789/` and paste the token into UI settings.

---

## Non-Secure HTTP

Connections over plain HTTP (`http://<lan-ip>`) run in a **non-secure context** — the browser blocks WebCrypto. By default, OpenClaw blocks Control UI connections without device identity over insecure HTTP.

**Recommended fix:** Use HTTPS (Tailscale Serve) or open locally at `http://127.0.0.1:18789/`.

**Compatibility toggle (localhost only):**
```json5
{
  gateway: {
    controlUi: { allowInsecureAuth: true },
    bind: "tailnet",
    auth: { mode: "token", token: "replace-me" },
  },
}
```

`allowInsecureAuth` only relaxes localhost sessions in non-secure HTTP — does not bypass pairing or relax remote requirements.

**Break-glass only (do not use in production):**
```json5
{
  gateway: {
    controlUi: { dangerouslyDisableDeviceAuth: true },
  },
}
```

---

## Remote Dev Setup

For development with a remote Gateway:

```bash
pnpm ui:dev
```

Then open:
```
http://localhost:5173/?gatewayUrl=ws://<gateway-host>:18789
```

With auth:
```
http://localhost:5173/?gatewayUrl=wss://<host>:18789#token=<token>
```

**Notes:**
- `gatewayUrl` stored in localStorage; stripped from URL after bootstrap
- Pass token via URL fragment (`#token=`) to avoid server log/Referer leakage
- Set `gateway.controlUi.allowedOrigins` for non-loopback origins:

```json5
{
  gateway: {
    controlUi: {
      allowedOrigins: ["http://localhost:5173"],
    },
  },
}
```

---

## WebChat (macOS/iOS)

The macOS/iOS app includes a native **WebChat UI** that connects directly to the Gateway WebSocket:

- Same sessions and routing rules as other channels
- Deterministic routing: replies always go back to WebChat
- History always fetched from the gateway (no local file watching)
- Remote mode: tunnels the gateway WebSocket over SSH/Tailscale — no separate server needed

**Config option:** `gateway.webchat.chatHistoryMaxChars` — maximum character count for text fields in `chat.history` responses.

---

## Related Topics
- [tailscale-integration.md](../03-optimal-setups/tailscale-integration.md) — HTTPS setup with Tailscale
- [gateway-administration.md](../03-optimal-setups/gateway-administration.md) — Gateway CLI reference
- [access-control.md](../04-security/access-control.md) — Pairing and allowlists
