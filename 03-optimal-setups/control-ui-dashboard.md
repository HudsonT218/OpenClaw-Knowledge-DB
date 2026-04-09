# Control UI Dashboard

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/web/control-ui
- https://docs.openclaw.ai/web
- https://docs.openclaw.ai/start/getting-started
- https://docs.openclaw.ai/gateway/security

## Overview

The Control UI is OpenClaw's built-in browser-based management dashboard. It is a Vite + Lit single-page application served by the Gateway on the same port as the WebSocket interface (default: port 18789). It provides a full administration surface for managing agents, channels, sessions, logs, skills, memory, cron jobs, and gateway configuration — all without touching the CLI or config files directly.

**Quick access**: `http://127.0.0.1:18789/` (local) or run `openclaw dashboard` to open in browser.

---

## Architecture

- **Stack**: Vite + Lit (web components)
- **Served from**: Gateway port 18789 (same as WebSocket)
- **Assets location**: `dist/control-ui` (relative to install)
- **Enabled by default** when assets are present; toggle with `gateway.controlUi.enabled`
- **Language support**: 13 languages (en, zh-CN, zh-TW, pt-BR, de, es, ja-JP, ko, fr, tr, uk, id, pl) — lazy-loaded by browser locale

---

## Access Points

### Local Access (Default)

```
http://127.0.0.1:18789/
http://localhost:18789/
```

Device pairing is required even on localhost (first connection). After pairing, approve via CLI:

```bash
openclaw devices list
openclaw devices approve <requestId>
```

### Custom Base Path

```json5
{
  gateway: {
    controlUi: {
      basePath: "/openclaw/"   // serve UI at http://host:18789/openclaw/
    }
  }
}
```

### Remote Access via Tailscale (Recommended)

Keep Gateway on loopback and proxy via Tailscale Serve:

```bash
openclaw gateway --tailscale serve
# or manually:
tailscale serve https:443 / http://127.0.0.1:18789
```

Access at `https://<magicdns>/` with Tailscale identity verification.

### LAN Binding

```json5
{
  gateway: {
    bind: "lan"   // exposes on LAN IP; requires auth token
  }
}
```

### Tailnet Direct Binding

Bind directly to Tailscale network IP: `http://<tailscale-ip>:18789/`

### Public Internet (Tailscale Funnel)

Expose publicly via Tailscale Funnel with password protection. Not recommended without strong auth.

---

## Authentication

The Control UI enforces the same auth as the Gateway WebSocket:

| Method | Config | Use Case |
|--------|--------|----------|
| WebSocket token | `gateway.auth.token` | Standard; credentials sent via WebSocket handshake |
| Password | `gateway.auth.mode: "password"` | Browser-friendly login form |
| Tailscale identity | `gateway.auth.allowTailscale: true` | Automatic auth via Tailscale identity headers |
| Trusted-proxy headers | `gateway.auth.mode: "trusted-proxy"` | Operator-managed reverse proxy |

**Security flags to know**:
- `gateway.controlUi.allowInsecureAuth`: Break-glass for local HTTP only
- `gateway.controlUi.dangerouslyDisableDeviceAuth`: Severe downgrade — avoid in production

For non-loopback deployments, CORS must be explicitly configured:

```json5
{
  gateway: {
    controlUi: {
      allowedOrigins: [
        "https://my-openclaw.tailscale.net"
      ]
    }
  }
}
```

Note: wildcards are NOT supported in `allowedOrigins` for remote access.

---

## Feature Panels

### Chat Management

- Stream tool calls with live output cards during agent execution
- Message history with size-bounded responses (for UI safety)
- Stop/abort functionality via button or `/stop` command
- Per-session model/thinking/fast/verbose/reasoning overrides
- Full chat session browsing and message replay

### Sessions

- Sessions list with metadata and configuration overrides
- Per-session model, thinking mode, and tool profile overrides
- Session fork, rename, and cleanup operations
- `openclaw sessions cleanup --dry-run` — preview; `--enforce` — execute

### Channels

- Channel connection status with live indicators
- QR code login (for QR-based channels like WhatsApp)
- Per-channel configuration editor
- Channel-level test message sending

### Skills

- Skills catalog: status, enable/disable toggles
- One-click skill installation from ClawHub
- API key entry for skills requiring credentials
- Skill dependency and version information

### Configuration Editor

- Visual form rendering of `~/.openclaw/openclaw.json` with field metadata
- JSON5 schema validation before saving
- Config reload and Gateway restart from within the UI
- "Config schema + form rendering" with inline documentation

### Logs

- Live gateway file log tail (streams in real time)
- Log level filtering (debug, info, warn, error)
- Export logs for debugging

### Cron Job Manager

- List all scheduled cron jobs
- Add, edit, enable, disable, and manually run jobs
- Next-run time display

### Memory (Dream Diary Reader)

- Browse and review `DREAMS.md` entries
- Monitor memory promotion decisions from the dreaming system
- Review what was promoted to `MEMORY.md`

### Exec Approvals

- Review and approve/deny pending exec approval requests
- Manage allowlist for pre-approved commands
- Per-agent and per-session approval filters

### Nodes

- List connected node devices (iOS, Android, macOS)
- Node capabilities display (camera, canvas, location, voice)

### Instances / Presence

- List all Gateway instances on the network (via mDNS)
- Manual refresh for discovery

### Advanced / Debug

- Debug snapshots and health check runner
- Manual RPC calls (advanced use)
- Package and git-based update trigger with restart reporting

---

## Configuration Reference

Full `gateway.controlUi` config block:

```json5
{
  gateway: {
    controlUi: {
      enabled: true,                          // default: true (if assets exist)
      basePath: "/",                          // URL base path, default "/"
      allowedOrigins: [],                     // required for non-loopback CORS
      allowInsecureAuth: false,               // break-glass for plaintext HTTP
      dangerouslyDisableDeviceAuth: false     // never use in production
    }
  }
}
```

---

## Building Custom Control UI Versions

For teams wanting a branded or modified dashboard:

```bash
# Standard build
pnpm ui:build

# Build with custom base path
OPENCLAW_CONTROL_UI_BASE_PATH=/openclaw/ pnpm ui:build

# Development server (points at running Gateway)
pnpm ui:dev

# Dev server with custom gateway endpoint
# Use ?gatewayUrl= URL param in browser (fragment #token= is safer than query params)
```

Mount a custom build by pointing `gateway.controlUi.root` to a directory containing static assets.

---

## Development Access Pattern

```
http://localhost:5173/?gatewayUrl=http://localhost:18789
# or for token auth:
http://localhost:5173/#token=<your-token>
```

---

## Related Topics

- [../04-security/access-control.md](../04-security/access-control.md) — Gateway auth and device pairing
- [../03-optimal-setups/gateway-administration.md](gateway-administration.md) — Gateway admin commands
- [../09-faq/api-reference.md](../09-faq/api-reference.md) — REST and WebSocket API
- [../10-tips-and-tricks/advanced-config-patterns.md](../10-tips-and-tricks/advanced-config-patterns.md) — Config patterns
