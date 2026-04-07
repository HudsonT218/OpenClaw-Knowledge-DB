# Browser Tool: Linux Troubleshooting

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/browser-linux-troubleshooting.md

## Overview

This guide addresses issues with OpenClaw's browser control on Linux, specifically when Chrome/Brave/Edge/Chromium fails to launch. The most common cause is Ubuntu's default Chromium snap packaging conflicting with OpenClaw's browser spawning mechanism.

**Error symptom**: `Failed to start Chrome CDP on port 18800 for profile 'openclaw'`

---

## Solution 1: Install Google Chrome .deb (Recommended)

Ubuntu's snap-packaged Chromium conflicts with CDP spawning. Install Google Chrome's official `.deb` instead:

```bash
# Add Google's apt repository
wget -q -O - https://dl-ssl.google.com/linux/linux_signing_key.pub | sudo apt-key add -
sudo sh -c 'echo "deb [arch=amd64] http://dl.google.com/linux/chrome/deb/ stable main" >> /etc/apt/sources.list.d/google-chrome.list'
sudo apt-get update
sudo apt-get install google-chrome-stable
```

Then update OpenClaw configuration:

```json
{
  "browser": {
    "executablePath": "/usr/bin/google-chrome-stable",
    "headless": true,
    "noSandbox": true
  }
}
```

---

## Solution 2: Attach to Manually Launched Browser

For users requiring snap Chromium, configure OpenClaw to attach to a manually-launched browser on port 18800:

```bash
# Launch Chromium manually with remote debugging
chromium-browser --remote-debugging-port=18800 --no-sandbox
```

OpenClaw config:
```json
{
  "browser": {
    "attachOnly": true,
    "cdpPort": 18800
  }
}
```

### Auto-start with systemd user service

```ini
# ~/.config/systemd/user/chromium-debug.service
[Unit]
Description=Chromium CDP debug server

[Service]
ExecStart=/usr/bin/chromium-browser --remote-debugging-port=18800 --no-sandbox
Restart=on-failure

[Install]
WantedBy=default.target
```

```bash
systemctl --user enable chromium-debug
systemctl --user start chromium-debug
```

---

## Browser Configuration Reference

| Option | Default | Description |
|--------|---------|-------------|
| `enabled` | `true` | Enable browser tool |
| `executablePath` | auto-detect | Path to Chrome/Chromium binary |
| `headless` | `false` | Run in headless mode |
| `noSandbox` | `false` | Disable Chrome sandbox (needed in some Linux environments) |
| `attachOnly` | `false` | Only attach to existing browser, don't spawn new |
| `cdpPort` | `18800` | Chrome DevTools Protocol port |

---

## Secondary Issue: "No Chrome tabs found for profile='user'"

If you see this error with an existing-session profile:

**Cause**: The `user` profile type (Chrome MCP mode) requires at least one open tab.

**Fixes**:
- Switch to a managed CDP profile (recommended for full feature support)
- Ensure Chrome is running with at least one tab open
- Note: `user` profiles have limitations vs CDP profiles — no `responsebody`, PDF export, or network idle waiting

---

## Feature Comparison: CDP vs User Profile

| Feature | CDP Profile | User Profile |
|---------|------------|-------------|
| Full browser actions | ✅ | Limited |
| Response body capture | ✅ | ❌ |
| PDF export | ✅ | ❌ |
| Network idle waiting | ✅ | ❌ |
| Works with snap Chromium | With `attachOnly` | ✅ |

---

## Related

- [browser-tool.md](browser-tool.md) — Full browser tool reference
- [browser-wsl2-troubleshooting.md](browser-wsl2-troubleshooting.md) — WSL2/Windows CDP troubleshooting
- [sandboxing.md](../04-security/sandboxing.md) — Sandbox security for exec/browser
