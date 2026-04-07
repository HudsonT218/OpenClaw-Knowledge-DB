# exe.dev Deployment

**Last Updated**: 2026-04-07 (Session 22)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/exe-dev.md (2026-04-07)

---

## Overview

**exe.dev** provides instant cloud VMs accessible at `https://<vm-name>.exe.xyz`. It offers one of the fastest paths to a publicly accessible OpenClaw Gateway — no terminal required if you use the automated Shelley setup.

---

## Quick Start (Shelley Automated Setup)

1. Go to **https://exe.new/openclaw**
2. Enter your credentials
3. Select **"Agent"** next to your VM and wait for Shelley to provision
4. Access `https://<vm-name>.exe.xyz/` and authenticate with your shared secret
5. Approve device pairing: `openclaw devices approve <requestId>`

Shelley automates: installation, authentication configuration, nginx proxy setup (with WebSocket support), and device pairing verification.

---

## Manual Installation

### Step 1: Create and Access VM

```bash
ssh exe.dev new
ssh <vm-name>.exe.xyz
```

> Keep VM state intact — OpenClaw stores configuration and workspace data in `~/.openclaw/`.

### Step 2: Install Dependencies

```bash
sudo apt-get update
sudo apt-get install -y git curl jq ca-certificates openssl
```

### Step 3: Install OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### Step 4: Configure nginx Proxy

Edit `/etc/nginx/sites-enabled/default` to forward external port 8000 traffic to OpenClaw's internal port 18789, with WebSocket and proxy header support:

```nginx
server {
    listen 8000;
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
```

```bash
sudo nginx -t && sudo systemctl reload nginx
```

### Step 5: Access and Authorize

```bash
# Get your auth token for browser access
openclaw config get gateway.auth.token

# Approve connected devices
openclaw devices approve <requestId>
```

---

## Updates

```bash
npm i -g openclaw@latest
openclaw doctor
openclaw gateway restart
openclaw health
```

---

## Comparison with Other Cloud Options

| Platform | Terminal Required | Speed | Notes |
|----------|-----------------|-------|-------|
| exe.dev (Shelley) | No | Fastest | Automated via Shelley agent |
| exe.dev (manual) | Yes | Fast | nginx proxy config needed |
| Northflank | No | Fast | One-click template |
| Railway | No | Fast | Blueprint template |
| Render | No | Moderate | Blueprint YAML |

---

## Related Topics

- [installation.md](installation.md) — All install methods overview
- [install-northflank.md](install-northflank.md) — Another no-terminal cloud option
- [install-railway.md](install-railway.md) — Railway deployment
