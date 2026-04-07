# macOS Platform Overview

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/macos.md
- https://docs.openclaw.ai/platforms/mac/menu-bar.md

## Overview

The OpenClaw macOS companion app is a menu-bar application that manages permissions, connects to the Gateway, and exposes macOS-native capabilities (camera, canvas, screen recording, system execution) to agents.

---

## Operating Modes

| Mode | Description |
|------|-------------|
| **Local mode** (default) | App attaches to a running local Gateway, or enables the launchd service automatically |
| **Remote mode** | App connects to a Gateway on another host via SSH/Tailscale, starting the local node host service for remote access |

---

## Core Capabilities

The macOS node exposes these command families to agents:

- **Canvas**: A WKWebView workspace for HTML/CSS/JS agent UIs
- **Camera**: Snap, record clips, list camera devices
- **Screen Recording**: Screenshot tools and screen-share
- **System Execution**: Shell commands governed by exec approvals

---

## Key Features

| Feature | Details |
|---------|---------|
| **Deep links** | `openclaw://` URL scheme supports unattended agent requests with optional confirmation dialogs |
| **Launchd management** | Per-user LaunchAgent labeled `ai.openclaw.gateway`, controlled via standard `launchctl` commands |
| **Exec approvals** | Local store at `~/.openclaw/exec-approvals.json`; can deny, allowlist, or prompt per command |
| **Remote access** | SSH tunnel or direct WS to a remote Gateway; node capabilities work from remote sessions |

---

## State Directory

The state directory for the macOS app is `~/.openclaw/`. Avoid placing it in cloud-synced paths like iCloud Drive — sync conflicts can corrupt session state and credentials.

---

## Launchd Gateway Control

```bash
# Install the per-user LaunchAgent
openclaw gateway install

# Toggle gateway on/off (also via "OpenClaw Active" menu item)
launchctl load ~/Library/LaunchAgents/ai.openclaw.gateway.plist
launchctl unload ~/Library/LaunchAgents/ai.openclaw.gateway.plist

# Check gateway logs
tail -f /tmp/openclaw/openclaw-gateway.log
```

Closing the macOS app does **not** stop the Gateway — launchd maintains it independently.

---

## Version Compatibility

The macOS app validates that the installed CLI version matches the app version. If versions diverge, the app warns on startup. Update both together with `openclaw update`.

---

## Related

- [macos-companion.md](macos-companion.md) — Full feature reference for the menu bar app
- [macos-permissions.md](macos-permissions.md) — TCC permissions and signing requirements
- [macos-bundled-gateway.md](macos-bundled-gateway.md) — Gateway bundling and launchd setup
- [macos-remote-control.md](macos-remote-control.md) — Remote SSH/WS control of a remote gateway
- [macos-health.md](macos-health.md) — Health checks and status indicators
- [macos-logging.md](macos-logging.md) — macOS diagnostics logging
- [nodes-guide.md](nodes-guide.md) — All node capabilities across platforms
