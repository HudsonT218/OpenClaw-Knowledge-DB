# Windows Setup Guide

**Last Updated**: 2026-04-06
**Confidence**: Community-reported + Unconfirmed (Windows-specific docs not yet scraped)
**Sources**:
- https://docs.openclaw.ai/platforms/windows (pending scrape)
- https://docs.openclaw.ai/install (install overview — multi-platform)
- https://github.com/openclaw/openclaw (README)

## Overview

OpenClaw runs on Windows via Node.js. The install experience is similar to macOS/Linux but has some Windows-specific considerations around path handling, service registration, and channel setup.

**Note**: Portions marked `[Unconfirmed]` need verification against the live Windows-specific docs at `docs.openclaw.ai/platforms/windows`.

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

### Option C: Via OpenClaw CLI [Unconfirmed]

OpenClaw may handle service registration automatically on Windows:

```powershell
openclaw service install    # might work on Windows
openclaw service start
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

## WSL (Windows Subsystem for Linux)

Many Windows power users prefer running OpenClaw inside WSL2:

```bash
# Inside WSL2 Ubuntu
curl -fsSL https://openclaw.ai/install.sh | bash

# Use WSL port forwarding for dashboard access from Windows browser
# Dashboard will be at http://localhost:18789 from Windows
```

Benefits of WSL2:
- Full Linux path/permission semantics
- Better compatibility with Linux-based skills/scripts
- Access from Windows browser still works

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
