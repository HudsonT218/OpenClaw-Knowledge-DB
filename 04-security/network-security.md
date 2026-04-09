# Network Security

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/channels/pairing

## Overview

The OpenClaw Gateway runs on port 18789 by default. This page covers how to secure network access, expose the Gateway safely for remote use, and harden the network surface area of a personal AI assistant that may have access to your files, shell, and communications.

---

## Default Bind: Local Only

By default, the Gateway binds to `127.0.0.1:18789` — accessible only from the local machine. This is the most secure configuration. Do not change this unless you have a specific use case requiring remote access.

```bash
# Verify what address the gateway is listening on
openclaw health --verbose
# Should show: target URL = http://127.0.0.1:18789
```

---

## Port Configuration

```json5
{
  gateway: {
    port: 18789,          // change if needed
    host: "127.0.0.1",   // change to "0.0.0.0" only with reverse proxy + HTTPS
  },
}
```

**Warning**: Changing `host` to `0.0.0.0` exposes the Gateway on all network interfaces, including public ones. Always combine this with a reverse proxy that terminates HTTPS before doing this.

---

## Exposing Gateway Remotely (with HTTPS)

If you run OpenClaw on a VPS or need remote access, never expose port 18789 directly. Use one of the following approaches:

### Option 1: Reverse Proxy (Recommended for VPS)

Keep Gateway bound to localhost and use nginx or Caddy as the HTTPS front-end.

**Caddy (easiest — automatic TLS)**:
```
openclaw.yourdomain.com {
    reverse_proxy localhost:18789
}
```
Caddy automatically provisions a Let's Encrypt certificate. No manual TLS configuration needed.

**nginx**:
```nginx
server {
    listen 443 ssl http2;
    server_name openclaw.yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/openclaw.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/openclaw.yourdomain.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384;
    
    location / {
        proxy_pass http://127.0.0.1:18789;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# Redirect HTTP to HTTPS
server {
    listen 80;
    server_name openclaw.yourdomain.com;
    return 301 https://$server_name$request_uri;
}
```

**Tip**: Add authentication at the nginx level (e.g., `auth_basic`) as an extra layer, especially if running the Control UI dashboard remotely.

---

### Option 2: Tailscale (Recommended for Personal Use)

Tailscale creates a private WireGuard mesh network. Zero open ports, no public exposure — your machines communicate as if on a local network.

```bash
# Install Tailscale
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up

# Serve the Gateway via Tailscale HTTPS
tailscale serve https:443 / http://127.0.0.1:18789
```

Then access the Control UI at `https://your-machine.tail12345.ts.net` from any device in your Tailscale network.

**Why Tailscale is the best personal option**:
- Zero public port exposure
- Automatic TLS (Tailscale issues certificates for your devices)
- Works through NAT and firewalls without port forwarding
- Access control via Tailscale ACLs

---

### Option 3: SSH Tunnel

For temporary personal access without any server configuration:
```bash
# Forward remote port 18789 to local port 18789
ssh -L 18789:localhost:18789 user@yourserver

# Or as a persistent background tunnel
ssh -fNL 18789:localhost:18789 user@yourserver

# Then access the gateway locally:
openclaw status   # works as if it's local
```

**Best for**: Quick access, debugging, or one-time sessions when you don't want to set up a permanent proxy.

---

## Firewall Configuration

If running on a VPS with a public IP, block direct access to port 18789:

```bash
# UFW (Ubuntu/Debian)
ufw deny 18789
ufw allow 443
ufw allow 80
ufw allow 22   # keep SSH open
ufw enable

# Verify
ufw status
```

