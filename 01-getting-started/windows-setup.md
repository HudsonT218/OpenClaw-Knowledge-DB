# Windows Setup Guide

**Last Updated**: 2026-04-08
**Confidence**: Verified (WSL2 path) + Community-reported (native Windows)
**Sources**:
- https://docs.openclaw.ai/platforms/windows (live scrape 2026-04-08)
- https://docs.openclaw.ai/install
- https://github.com/openclaw/openclaw (README)
- https://aicybr.com/blog/openclaw-guide

## Overview

OpenClaw on Windows supports two installation paths:

| Path | Stability | Experience |
|------|-----------|------------|
| **WSL2** (Recommended) | Stable | Full feature parity with Linux/macOS |
| **Native Windows** | Limited | Basic CLI works; companion app not yet available |

**Official recommendation**: "WSL2 is the more stable path and recommended for the full experience — the CLI, Gateway, and tooling run inside Linux with full compatibility."

**Native Windows limitation**: Native companion apps are planned but do not yet exist.

---

## Prerequisites

- **Windows 10 or Windows 11** (64-bit)
- **Node.js 22.14+** (Node 24 recommended)
  - Download from: https://nodejs.org
  - Or via `winget`: `winget install OpenJS.NodeJS`
  - Or via `nvm-windows`: https://github.com/coreybutler/nvm-windows
- **Git** (optional, for git-related skills)

### Verify Prerequisites

```powershell
node --version     # should be 22.14+
npm --version
```

---

## Installation

### Option 1: Install Script (PowerShell)

```powershell
# Run in PowerShell (Administrator recommended)
iwr -useb https://openclaw.ai/install.ps1 | iex
```

### Option 2: npm/pnpm/bun

```powershell
# npm (global install)
npm install -g openclaw

# pnpm
pnpm add -g openclaw

# bun
bun add -g openclaw
```

### Option 3: Scoop [Unconfirmed]

```powershell
scoop install openclaw
```

### Option 4: winget [Unconfirmed]

```powershell
winget install openclaw.openclaw
```

---

## Initial Setup

```powershell
# Run the onboarding wizard
openclaw onboard

# Verify installation
openclaw --version
openclaw doctor
```

The onboarding wizard guides you through:
1. Choosing a channel (Telegram recommended for Windows users)
2. Setting up a model provider
3. Testing the connection

---

## Windows-Specific Paths

On Windows, OpenClaw uses standard user profile paths:

| Path | Windows Location |
|------|-----------------|
| Config file | `%USERPROFILE%\.openclaw\openclaw.json` |
| Workspace | `%USERPROFILE%\.openclaw\workspace\` |
| Credentials | `%USERPROFILE%\.openclaw\credentials\` |
| Logs | `%TEMP%\openclaw\` |

In the config, Windows paths can use either forward slashes or double backslashes:

```json5
{
  agents: {
    defaults: {
      workspace: "C:/Users/YourName/.openclaw/workspace",  // forward slashes work
    },
  },
}
```

---

## Running as a Windows Service [Unconfirmed]

To have OpenClaw start automatically with Windows:

### Option A: Task Scheduler

1. Open Task Scheduler
2. Create Basic Task: "OpenClaw Gateway"
3. Trigger: "When I log on"
4. Action: Start a program
   - Program: `openclaw`
   - Arguments: `gateway start`
5. Configure for highest privileges if needed

### Option B: NSSM (Non-Sucking Service Manager)

```powershell
# Install nssm
winget install NSSM

# Create service
nssm install OpenClaw "C:\Users\YourName\AppData\Roaming\npm\openclaw.cmd" "gateway start"
nssm set OpenClaw AppDirectory "C:\Users\YourName"
nssm start OpenClaw
```

### Option C: Via OpenClaw CLI

The official daemon install command works on Windows (uses Scheduled Tasks):

```powershell
openclaw onboard --install-daemon

