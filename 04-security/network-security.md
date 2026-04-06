# Network Security

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/gateway/configuration

## Overview

The OpenClaw Gateway runs on port 18789 by default. This page covers how to secure network access.

## Default Bind: Local Only

By default, the Gateway binds to `127.0.0.1:18789` — accessible only from the local machine. This is the most secure configuration. Do not change this unless you have a specific use case.

## Port Configuration

```json5
{
  gateway: {
    port: 18789,     // change if needed
    host: "127.0.0.1",  // change to "0.0.0.0" only with reverse proxy + HTTPS
  },
}
```

## Exposing Gateway Remotely (with HTTPS)

If you run OpenClaw on a VPS or need remote access:

### Option 1: Reverse Proxy (Recommended)

Keep Gateway bound to localhost and use nginx/Caddy as the HTTPS front-end:

**Caddy (easiest)**:
```
openclaw.yourdomain.com {
    reverse_proxy localhost:18789
}
```

**nginx**:
```nginx
server {
    listen 443 ssl http2;
    server_name openclaw.yourdomain.com;
    
    ssl_certificate /etc/letsencrypt/live/openclaw.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/openclaw.yourdomain.com/privkey.pem;
    
    location / {
        proxy_pass http://127.0.0.1:18789;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Option 2: Tailscale (Zero-Config VPN)

OpenClaw supports Tailscale Serve for secure remote Control UI access. This is the recommended approach for personal use without exposing public ports.

```bash
tailscale serve https:443 / http://127.0.0.1:18789
```

### Option 3: SSH Tunnel

For personal access without any server configuration:
```bash
ssh -L 18789:localhost:18789 user@yourserver
# Then access http://localhost:18789 locally
```

## Firewall Configuration

If running on a VPS, block direct access to port 18789 and only allow HTTPS (443):

```bash
# UFW (Ubuntu/Debian)
ufw deny 18789
ufw allow 443
ufw allow 80
ufw enable
```

## Control UI Origin Allowlist

When accessing from a non-localhost origin:

```json5
{
  gateway: {
    controlUi: {
      enabled: true,
      allowedOrigins: [
        "https://openclaw.yourdomain.com",
      ],
    },
  },
}
```

Without this, you'll see `origin not allowed` errors.

## WebSocket Security

The Control UI uses WebSocket connections. Key notes:
- WS (`ws://`) is only secure on localhost
- WSS (`wss://`) is required for any non-local deployment
- Device identity is required for non-secure (non-localhost) contexts

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Full security checklist
- [access-control.md](access-control.md) — DM and device pairing
- [../02-error-fixes/connection-errors.md](../02-error-fixes/connection-errors.md) — Connection error fixes
