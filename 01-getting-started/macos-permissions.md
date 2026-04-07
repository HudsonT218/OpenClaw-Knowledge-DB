# macOS Permissions

**Last Updated**: 2026-04-07 (Session 30)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/permissions.md

## Overview

macOS permission grants for OpenClaw require a **stable app identity** — the same application path, consistent bundle identifier, and proper code signing. Without these, macOS will not retain permission authorizations across launches.

---

## Requirements for Stable Permission Grants

| Requirement | Detail |
|-------------|--------|
| **Fixed path** | Run the app from a fixed location — for development builds: `dist/OpenClaw.app` |
| **Bundle identifier** | Must match `ai.openclaw.mac` consistently |
| **Code signing** | Ad-hoc signatures create fresh identities on each build, causing macOS to forget permissions |

### The Ad-hoc Signing Problem

Ad-hoc signing (used in development builds) generates a new code identity with every build. macOS ties permission grants to the identity, so each rebuild effectively creates a "new" application and permission dialogs must be re-accepted.

**Solutions:**
- Use a persistent Developer ID certificate for production builds
- Run from the same pre-built binary without rebuilding between uses

---

## Common Permission Types

OpenClaw may request these macOS permissions depending on features used:

| Permission | Used For |
|------------|---------|
| **Accessibility** | Control UI, keyboard shortcuts, window management |
| **Screen Recording** | Canvas capture, screenshot tools |
| **Camera** | Nodes camera integration |
| **Microphone** | Voice/talk mode, audio nodes |
| **Full Disk Access** | Reading files in Desktop, Documents, Downloads |
| **Contacts** | iMessage contact resolution |
| **Calendar** | Heartbeat calendar checks |
| **Automation** | AppleScript/system automation |
| **Notifications** | Delivery of agent responses |

---

## Troubleshooting Missing Permission Dialogs

If the permission dialog for a needed permission doesn't appear:

1. Open **System Settings → Privacy & Security → [Permission Type]**
2. Find `OpenClaw` in the list and **remove it** (click the `−` button)
3. Quit OpenClaw completely
4. Relaunch from the fixed app path (`dist/OpenClaw.app` for dev)
5. The permission dialog should reappear on next use

> **Note**: Some permissions only reappear after a full macOS restart.

### TCC Database Reset (Advanced)

For stubborn permission issues during development:

```bash
# Reset a specific TCC permission category
tccutil reset Camera ai.openclaw.mac
tccutil reset Microphone ai.openclaw.mac
tccutil reset ScreenCapture ai.openclaw.mac
```

This forces macOS to re-prompt for the permission on next use.

---

## File Access Restrictions

macOS applies **Transparency, Consent, and Control (TCC)** restrictions to Desktop, Documents, and Downloads folders. The OpenClaw gateway process may need explicit permission to read files in these locations.

**Easiest workaround**: Store files you want the agent to access in `~/.openclaw/workspace/` instead of system-protected folders. This directory is always accessible.

**To grant Desktop/Documents/Downloads access:**
1. System Settings → Privacy & Security → Files and Folders
2. Enable access for OpenClaw and the terminal app you use

---

## Permission After App Updates

Code-signed releases maintain their identity across updates (same certificate). Ad-hoc development builds lose identity on every rebuild. For teams running development builds:
- Keep a stable pre-built binary for day-to-day use
- Accept that permission prompts recur after each `npm run build`

---

## Related

- [macos-companion.md](macos-companion.md) — macOS app features and configuration
- [peekaboo-bridge.md](peekaboo-bridge.md) — Screen/window capture via Peekaboo
- [nodes-camera.md](nodes-camera.md) — Camera node setup
- [talk-mode.md](talk-mode.md) — Voice mode requiring microphone permission
