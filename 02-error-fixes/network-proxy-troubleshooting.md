# Network and Proxy Troubleshooting

**Last Updated**: 2026-04-08
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/gateway/security
- https://docs.openclaw.ai/gateway/trusted-proxy-auth
- https://docs.openclaw.ai/gateway/network-model
- https://github.com/openclaw/openclaw/issues/60035
- https://github.com/openclaw/openclaw/issues/43821

## Overview

This page covers network-related configuration and troubleshooting: proxy setups for corporate/restricted environments, TLS configuration behind reverse proxies, firewall rules, mDNS hardening, Docker port security, and Tailscale integration issues.

---

## HTTP/HTTPS Proxy for Outbound Connections

OpenClaw respects standard proxy environment variables for outbound HTTP requests (to LLM providers, tools, webhooks):

```bash
export HTTP_PROXY=http://proxy.corp.example.com:8080
export HTTPS_PROXY=http://proxy.corp.example.com:8080
export NO_PROXY=localhost,127.0.0.1,.local,.internal
```

Set these before starting the Gateway:

```bash
HTTP_PROXY=http://proxy.corp.example.com:8080 \
HTTPS_PROXY=http://proxy.corp.example.com:8080 \
NO_PROXY=localhost,127.0.0.1 \
openclaw gateway
```

Or add to the systemd service:

```ini
[Service]
Environment="HTTP_PROXY=http://proxy.corp.example.com:8080"
Environment="HTTPS_PROXY=http://proxy.corp.example.com:8080"
Environment="NO_PROXY=localhost,127.0.0.1,.internal"
```

### Proxy Protocols Supported

| Protocol | Format |
|---------|--------|
| HTTP proxy | `http://host:port` |
| HTTPS proxy | `https://host:port` |
| SOCKS5 proxy | `socks5://host:port` |
| Authenticated proxy | `http://user:pass@host:port` |

### What Uses the Proxy

The proxy applies to:
- LLM API calls to all cloud providers
- Web fetch tool (`tools.web.fetch`)
- Web search tool (`tools.web.search`)
- Webhook outbound calls
- Plugin HTTP requests

**What does NOT use the proxy (current limitation):**
- Slack Socket Mode WebSocket connections (workaround: use proxy env vars, and as of recent versions Slack honors ambient settings)
- Browser/CDP connections — requires separate Playwright proxy config

> **Note:** Full declarative proxy config (`proxy.url` in `openclaw.json`) is proposed in issue #60035 but not yet implemented. Environment variables are the supported mechanism as of April 2026.

### Per-Provider Transport Overrides (v2026.4.5+)

v2026.4.5 introduced transport-level overrides for model provider requests:

```json5
{
  models: {
    providers: {
      anthropic: {
        transport: {
          proxy: "http://proxy.corp.example.com:8080",
          headers: {
            "X-Custom-Header": "value"
          },
          tlsSkipVerify: false,  // never set true in production
        },
      },
    },
  },
}
```

---

## SSL/TLS Configuration

### TLS Behind a Reverse Proxy

When Caddy, nginx, or another proxy terminates TLS in front of the Gateway:

1. **Keep Gateway on loopback** — the proxy handles public TLS, Gateway handles only local connections
2. **Set trusted proxies** — so Gateway trusts forwarded headers from the proxy

```json5
{
  gateway: {
    trustedProxies: ["127.0.0.1", "10.0.0.1"],  // proxy IP(s) only
  },
}
```

3. **Disable Tailscale auth if using a separate proxy:**

```json5
{
  gateway: {
    auth: {
      allowTailscale: false,  // must disable if you have another proxy in front
    },
  },
}
```

4. **Set HSTS on the proxy**, not on the loopback Gateway connection.

### Self-Signed Certificates

For internal CAs or development:

```bash
# Set the CA bundle for Node.js
export NODE_EXTRA_CA_CERTS=/path/to/internal-ca.crt
openclaw gateway
```

For a provider-specific self-signed cert:

