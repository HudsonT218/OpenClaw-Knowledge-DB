# VPS Deployment Guide

**Last Updated**: 2026-04-07 (Session 29 — new doc from official vps.md)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/vps.md

## Overview

Running OpenClaw on a VPS gives you an always-on gateway accessible from any device. The VPS becomes the authoritative host for state and workspace; you access it via the Control UI, SSH tunnels, or Tailscale.

---

## Supported VPS Providers

OpenClaw works on any Linux VPS. Tested and documented options:

| Provider | Notes |
|----------|-------|
| **DigitalOcean** | $6/mo Droplet works well — [guide](install-digitalocean.md) |
| **Hetzner** | Excellent price/performance — [guide](install-hetzner.md) |
| **Oracle Cloud** | Free-tier ARM (Ampere) available — [guide](install-oracle.md) |
| **Fly.io** | Container-based, auto-scaling — [guide](install-fly.md) |
| **GCP** | E2-micro free tier — [guide](install-gcp.md) |
| **Azure** | B1s VM — [guide](install-azure.md) |
| **Railway** | One-click deploy — [guide](install-railway.md) |
| **Northflank** | One-click deploy — [guide](install-northflank.md) |
| **Render** | Managed service — [guide](install-render.md) |
| **exe.dev** | Auto-HTTPS proxy — [guide](install-exe-dev.md) |
| **Raspberry Pi** | Local edge — [guide](install-raspberry-pi.md) |

---

## Quick Setup (Any Linux VPS)

```bash
# 1. Install Node.js 24
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt-get install -y nodejs

# 2. Install OpenClaw
npm i -g openclaw@latest

# 3. Run onboarding (installs systemd service)
openclaw onboard --install-daemon

# 4. Access via SSH tunnel (recommended)
ssh -N -L 18789:127.0.0.1:18789 user@your-vps
# Then open http://127.0.0.1:18789 locally
```

---

## Architecture

```
[Your Devices] ←→ SSH tunnel / Tailscale ←→ [VPS Gateway]
                                                    ↕
                                              Channel APIs
                                           (WhatsApp, Telegram…)
```

The VPS Gateway holds all state. Devices are "thin clients" — they view chat history and send messages via the Control UI or TUI.

---

## Security Defaults

> Keep the Gateway on loopback and access it via SSH tunnel or Tailscale Serve.

For team/shared agent deployments binding to LAN or tailnet, enable token or password authentication:

```json5
{
  gateway: {
    auth: {
      type: "token",
      token: "your-secret-token",
    },
  },
}
```

See [hardening-guide.md](../04-security/hardening-guide.md) for full security recommendations.

---

## Performance Optimization (ARM / Low-Power VMs)

For free-tier ARM instances (Oracle Cloud Ampere, etc.) or underpowered VMs, enable:

```bash
# Add to ~/.openclaw/.env or your systemd unit [Service] section
NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache
OPENCLAW_NO_RESPAWN=1
```

`NODE_COMPILE_CACHE` accelerates subsequent command startups after initial warming. `OPENCLAW_NO_RESPAWN=1` reduces process spawning overhead.

---

## systemd Service

For persistent VPS deployments, use a system-level (not user-level) systemd service:

```ini
[Unit]
Description=OpenClaw Gateway
After=network.target

[Service]
Type=simple
User=openclaw
ExecStart=/usr/bin/openclaw gateway start
Restart=always
RestartSec=2
TimeoutStartSec=90
Environment=NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache

[Install]
WantedBy=multi-user.target
```

Enable and start:
```bash
sudo systemctl enable --now openclaw-gateway.service
```

> **Tip:** Use SSD-backed storage for `~/.openclaw` state paths to minimize startup latency.

---

## Team Deployments

For a company/shared agent hosted on VPS:
- Use a **dedicated OS user** for the gateway process (e.g., `useradd -m openclaw`)
- Avoid signing into personal cloud accounts from the business runtime
- Isolate adversarial users across separate gateways or hosts
- Use Tailscale + token auth to control access

---

## Backups

The VPS is your single source of truth — back it up regularly:

```bash
# Create a snapshot
cp -r ~/.openclaw ~/.openclaw-backup-$(date +%F)

# Or export to remote
rsync -avz ~/.openclaw user@backup-host:~/openclaw-backups/
```

See [migration-and-backup.md](migration-and-backup.md) for full backup guide.

---

## Related Topics
- Platform-specific install guides: [DigitalOcean](install-digitalocean.md), [Hetzner](install-hetzner.md), [Oracle](install-oracle.md), [Fly.io](install-fly.md)
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Security hardening
- [../03-optimal-setups/tailscale-integration.md](../03-optimal-setups/tailscale-integration.md) — Tailscale for remote access
- [migration-and-backup.md](migration-and-backup.md) — Backup and restore
