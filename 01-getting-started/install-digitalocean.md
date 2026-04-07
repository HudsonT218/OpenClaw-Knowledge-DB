# DigitalOcean Deployment

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/digitalocean.md

---

## Overview

Run a persistent OpenClaw Gateway on a DigitalOcean Droplet. About 20 minutes from signup to running assistant.

---

## Prerequisites

- DigitalOcean account
- SSH key pair (or willingness to use password auth)
- About 20 minutes

---

## Setup Steps

### 1. Create a Droplet

**Recommended specs:**
- **Region:** Closest to you
- **Image:** Ubuntu 24.04 LTS (use a clean base image — avoid third-party Marketplace 1-click images unless you have reviewed their startup scripts)
- **Size:** Basic, Regular, 1 vCPU / 1 GB RAM / 25 GB SSD
- **Authentication:** SSH key (recommended)

### 2. Connect and Install

```bash
ssh root@YOUR_DROPLET_IP

apt update && apt upgrade -y

# Install Node.js 24
curl -fsSL https://deb.nodesource.com/setup_24.x | bash -
apt install -y nodejs

# Install OpenClaw
curl -fsSL https://openclaw.ai/install.sh | bash
openclaw --version
```

### 3. Run Onboarding

```bash
openclaw onboard --install-daemon
```

The wizard walks you through model auth, channel setup, gateway token generation, and daemon installation (systemd).

### 4. Add Swap (Recommended for 1 GB Droplets)

```bash
fallocate -l 2G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

### 5. Verify the Gateway

```bash
openclaw status
systemctl --user status openclaw-gateway.service
journalctl --user -u openclaw-gateway.service -f
```

---

## Access the Control UI

The gateway binds to loopback by default. Choose one option:

### Option A: SSH Tunnel (Simplest)

```bash
# From your local machine
ssh -L 18789:localhost:18789 root@YOUR_DROPLET_IP
```

Then open `http://localhost:18789`.

### Option B: Tailscale Serve

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
openclaw config set gateway.tailscale.mode serve
openclaw gateway restart
```

Then open `https://<magicdns>/` from any device on your tailnet.

### Option C: Tailnet Bind (No Serve)

```bash
openclaw config set gateway.bind tailnet
openclaw gateway restart
```

Then open `http://<tailscale-ip>:18789` (token required).

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Gateway will not start | Run `openclaw doctor --non-interactive` and check logs: `journalctl --user -u openclaw-gateway.service -n 50` |
| Port already in use | Run `lsof -i :18789` to find the process, then stop it |
| Out of memory | Verify swap is active with `free -h`. If still hitting OOM, use API-based models (Claude, GPT) rather than local models, or upgrade to a 2 GB Droplet |

---

## Next Steps

- [Channels](channel-configuration.md) — connect Telegram, WhatsApp, Discord, and more
- [Gateway Configuration](../03-optimal-setups/gateway-configuration-examples.md)
- Keep OpenClaw up to date: `openclaw update`

---

## Related Documents

- [Linux Setup](linux-setup.md)
- [Install Railway](install-railway.md)
- [Install Render](install-render.md)
- [Remote Access](../03-optimal-setups/remote-access.md)
- [Tailscale Integration](../03-optimal-setups/tailscale-integration.md)
