# Linux Platform Guide

**Last Updated**: 2026-04-07 (Session 29 — new doc from official platforms/linux reference)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/linux.md

## Overview

On Linux, OpenClaw runs as a CLI + Gateway service. There is no native Linux desktop companion app yet — all interaction is through the web Control UI, TUI, or messaging channels.

---

## Installation

```bash
# Recommended: npm global install
npm i -g openclaw@latest

# Run onboarding (installs systemd user service)
openclaw onboard --install-daemon
```

Alternative package managers:
```bash
pnpm add -g openclaw@latest
# bun is NOT recommended for the Gateway (WhatsApp/Telegram bugs)
```

For full install options, see [installation.md](installation.md).

---

## Runtime Requirements

| Requirement | Version |
|-------------|---------|
| Node.js | 24 (recommended) or 22.14+ LTS |
| RAM | 256 MB minimum (512 MB+ recommended for cloud models) |
| Disk | ~500 MB |

> **Note:** Bun is not recommended for the Gateway on Linux (known WhatsApp/Telegram bugs).

---

## Service Management

OpenClaw installs as a **systemd user-level service** by default.

```bash
# Status
systemctl --user status openclaw-gateway.service

# Start / Stop / Restart
systemctl --user start openclaw-gateway.service
systemctl --user stop openclaw-gateway.service
systemctl --user restart openclaw-gateway.service

# Enable on login
systemctl --user enable openclaw-gateway.service

# View logs
journalctl --user -u openclaw-gateway.service -f
```

### System-Level Service (Persistent Servers)

For headless servers where you want the gateway to run even without a user session, switch to a system-level service:

```ini
# /etc/systemd/system/openclaw-gateway.service
[Unit]
Description=OpenClaw Gateway
After=network.target

[Service]
Type=simple
User=openclaw
ExecStart=/usr/local/bin/openclaw gateway start
Restart=always
RestartSec=5
TimeoutStartSec=90

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now openclaw-gateway.service
```

---

## Accessing the Control UI

The Gateway UI runs on `http://127.0.0.1:18789` by default (loopback only).

**Option 1: SSH tunnel (recommended)**
```bash
ssh -N -L 18789:127.0.0.1:18789 user@your-linux-host
# Then open http://127.0.0.1:18789 in your browser
```

**Option 2: TUI (in-terminal)**
```bash
openclaw tui
```

**Option 3: Tailscale Serve**
See [tailscale-integration.md](../03-optimal-setups/tailscale-integration.md).

---

## Platform Differences vs. macOS

| Feature | Linux | macOS |
|---------|-------|-------|
| Native companion app | ❌ Not yet (contributions welcome) | ✅ macOS app |
| Menu bar / tray | ❌ | ✅ |
| Notification forwarding | ❌ (no native app) | ✅ (via macOS app) |
| Camera / screen capture | ❌ (no native app) | ✅ (via macOS app) |
| Voice wake word | ❌ (no native app) | ✅ |
| iMessage | ❌ (use BlueBubbles + macOS VM) | ✅ |
| Peekaboo UI automation | ❌ | ✅ |
| Gateway hosting | ✅ | ✅ |

---

## Maintenance

```bash
# Update OpenClaw
openclaw update

# Check for issues and repair
openclaw doctor

# View status
openclaw status
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Gateway won't start | Check `journalctl --user -u openclaw-gateway -n 50` |
| Port 18789 in use | `lsof -i :18789` to find conflicting process |
| WhatsApp/Telegram issues | Ensure using Node.js, not Bun |
| Slow startup | Set `NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache` |

---

## Related Topics
- [installation.md](installation.md) — Full install guide
- [install-vps.md](install-vps.md) — VPS deployment with systemd
- [docker-deployment.md](docker-deployment.md) — Docker/container deployment
- [../03-optimal-setups/tui-guide.md](../03-optimal-setups/tui-guide.md) — Terminal UI reference
