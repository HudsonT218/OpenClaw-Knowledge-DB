# Trusted Proxy Auth

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/trusted-proxy-auth.md

---

## Overview

`trusted-proxy` auth mode delegates authentication entirely to your reverse proxy. Your proxy handles all authentication (OAuth, OIDC, SAML) and passes user identity via a header. OpenClaw trusts the proxy and allows the connection based on the identity header.

> **Security-sensitive:** Misconfiguration can expose your Gateway to unauthorized access. Read this page carefully before enabling.

---

## When to Use

Use `trusted-proxy` when:

- You run OpenClaw behind an identity-aware proxy (Pomerium, Caddy + OAuth, nginx + oauth2-proxy, Traefik + forward auth)
- Your proxy handles all authentication and passes user identity via headers
- You're in a Kubernetes/container environment where the proxy is the only path to the Gateway
- You're hitting WebSocket `1008 unauthorized` errors (browsers can't pass tokens in WS payloads)

## When NOT to Use

- If your proxy doesn't authenticate users (just a TLS terminator or load balancer)
- If there's any path to the Gateway that bypasses the proxy
- If you're unsure whether your proxy correctly strips/overwrites forwarded headers
- If you only need personal single-user access (consider Tailscale Serve + loopback instead)

---

## How It Works

1. Reverse proxy authenticates users (OAuth/OIDC/SAML)
2. Proxy adds an identity header (e.g., `x-forwarded-user: nick@example.com`)
3. OpenClaw checks the request came from a **trusted proxy IP** (configured in `gateway.trustedProxies`)
4. OpenClaw extracts user identity from the configured header
5. If everything checks out, the request is authorized

### Control UI Behavior

When `trusted-proxy` is active, Control UI WebSocket sessions can connect without device pairing. Pairing is no longer the primary gate — your proxy auth policy and `allowUsers` become the effective access control.

---

## Configuration

```json5
{
  gateway: {
    bind: "lan",
    trustedProxies: ["10.0.0.1", "172.17.0.1"],  // CRITICAL: only your proxy's IPs

    auth: {
      mode: "trusted-proxy",
      trustedProxy: {
        userHeader: "x-forwarded-user",   // Header with authenticated user identity
        requiredHeaders: ["x-forwarded-proto", "x-forwarded-host"],  // Optional: must be present
        allowUsers: ["nick@example.com", "admin@company.org"],  // Optional: restrict users (empty = allow all)
      },
    },
  },
}
```

### Configuration Reference

| Field | Required | Description |
|-------|----------|-------------|
| `gateway.trustedProxies` | Yes | Array of proxy IPs to trust. Other IPs are rejected. |
| `gateway.auth.mode` | Yes | Must be `"trusted-proxy"` |
| `gateway.auth.trustedProxy.userHeader` | Yes | Header name with authenticated user identity |
| `gateway.auth.trustedProxy.requiredHeaders` | No | Headers that must be present for trust |
| `gateway.auth.trustedProxy.allowUsers` | No | User allowlist. Empty = allow all authenticated users. |

### Critical rules

- Trusted-proxy auth **rejects loopback-source requests** (`127.0.0.1`, `::1`, loopback CIDRs)
- Same-host loopback reverse proxies do **not** satisfy trusted-proxy auth
- For same-host loopback: use token/password auth instead

---

## Operator Scopes Header

Callers may optionally declare operator scopes with `x-openclaw-scopes`:

```
x-openclaw-scopes: operator.read
x-openclaw-scopes: operator.read,operator.write
x-openclaw-scopes: operator.admin,operator.write
```

Behavior:
- Header present: OpenClaw honors the declared scope set
- Header present but empty: declares **no** operator scopes
- Header absent: falls back to standard operator default scope set

---

## TLS Configuration

### Recommended: proxy handles TLS

