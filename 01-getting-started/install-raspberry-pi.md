# Raspberry Pi Deployment

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/raspberry-pi.md

---

## Overview

Run a persistent, always-on OpenClaw Gateway on a Raspberry Pi. Since the Pi is just the gateway (models run in the cloud via API), even a modest Pi handles the workload well.

---

## Prerequisites

- Raspberry Pi 4 or 5 with 2 GB+ RAM (4 GB recommended)
- MicroSD card (16 GB+) or USB SSD (better performance)
- Official Pi power supply
- Network connection (Ethernet or WiFi)
- 64-bit Raspberry Pi OS (required — do not use 32-bit)
- About 30 minutes

---

## Setup Steps

### 1. Flash the OS

Use **Raspberry Pi OS Lite (64-bit)** — no desktop needed for a headless server.

1. Download [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. Choose OS: **Raspberry Pi OS Lite (64-bit)**.
3. In the settings dialog, pre-configure:
   - Hostname: `gateway-host`
   - Enable SSH
   - Set username and password
   - Configure WiFi (if not using Ethernet)
4. Flash to your SD card or USB drive, insert it, and boot the Pi.

### 2. Connect via SSH

```bash
ssh user@gateway-host
```

### 3. Update the system

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y git curl build-essential

# Set timezone (important for cron and reminders)
sudo timedatectl set-timezone America/Chicago
```

### 4. Install Node.js 24

```bash
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
node --version
```

### 5. Add swap (important for 2 GB or less)

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Reduce swappiness for low-RAM devices
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

### 6. Install OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### 7. Run onboarding

```bash
openclaw onboard --install-daemon
```

Follow the wizard. API keys are recommended over OAuth for headless devices. Telegram is the easiest channel to start with.

### 8. Verify

```bash
openclaw status
systemctl --user status openclaw-gateway.service
journalctl --user -u openclaw-gateway.service -f
```

### 9. Access the Control UI

On your computer, get a dashboard URL from the Pi:

```bash
ssh user@gateway-host 'openclaw dashboard --no-open'
```

Then create an SSH tunnel in another terminal:

```bash
ssh -N -L 18789:127.0.0.1:18789 user@gateway-host
```

Open the printed URL in your local browser. For always-on remote access, see [Tailscale integration](../03-optimal-setups/tailscale-integration.md).

---

## Performance Tips

**Use a USB SSD** — SD cards are slow and wear out. A USB SSD dramatically improves performance.

**Enable module compile cache** — Speeds up repeated CLI invocations on lower-power Pi hosts:

```bash
grep -q 'NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache' ~/.bashrc || cat >> ~/.bashrc <<'EOF'
export NODE_COMPILE_CACHE=/var/tmp/openclaw-compile-cache
mkdir -p /var/tmp/openclaw-compile-cache
export OPENCLAW_NO_RESPAWN=1
EOF
source ~/.bashrc
```

**Reduce memory usage** — For headless setups, free GPU memory and disable unused services:

```bash
echo 'gpu_mem=16' | sudo tee -a /boot/config.txt
sudo systemctl disable bluetooth
```

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| Out of memory | Verify swap is active with `free -h`. Disable unused services (`sudo systemctl disable cups bluetooth avahi-daemon`). |
| Slow performance | Use a USB SSD instead of SD card. Check CPU throttling: `vcgencmd get_throttled` (should return `0x0`). |
| Service won't start | Check logs: `journalctl --user -u openclaw-gateway.service --no-pager -n 100`. Run `openclaw doctor --non-interactive`. Verify lingering: `sudo loginctl enable-linger "$(whoami)"`. |
| ARM binary issues | If a skill fails with "exec format error", check for ARM64 binary. Verify: `uname -m` (should show `aarch64`). |
| WiFi drops | Disable WiFi power management: `sudo iwconfig wlan0 power off`. |
