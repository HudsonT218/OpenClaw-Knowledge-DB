# Linux Setup

**Last Updated**: 2026-04-07 (Session 12)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/linux
- https://docs.openclaw.ai/install

## Overview

The Gateway runs fully on Linux. **Node.js is the recommended runtime** (Bun has known WhatsApp/Telegram bugs and is not recommended for the Gateway). Native Linux companion apps are planned.

---

## Beginner Quick Path (VPS)

```bash
# 1. Install Node 24 (recommended; Node 22 LTS 22.14+ still works)
# Use your distro's package manager or nvm:
nvm install 24

# 2. Install OpenClaw
npm i -g openclaw@latest

# 3. Install and start the gateway daemon
openclaw onboard --install-daemon

# 4. From your laptop — SSH tunnel for web access
ssh -N -L 18789:127.0.0.1:18789 <user>@<host>
```

Then open `http://127.0.0.1:18789/` and authenticate with the configured shared secret (`token` by default, or `password` if `gateway.auth.mode: "password"` is set).

---

## Service Install Options

Three equivalent ways to install the gateway as a service:

```bash
# Option 1 — Full onboarding wizard (recommended for first-time setup)
openclaw onboard --install-daemon

# Option 2 — Direct service install
openclaw gateway install

# Option 3 — Interactive configuration
openclaw configure
# Select "Gateway service" when prompted
```

Repair or migrate an existing installation:
```bash
openclaw doctor
```

---

## System Control (systemd User Unit)

OpenClaw installs a systemd **user** service by default. For shared or always-on servers, use a **system** service.

The `openclaw gateway install` and `openclaw onboard --install-daemon` commands automatically render the current canonical unit file. Write one by hand only when you need a custom system/service-manager setup.

### Minimal User Unit

Create `~/.config/systemd/user/openclaw-gateway.service` (or `openclaw-gateway-<profile>.service` for named profiles):

```ini
[Unit]
Description=OpenClaw Gateway (profile: <profile>, v<version>)
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/openclaw gateway --port 18789
Restart=always
RestartSec=5
TimeoutStopSec=30
TimeoutStartSec=30
SuccessExitStatus=0 143
KillMode=control-group

[Install]
WantedBy=default.target
```

Enable and start:
```bash
systemctl --user enable --now openclaw-gateway.service
```

### Useful systemd Commands

```bash
# View live gateway logs
journalctl --user -u openclaw-gateway -f

# Restart the gateway
systemctl --user restart openclaw-gateway

# Check service status
systemctl --user status openclaw-gateway

# Disable autostart
systemctl --user disable openclaw-gateway
```

---

## VPS Provider Options

From the official platforms overview, these VPS providers are documented for OpenClaw hosting:

| Provider | Notes |
|----------|-------|
| Fly.io | Containerized deploy, see install guide |
| Hetzner | Popular with the community; good price/performance |
| GCP | Google Cloud Platform |
| Azure | Microsoft Azure |
| exe.dev | OpenClaw step-by-step VPS example available in official docs |

---

## Install Methods (Linux)

All standard install paths work on Linux:

```bash
# Script install (recommended)
curl -fsSL https://openclaw.ai/install.sh | bash

# npm global install
npm i -g openclaw@latest

# pnpm
pnpm add -g openclaw

# Bun (experimental — NOT recommended for gateway)
bun add -g openclaw

# Nix
nix profile install nixpkgs#openclaw

# Docker / Podman
# See docker-deployment.md
```

---

## Updating

```bash
openclaw update               # Update to latest stable
openclaw update --channel beta
openclaw update --channel dev
```

---

## No Companion App (Gateway-Only)

Linux does not have a companion node app. The Linux runtime is **gateway-only**:
- No native menu bar app
- No voice wake
- No local canvas node

Use macOS, iOS, or Android companion apps paired to a Linux-hosted gateway for those capabilities.

---

## Related
- [installation.md](installation.md) — Full install reference (all methods, all platforms)
- [docker-deployment.md](docker-deployment.md) — Docker/Podman/NAS deployment
- [windows-setup.md](windows-setup.md) — Windows-specific setup (WSL2)
- [../03-optimal-setups/gateway-administration.md](../03-optimal-setups/gateway-administration.md) — Gateway lifecycle management
- [../03-optimal-setups/bonjour-discovery.md](../03-optimal-setups/bonjour-discovery.md) — Node discovery over LAN/Tailscale
