# Uninstalling OpenClaw

**Last Updated**: 2026-04-07 (Session 29 — new doc from official uninstall guide)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/uninstall.md

## Overview

OpenClaw can be fully removed using the built-in `openclaw uninstall` command, or manually if the CLI is no longer available.

---

## Recommended: CLI Uninstall

```bash
openclaw uninstall
```

This command:
1. Stops the Gateway service
2. Uninstalls the OS service (launchd/systemd/Task Scheduler)
3. Removes the CLI binary

For fully non-interactive removal:
```bash
openclaw uninstall --all --yes --non-interactive
```

---

## Manual Uninstall Steps

Use these if the CLI is missing or broken.

### 1. Stop and Remove the Service

```bash
openclaw gateway stop
openclaw gateway uninstall
```

### 2. Remove Configuration and State

```bash
rm -rf "${OPENCLAW_STATE_DIR:-$HOME/.openclaw}"
```

Optionally also remove the workspace if you want a clean slate:
```bash
rm -rf ~/.openclaw/workspace
```

### 3. Remove the CLI Binary

Depends on your package manager:
```bash
# npm
npm rm -g openclaw

# pnpm
pnpm remove -g openclaw

# bun
bun remove -g openclaw
```

### 4. macOS App (if installed)
```bash
rm -rf /Applications/OpenClaw.app
```

---

## Platform-Specific Service Removal (When CLI Is Gone)

### macOS (launchd)
```bash
# Unload the service
launchctl bootout gui/$UID/ai.openclaw.gateway

# Remove the plist
rm ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

### Linux (systemd)
```bash
# Disable and stop the service
systemctl --user disable --now openclaw-gateway.service

# Remove the unit file
rm ~/.config/systemd/user/openclaw-gateway.service

# Reload the daemon
systemctl --user daemon-reload
```

### Windows (Task Scheduler)
```powershell
# Delete the scheduled task
schtasks /Delete /F /TN "OpenClaw Gateway"

# Remove the startup script
Remove-Item "$env:USERPROFILE\.openclaw\gateway.cmd"
```

---

## Notes

- **Multiple profiles**: If you use profile variants, repeat the state directory cleanup for each profile
- **Remote deployments**: Run removal steps on the gateway host, not your local machine
- **Source checkouts**: Uninstall the OS service before deleting the repository directory

---

## Related Topics
- [installation.md](installation.md) — Install guide
- [migration-and-backup.md](migration-and-backup.md) — Backup before uninstalling
- [version-history.md](version-history.md) — Update instructions