```bash
# iptables (manual)
iptables -A INPUT -p tcp --dport 18789 -j DROP
iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

**Principle**: Port 18789 should only be accessible from localhost or via an encrypted tunnel. It should never be reachable directly from the public internet.

---

## Control UI Origin Allowlist

When accessing the Control UI from a non-localhost origin (e.g., via a reverse proxy at a domain):

```json5
{
  gateway: {
    controlUi: {
      enabled: true,
      allowedOrigins: [
        "https://openclaw.yourdomain.com",
        "https://your-machine.tail12345.ts.net",
      ],
    },
  },
}
```

Without this, you'll see `origin not allowed` errors in the dashboard. This is an intentional security check — the Gateway verifies that requests come from expected origins.

---

## WebSocket Security

The Control UI uses WebSocket connections for real-time updates. Key notes:
- `ws://` (plain WebSocket) is only secure on localhost — acceptable for local use
- `wss://` (WebSocket Secure) is required for any non-local deployment
- Device identity is required for non-secure (non-localhost) contexts — this prevents scripts on other pages from connecting to your Gateway

**Device identity flow**: When a browser first connects from a non-localhost origin, it completes a challenge-based device identity handshake. The device token is then stored in the browser for future reconnections. This is why the first connection from a new browser requires an extra step.

---

## Channel Security

OpenClaw communicates with messaging platforms via their APIs. Each channel has its own security surface:

| Channel | What to Protect | Risk |
|---------|----------------|------|
| Telegram | Bot token | Token theft allows anyone to impersonate your bot and read messages |
| WhatsApp | Meta app credentials | Similar token theft risk |
| Discord | Bot token + channel IDs | Bot token gives full Discord API access |
| iMessage | macOS BlueBubbles server | Local server with BlueBubbles; keep updated |
| Slack | App OAuth token | Slack app has workspace access |

**All bot tokens should**:
- Be stored only in `~/.openclaw/credentials/` (never in the main config if avoidable)
- Never be committed to git
- Be rotated if you suspect compromise
- Have minimum necessary permissions (Telegram bots are limited by design; Discord bots should use minimal scopes)

---

## Outbound Network Access

OpenClaw makes outbound requests to:
- Model provider APIs (Anthropic, OpenAI, Google, etc.)
- Channel APIs (Telegram, WhatsApp, etc.)
- Web search providers (if enabled)
- Skills that make external HTTP calls

For enterprise or highly sensitive setups, consider:

```json5
{
  gateway: {
    proxy: {
      http: "http://your-proxy:3128",    // route all outbound via proxy
      https: "http://your-proxy:3128",
      noProxy: "localhost,127.0.0.1",
    },
  },
}
```

Or use network-level egress controls (firewall rules, VPN routing) to limit which external endpoints OpenClaw can reach.

---

## TLS Certificate Verification

OpenClaw validates TLS certificates by default. Do not disable this in production:

```json5
// NEVER do this in production:
{
  gateway: {
    tls: {
      rejectUnauthorized: false,   // disables certificate validation — dangerous
    },
  },
}
```

Only acceptable use: testing against a self-signed certificate on a private development network.

---

## Rate Limiting the Gateway

For multi-user or shared setups where multiple people access the Gateway:

Consider adding rate limiting at the reverse proxy level to prevent abuse:

```nginx
# nginx rate limiting
limit_req_zone $binary_remote_addr zone=openclaw:10m rate=10r/s;

location / {
    limit_req zone=openclaw burst=20 nodelay;
    proxy_pass http://127.0.0.1:18789;
}
```

This prevents a single client from flooding the Gateway with requests that would exhaust your model API quotas.

---

## Security Hardening Summary

| Control | Default | Recommended |
|---------|---------|-------------|
| Gateway bind address | `127.0.0.1` | Keep as `127.0.0.1`; use proxy for remote |
| Remote access | None | Tailscale (personal) or nginx HTTPS (VPS) |
| Port 18789 firewall | Open | Block from public; allow only localhost |
| `dmPolicy` for channels | `pairing` | Keep as `pairing` |
| Control UI origins | Localhost only | Add explicit domains if remote |
| Bot tokens | In credentials dir | Never in main config or git |
| TLS verification | Enabled | Keep enabled |

---

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Full security checklist
- [access-control.md](access-control.md) — DM and device pairing
- [api-key-management.md](api-key-management.md) — Protecting API keys and tokens
- [../02-error-fixes/connection-errors.md](../02-error-fixes/connection-errors.md) — Connection error fixes
