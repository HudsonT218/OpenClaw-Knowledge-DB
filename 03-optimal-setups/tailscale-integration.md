# Tailscale Integration

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/tailscale.md

## Overview

OpenClaw integrates with Tailscale to expose the Gateway dashboard and WebSocket securely. The Gateway binds to loopback while Tailscale provides HTTPS, routing, and (for Serve) identity-based auth.

**Three modes:**

| Mode | Description | Auth |
|------|-------------|------|
| `serve` | Tailnet-only via `tailscale serve` (HTTPS, identity headers) | Tailscale identity or token/password |
| `funnel` | Public HTTPS via `tailscale funnel` | Password required |
| `off` | No Tailscale automation (default) | Configured auth mode |

---

## Quick Start

```bash
# Start gateway with Tailscale Serve (tailnet-only, HTTPS)
openclaw gateway --tailscale serve

# Start gateway with Tailscale Funnel (public internet)
openclaw gateway --tailscale funnel --auth password
```

---

## Mode Details

### Tailnet-Only (Serve) — Recommended

```json5
{
  gateway: {
    bind: "loopback",
    tailscale: { mode: "serve" },
  },
}
```

- Gateway stays on `127.0.0.1`
- Tailscale Serve proxies with HTTPS
- Open: `https://<magicdns>/` (or `gateway.controlUi.basePath`)
- Identity headers available for tokenless auth (see below)

### Bind Directly to Tailnet IP

```json5
{
  gateway: {
    bind: "tailnet",
    auth: { mode: "token", token: "your-token" },
  },
}
```

- Gateway listens on Tailnet IP directly (no Serve/Funnel, no HTTPS)
- Connect from other Tailnet devices: `http://<tailscale-ip>:18789/`
- Loopback (`http://127.0.0.1:18789`) does **not** work in this mode

### Public Internet (Funnel)

```json5
{
  gateway: {
    bind: "loopback",
    tailscale: { mode: "funnel" },
    auth: { mode: "password", password: "replace-me" },
  },
}
```

- Publicly accessible via `https://<magicdns>/`
- Requires shared password (Funnel refuses to start without auth mode `password`)
- Prefer `OPENCLAW_GATEWAY_PASSWORD` env var over committing to disk

---

## Authentication

Set `gateway.auth.mode`:

| Mode | Description |
|------|-------------|
| `none` | No auth (private ingress only) |
| `token` | Default when `OPENCLAW_GATEWAY_TOKEN` is set |
| `password` | Shared secret via `OPENCLAW_GATEWAY_PASSWORD` or config |
| `trusted-proxy` | Identity-aware reverse proxy |

### Tailscale Identity Headers (Tokenless Serve Auth)

When `tailscale.mode = "serve"` and `gateway.auth.allowTailscale: true`:
- Control UI and WebSocket can authenticate via `tailscale-user-login` header
- OpenClaw verifies identity: resolves `x-forwarded-for` via `tailscale whois`, matches to header
- Only accepts when request arrives on loopback with Tailscale's `x-forwarded-*` headers
- **HTTP API endpoints** (`/v1/*`, `/tools/invoke`, `/api/channels/*`) do **not** use identity-header auth — they use normal gateway auth mode

To require explicit credentials even for Serve traffic:
```json5
{
  gateway: {
    auth: {
      allowTailscale: false,
      mode: "token",
    },
  },
}
```

**Security note:** Tokenless Serve auth assumes the gateway host is trusted. Disable `allowTailscale` if untrusted local code may run on the host.

---

## Browser Control via Remote Gateway

To use the browser tool on a remote machine:
- Run the Gateway on one machine
- Run a **node host** on the browser machine
- Keep both on the same tailnet

The Gateway proxies browser actions to the node — no separate Serve URL needed. Avoid Funnel for browser control; treat node pairing like operator access.

---

## Cleanup on Exit

```json5
{
  gateway: {
    tailscale: {
      mode: "serve",
      resetOnExit: true,  // undo tailscale serve/funnel on shutdown
    },
  },
}
```

---

## Prerequisites and Limits

| Requirement | Details |
|-------------|---------|
| Tailscale CLI | Must be installed and logged in |
| Serve — HTTPS | Must be enabled for your tailnet (CLI prompts if missing) |
| Funnel version | Requires Tailscale v1.38.3+ |
| Funnel — MagicDNS | Must be enabled |
| Funnel — HTTPS | Must be enabled |
| Funnel — node attr | Must have `funnel` attribute on the node |
| Funnel — macOS | Requires open-source Tailscale app variant |
| Funnel — ports | Only supports ports `443`, `8443`, `10000` over TLS |
| Funnel — identity headers | Funnel does **not** inject identity headers (unlike Serve) |

---

## bind Values Reference

| Value | Description |
|-------|-------------|
| `loopback` | Bind to `127.0.0.1` only (use with Serve/Funnel) |
| `tailnet` | Bind to Tailscale IP directly |
| `auto` | Prefer loopback; use `tailnet` for Tailnet-only access |

---

## Related Topics
- [bonjour-discovery.md](bonjour-discovery.md) — LAN/Bonjour discovery (complements Tailscale)
- [network-security.md](../04-security/network-security.md) — Network and port security
- [control-ui-guide.md](../01-getting-started/control-ui-guide.md) — Accessing the Control UI