# Or manually:
openclaw gateway install
openclaw configure   # select Gateway service option
```

**Known issue**: The `schtasks` command can cause hangs in older versions. OpenClaw now "aborts that path quickly" rather than waiting indefinitely if schtasks is blocked. If blocked, it falls back to Startup folder items.

**Non-interactive install** (scripted deployments):
```powershell
# Requires either a reachable local gateway or --skip-health flag
openclaw onboard --non-interactive --skip-health
```

---

## iMessage / BlueBubbles on Windows

iMessage requires Apple hardware (Mac or iPhone). Windows users who want iMessage integration can:

1. Run OpenClaw on a Mac mini/Mac server in addition to Windows
2. Use **BlueBubbles** (an open-source iMessage proxy) which runs on Mac and exposes iMessage to other devices
3. Connect OpenClaw on Windows to the BlueBubbles server

For most Windows users, **Telegram** is the recommended channel — it has the simplest setup and works identically on all platforms.

---

## Windows Defender / Antivirus

Windows Defender may flag OpenClaw's `exec` tool or Node.js scripts. If you see security warnings:

1. Add an exclusion for `%USERPROFILE%\.openclaw\` in Windows Security
2. Add an exclusion for the openclaw executable location:
   ```powershell
   where openclaw
   ```

**Do not blanket-allow all Node.js processes** — only exclude the specific openclaw paths.

---

## WSL2 Setup (Recommended Path)

WSL2 is the official recommended approach for the full OpenClaw experience.

### Prerequisites for WSL2

```powershell
# Install WSL2
wsl --install

# Verify WSL2 is default (not WSL1)
wsl --status
```

Inside WSL2, install Ubuntu and then run the standard Linux install:

```bash
# Inside WSL2 Ubuntu terminal
curl -fsSL https://openclaw.ai/install.sh | bash
```

### Required WSL2 Configuration

**1. Enable systemd** (mandatory for gateway daemon install):
```bash
# In /etc/wsl.conf
[boot]
systemd=true
```
Restart WSL: `wsl --shutdown` then reopen terminal.

**2. Enable user lingering** (keeps services running without login):
```bash
sudo loginctl enable-linger $USER
```

**3. Windows boot integration** (optional — launch WSL at Windows startup):
Create a Windows Scheduled Task to run `wsl` at startup. This keeps OpenClaw running even after logging out of WSL.

### WSL2 Networking (LAN Exposure)

WSL2 uses isolated networking. To expose the gateway from the Windows host to your LAN, use PowerShell portproxy:

```powershell
# Forward Windows port 18789 → WSL2 port 18789
$wslIp = (wsl hostname -I).Trim()
netsh interface portproxy add v4tov4 `
  listenaddress=0.0.0.0 `
  listenport=18789 `
  connectaddress=$wslIp `
  connectport=18789

# Add firewall rule
New-NetFirewallRule -DisplayName "OpenClaw WSL2" `
  -Direction Inbound `
  -LocalPort 18789 `
  -Protocol TCP `
  -Action Allow
```

**Security note**: Only do this if you intend LAN access. Keep gateway on loopback if running locally only.

### WSL2 Benefits

- Full Linux path/permission semantics
- Better compatibility with Linux-based skills/scripts
- iMessage access if macOS host is available on same network
- Access Control UI from Windows browser at http://localhost:18789

---

## Common Windows-Specific Issues

| Problem | Fix |
|---------|-----|
| `openclaw` not found after install | Add npm global bin to PATH; restart terminal |
| Gateway won't start — port 18789 in use | Check Windows services, run `netstat -ano \| findstr 18789` |
| Permissions error on `~/.openclaw` | Run once as Administrator, then revert |
| Antivirus blocking execution | Add exclusion for `%USERPROFILE%\.openclaw\` |
| Log files not created | Check write permissions on `%TEMP%` |
| Channel WebSocket connection fails | Check Windows Firewall — allow Node.js through |

---

## Related Topics
- [installation.md](installation.md) — Full install guide (all platforms)
- [initial-setup.md](initial-setup.md) — Setup after install
- [docker-deployment.md](docker-deployment.md) — Container alternative
- [../02-error-fixes/installation-errors.md](../02-error-fixes/installation-errors.md) — Install troubleshooting
