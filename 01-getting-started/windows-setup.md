# Windows Setup Guide

**Last Updated**: 2026-04-06 (Session 4 — rewritten from official docs)
**Confidence**: Verified (official docs scraped 2026-04-06)
**Sources**:
- https://docs.openclaw.ai/platforms/windows (primary — scraped directly)
- https://docs.openclaw.ai/install (install overview)

## Overview

OpenClaw supports both **native Windows** and **WSL2**. WSL2 is the more stable path and recommended for the full experience — the CLI, Gateway, and tooling run inside Linux with full compatibility. Native Windows works for core CLI and Gateway use, with some caveats.

Windows companion apps are planned but not yet available.

---

## WSL2 (Recommended)

WSL2 gives you the full Linux install experience inside Windows. This is the recommended path.

Reference:
- Official WSL2 guide (Microsoft): https://learn.microsoft.com/windows/wsl/install
- [Getting Started](first-run-guide.md) — run the Linux setup inside WSL2

### Step-by-Step WSL2 Install

#### 1) Install WSL2 + Ubuntu

Open PowerShell (as Administrator):

```powershell
wsl --install
# Or pick a distro explicitly:
wsl --list --online
wsl --install -d Ubuntu-24.04
```

Reboot if Windows asks.

#### 2) Enable systemd (Required for Gateway Install)

In your WSL terminal:

```bash
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[boot]
systemd=true
EOF
```

Then from PowerShell:

```powershell
wsl --shutdown
```

Re-open Ubuntu, then verify:

```bash
systemctl --user status
```

#### 3) Install OpenClaw (Inside WSL)

Follow the Linux Getting Started flow inside WSL:

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
pnpm install
pnpm ui:build   # auto-installs UI deps on first run
pnpm build
openclaw onboard
```

Or use the installer script (faster):

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

---

## Native Windows

### What Works Well on Native Windows

- Website installer via `install.ps1`
- Local CLI: `openclaw --version`, `openclaw doctor`, `openclaw plugins list --json`
- Local agent/provider smoke tests:

```powershell
openclaw agent --local --agent main --thinking low -m "Reply with exactly WINDOWS-HATCH-OK."
```

### Current Caveats

- `openclaw onboard --non-interactive` still expects a reachable local gateway unless you pass `--skip-health`
- `openclaw onboard --non-interactive --install-daemon` and `openclaw gateway install` try Windows Scheduled Tasks first
- If Scheduled Task creation is denied, OpenClaw falls back to a per-user Startup-folder login item and starts the gateway immediately
- If `schtasks` itself hangs, OpenClaw aborts and falls back instead of hanging forever
- Scheduled Tasks are still preferred when available because they provide better supervisor status

### Installation

```powershell
# PowerShell — recommended
iwr -useb https://openclaw.ai/install.ps1 | iex