Set `Strict-Transport-Security` at the proxy for the domain. Example header:
```
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

OpenClaw stays on loopback HTTP behind the proxy.

### Gateway handles TLS

```json5
{
  gateway: {
    tls: { enabled: true },
    http: {
      securityHeaders: {
        strictTransportSecurity: "max-age=31536000; includeSubDomains",
      },
    },
  },
}
```

**HSTS rollout guidance:** Start with `max-age=300` while validating; increase to `max-age=31536000` only after confidence is high.

---

## Proxy Setup Examples

### Pomerium

Pomerium passes identity in `x-pomerium-claim-email` and a JWT in `x-pomerium-jwt-assertion`.

```json5
{
  gateway: {
    bind: "lan",
    trustedProxies: ["10.0.0.1"],
    auth: {
      mode: "trusted-proxy",
      trustedProxy: {
        userHeader: "x-pomerium-claim-email",
        requiredHeaders: ["x-pomerium-jwt-assertion"],
      },
    },
  },
}
```

### nginx + oauth2-proxy

```json5
{
  gateway: {
    trustedProxies: ["10.0.0.1"],
    auth: {
      mode: "trusted-proxy",
      trustedProxy: { userHeader: "x-auth-request-email" },
    },
  },
}
```

nginx snippet:
```nginx
location / {
    auth_request /oauth2/auth;
    auth_request_set $user $upstream_http_x_auth_request_email;
    proxy_pass http://openclaw:18789;
    proxy_set_header X-Auth-Request-Email $user;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
}
```

### Traefik + Forward Auth

```json5
{
  gateway: {
    trustedProxies: ["172.17.0.1"],
    auth: {
      mode: "trusted-proxy",
      trustedProxy: { userHeader: "x-forwarded-user" },
    },
  },
}
```

---

## Security Checklist

Before enabling trusted-proxy auth:

- [ ] **Proxy is the only path** — Gateway port is firewalled from everything except your proxy
- [ ] **`trustedProxies` is minimal** — only actual proxy IPs, not entire subnets
- [ ] **No loopback proxy source** — trusted-proxy fails closed for loopback-source requests
- [ ] **Proxy strips headers** — proxy overwrites (not appends) `x-forwarded-*` headers from clients
- [ ] **TLS termination** — proxy handles TLS; users connect via HTTPS
- [ ] **`allowedOrigins` is explicit** — non-loopback Control UI uses explicit `gateway.controlUi.allowedOrigins`
- [ ] **`allowUsers` is set** (recommended) — restrict to known users
- [ ] **No mixed token config** — don't set both `gateway.auth.token` and `trusted-proxy` mode

> `openclaw security audit` will flag trusted-proxy auth with a **critical** severity finding. This is intentional — a reminder that you've delegated security to your proxy.

---

## Troubleshooting

| Error | Cause | Fix |
|-------|-------|-----|
| `trusted_proxy_untrusted_source` | Request not from `trustedProxies` IP | Check if proxy IP changed (Docker IPs can change); use `docker inspect` to verify |
| `trusted_proxy_loopback_source` | Proxy connecting from 127.0.0.1 | Use token/password auth for same-host loopback, or route through non-loopback address |
| `trusted_proxy_user_missing` | User header empty or missing | Check proxy config passes identity headers |
| `trusted_proxy_missing_header_*` | Required header not present | Check proxy config for specific header |
| `trusted_proxy_user_not_allowed` | User not in `allowUsers` | Add user to allowlist or remove allowlist |
| `trusted_proxy_origin_not_allowed` | Browser origin failed Control UI check | Add origin to `gateway.controlUi.allowedOrigins` |
| WebSocket still failing | Proxy not supporting WS upgrades | Ensure proxy passes `Upgrade` + `Connection` headers; passes identity headers on WS requests |
| `mixed_trusted_proxy_token` | Both token and trusted-proxy configured | Remove the shared token, or switch to `token` auth mode |

---

## Related

- [Security](../04-security/hardening-guide.md) — full security guide
- [Remote Access](remote-access.md) — other remote access patterns
- [Tailscale Integration](tailscale-integration.md) — simpler alternative for tailnet-only access
- [Network Security](../04-security/network-security.md) — network and port security