```json5
{
  models: {
    providers: {
      my-internal-api: {
        baseUrl: "https://internal.example.com/v1",
        transport: {
          caCert: "/path/to/internal-ca.crt",
        },
      },
    },
  },
}
```

### TLS Verification Errors

**Error:** `SSL certificate verify failed` or `SELF_SIGNED_CERT_IN_CHAIN`

**Cause:** Your proxy or local LLM server uses a certificate not trusted by the system.

**Fix:**
```bash
# Option 1: Add CA to system trust store (Ubuntu/Debian)
sudo cp internal-ca.crt /usr/local/share/ca-certificates/
sudo update-ca-certificates

# Option 2: Point Node.js to the CA
export NODE_EXTRA_CA_CERTS=/path/to/ca.crt

# Option 3: For a custom provider only (never do this in prod):
# transport.tlsSkipVerify: true  ← insecure, for debugging only
```

---

## Firewall Configuration

### Standard UFW Setup (Ubuntu/Debian VPS)

```bash
# Block direct Gateway port — only proxy should access it
ufw deny 18789

# Allow HTTPS via reverse proxy
ufw allow 443
ufw allow 80

# Allow SSH (don't lock yourself out)
ufw allow 22

ufw enable
```

### Docker Firewall Issue

Docker bypasses UFW by default — port-published containers are accessible even when UFW blocks the port. Fix using the `DOCKER-USER` chain:

```bash
# Block all new connections to Docker-exposed ports by default
iptables -I DOCKER-USER -m conntrack --ctstate NEW -j DROP

# Then allow specific IPs
iptables -I DOCKER-USER -s 10.0.0.0/8 -m conntrack --ctstate NEW -j ACCEPT
```

Or use Docker's bind address to restrict to loopback:

```yaml
# docker-compose.yml
services:
  openclaw:
    ports:
      - "127.0.0.1:18789:18789"  # loopback only
```

### Outbound Firewall Rules

OpenClaw needs outbound HTTPS (port 443) to all LLM provider APIs. Minimum whitelist:

| Provider | Domains to Allow |
|---------|-----------------|
| Anthropic | api.anthropic.com |
| OpenAI | api.openai.com, auth.openai.com |
| Google | generativelanguage.googleapis.com |
| Groq | api.groq.com |
| OpenRouter | openrouter.ai |
| DeepSeek | api.deepseek.com |

For local models (Ollama): only localhost traffic needed.

---

## Corporate Network Setup

### Common Corporate Network Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| All provider calls fail | Corporate proxy not configured | Set `HTTP_PROXY`/`HTTPS_PROXY` env vars |
| Proxy auth failures | Proxy requires NTLM/Kerberos | Use authenticated proxy URL: `http://user:pass@proxy:8080` |
| SSL handshake failures | Corporate MITM cert not trusted | `NODE_EXTRA_CA_CERTS=/path/to/corp-ca.crt` |
| Slack Socket Mode broken | Proxy not handling WebSocket upgrade | Ensure proxy supports WebSocket (or use Slack HTTP mode) |
| Only some providers fail | Provider-specific routing issues | Use per-provider transport proxy override |

### PAC File Proxy

If your corporate network uses a PAC (Proxy Auto-Config) file, Node.js does not natively parse PAC files. Workaround: determine the relevant proxy servers from your PAC file and set them explicitly in environment variables or use a local proxy tool like `px` or `cntlm` to translate PAC rules to a local proxy.

---

## Trusted Proxy Authentication

Use this when you want a reverse proxy (nginx, Caddy, Pomerium, Traefik) to handle user authentication and pass identity to OpenClaw.

### Configuration

```json5
{
  gateway: {
    trustedProxies: ["10.0.0.1"],    // your proxy's IP — ONLY this proxy
    auth: {
      trustedProxy: {
        userHeader: "x-forwarded-user",  // header your proxy sets
        requiredHeaders: {               // optional: require additional headers
          "x-auth-verified": "true",
        },
        allowUsers: [                    // optional: restrict to specific users
          "alice@example.com",
          "bob@example.com",
        ],
      },
    },
  },
}
```