# Without running onboarding:
& ([scriptblock]::Create((iwr -useb https://openclaw.ai/install.ps1))) -NoOnboard

# npm global install
npm install -g openclaw@latest
openclaw onboard --install-daemon

# Without gateway service install
openclaw onboard --non-interactive --skip-health
openclaw gateway run
```

### Managing the Gateway Service

```powershell
# Install the gateway as a managed service
openclaw gateway install

# Check status
openclaw gateway status --json

# If Scheduled Task creation is blocked, the fallback service auto-starts
# after login through the current user's Startup folder
```

---

## Gateway Service Install (Inside WSL2)

```bash
# Guided install with service
openclaw onboard --install-daemon

# Or separately
openclaw gateway install

# Or via configure
openclaw configure
# Select "Gateway service" when prompted

# Repair/migrate
openclaw doctor
```

---

## Gateway Auto-Start Before Windows Login

For headless setups, ensure the full boot chain runs even when no one logs into Windows. This is a 3-step process.

### 1) Keep User Services Running Without Login

Inside WSL:

```bash
sudo loginctl enable-linger "$(whoami)"
```

### 2) Install the OpenClaw Gateway User Service

Inside WSL:

```bash
openclaw gateway install
```

### 3) Start WSL Automatically at Windows Boot

In PowerShell as Administrator:

```powershell
schtasks /create /tn "WSL Boot" /tr "wsl.exe -d Ubuntu --exec /bin/true" /sc onstart /ru SYSTEM
```

Replace `Ubuntu` with your distro name from:

```powershell
wsl --list --verbose
```

### Verify Startup Chain

After a reboot (before Windows sign-in), check from WSL:

```bash
systemctl --user is-enabled openclaw-gateway.service
systemctl --user status openclaw-gateway.service --no-pager
```

---

## Advanced: Expose WSL Services Over LAN (portproxy)

WSL has its own virtual network. If another machine needs to reach a service running **inside WSL** (SSH, a local TTS server, or the Gateway), you must forward a Windows port to the current WSL IP.

> **Note**: The WSL IP changes after restarts, so you may need to refresh the forwarding rule.

```powershell
# Run in PowerShell as Administrator
$Distro = "Ubuntu-24.04"
$ListenPort = 18789
$TargetPort = 18789

$WslIp = (wsl -d $Distro -- hostname -I).Trim().Split(" ")[0]
if (-not $WslIp) { throw "WSL IP not found." }

netsh interface portproxy add v4tov4 listenaddress=0.0.0.0 listenport=$ListenPort `
  connectaddress=$WslIp connectport=$TargetPort
```

Allow through Windows Firewall (one-time):

```powershell
New-NetFirewallRule -DisplayName "OpenClaw Gateway LAN" -Direction Inbound `
  -Protocol TCP -LocalPort $ListenPort -Action Allow
```

Refresh the portproxy after WSL restarts (the WSL IP changes):

```powershell
netsh interface portproxy delete v4tov4 listenport=$ListenPort listenaddress=0.0.0.0 | Out-Null
netsh interface portproxy add v4tov4 listenport=$ListenPort listenaddress=0.0.0.0 `
  connectaddress=$WslIp connectport=$TargetPort | Out-Null
```

**Notes**:
- Other machines target the **Windows host IP**, not the WSL IP
- Remote nodes must point at a reachable Gateway URL (not `127.0.0.1`); use `openclaw status --all` to confirm
- Use `listenaddress=0.0.0.0` for LAN access; `127.0.0.1` keeps it local only
- To automate this, register a Scheduled Task to run the refresh at login

---

## Windows Paths

On Windows, OpenClaw uses standard user profile paths:

| Resource | Windows Path |
|----------|-------------|
| Config file | `%USERPROFILE%\.openclaw\openclaw.json` |
| Workspace | `%USERPROFILE%\.openclaw\workspace\` |
| Credentials | `%USERPROFILE%\.openclaw\credentials\` |

In the config, Windows paths work with forward slashes:

```json5
{
  agents: {
    defaults: {
      workspace: "C:/Users/YourName/.openclaw/workspace",
    },
  },
}
```

---

## Windows Companion App

No Windows companion app is available yet. Contributions are welcome. See the [platforms/linux](https://docs.openclaw.ai/platforms/linux) and [platforms/android](https://docs.openclaw.ai/platforms/android) pages for other mobile/companion options.

---

## iMessage / BlueBubbles on Windows

iMessage requires Apple hardware. Windows users who want iMessage integration can use **BlueBubbles** (an open-source iMessage proxy that runs on Mac) and connect OpenClaw to the BlueBubbles server. For most Windows users, **Telegram** is the recommended channel — it has the simplest setup and works identically on all platforms.

---

## Windows Defender / Antivirus

If Windows Defender flags OpenClaw's scripts or the `exec` tool:

1. Add an exclusion for `%USERPROFILE%\.openclaw\` in Windows Security
2. Add an exclusion for the openclaw executable:
   ```powershell
   where openclaw
   ```

Do not blanket-allow all Node.js processes — only exclude the specific OpenClaw paths.

---

## Common Windows Issues

| Problem | Fix |
|---------|-----|
| `openclaw` not found after install | Add npm global bin to PATH; restart terminal |
| Gateway won't start — port 18789 in use | `netstat -ano \| findstr 18789` to find conflicting process |
| Scheduled Task creation denied | Use fallback: `openclaw gateway run` or Startup folder mode |
| `--install-daemon` hangs on `schtasks` | Update to latest — abort + fallback fix is in recent releases |
| Channel WebSocket fails | Allow Node.js through Windows Firewall |
| Remote machine can't reach WSL gateway | Set up portproxy — see LAN section above |
| `openclaw onboard` needs gateway | Use `--skip-health` for CLI-only native Windows setup |

---

## Related Topics
- [installation.md](installation.md) — Full install guide (all platforms)
- [initial-setup.md](initial-setup.md) — Setup after install
- [docker-deployment.md](docker-deployment.md) — Container alternative for Windows
- [../02-error-fixes/installation-errors.md](../02-error-fixes/installation-errors.md) — Install troubleshooting