### Common Proxy Implementations

| Proxy | Identity Header | Notes |
|-------|----------------|-------|
| Pomerium | `x-pomerium-claim-email` | Includes JWT assertion header |
| Caddy + oauth2 plugin | `X-Forwarded-User` | Set with authenticated email |
| nginx + oauth2-proxy | `x-auth-request-email` | After external OIDC auth |
| Traefik forward auth | `x-forwarded-user` | Standard forwarded user header |

### Critical Security Warnings

- **Never** use `trustedProxies: ["127.0.0.1"]` — loopback requests are rejected by design
- Your proxy must **overwrite** (not append) forwarded headers to prevent header injection
- Firewall the Gateway port so only the proxy IP can reach it
- If your proxy doesn't authenticate users (pure TLS terminator), do **not** enable trusted-proxy auth

### Operator Scopes via Header

Trusted-proxy requests can optionally declare permission levels:

```
x-openclaw-scopes: operator.read
x-openclaw-scopes: operator.write
x-openclaw-scopes: operator.admin
```

---

## mDNS Discovery Hardening

The Gateway broadcasts its presence via mDNS (`_openclaw-gw._tcp` on port 5353). On corporate or shared networks, minimize discovery surface:

```json5
{
  discovery: {
    mdns: {
      mode: "minimal",  // "full" | "minimal" (recommended) | "off"
    },
  },
}
```

| Mode | What is exposed |
|------|----------------|
| `full` | Gateway URL, CLI path, SSH port metadata |
| `minimal` (recommended) | Gateway URL only — no filesystem paths |
| `off` | No mDNS broadcast |

Use `"off"` in corporate environments where mDNS reconnaissance is a concern.

---

## Tailscale Integration Issues

### Problem: Tailscale auth not working after adding reverse proxy

**Cause:** Tailscale identity headers come from the Tailscale network. When you put a proxy in front, the headers may be forwarded but the Gateway rejects them.

**Fix:** Disable `allowTailscale` when using a separate proxy:
```json5
{ gateway: { auth: { allowTailscale: false } } }
```
Then use token or trusted-proxy auth instead.

### Problem: Can't reach Gateway on Tailnet from mobile

**Fix:** Use `tailscale serve` instead of direct WebSocket connections:
```bash
tailscale serve https:443 / http://127.0.0.1:18789
```
This gives you a stable `https://<host>.ts.net` URL that works from any Tailscale-connected device including mobile.

### Problem: WebSocket disconnects through Tailscale

**Cause:** Tailscale Funnel (public internet) has a 30-second TCP idle timeout.

**Fix:** Use `wss://` with keepalive pings. Or switch to Tailscale Serve (Tailnet-only, no Funnel timeout issue).

---

## Connection Error Quick Reference

| Error | Likely Cause | Fix |
|-------|-------------|-----|
| `ECONNREFUSED :18789` | Gateway not running | `openclaw gateway` / `systemctl start openclaw` |
| `ECONNREFUSED :443` | Reverse proxy not running | Start Caddy/nginx |
| `UNABLE_TO_VERIFY_LEAF_SIGNATURE` | Untrusted cert | Add CA to `NODE_EXTRA_CA_CERTS` |
| `ENOTFOUND api.anthropic.com` | DNS failure or proxy needed | Check DNS + set proxy env vars |
| `ETIMEDOUT` (provider) | Corporate firewall blocking outbound 443 | Work with network team for allowlist |
| `407 Proxy Authentication Required` | Proxy auth needed | Add credentials to proxy URL |
| `origin not allowed` (WebSocket) | CORS origin not allowlisted | Add origin to `gateway.controlUi.allowedOrigins` |

---

## Related Topics

- [../04-security/network-security.md](../04-security/network-security.md) — Network security overview
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Full security checklist
- [../02-error-fixes/connection-errors.md](connection-errors.md) — Connection error fixes
- [../01-getting-started/kubernetes-deployment.md](../01-getting-started/kubernetes-deployment.md) — Kubernetes network setup
