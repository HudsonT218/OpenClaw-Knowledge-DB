# macOS App Signing

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/signing.md

## Overview

The OpenClaw project uses `scripts/package-mac-app.sh` to build and sign macOS debug builds. Consistent code signatures preserve TCC permissions (notifications, accessibility, camera, etc.) across rebuilds by ensuring macOS recognizes each build as the same application.

---

## Packaging Script

```bash
# Build and sign a debug build
scripts/package-mac-app.sh
```

The script:
1. Sets a **stable debug bundle identifier**: `ai.openclaw.mac.debug`
2. Applies code signatures
3. Injects build metadata into the app bundle

---

## Build Metadata

Two values are injected into the app bundle and appear in the **About pane**:

| Key | Value |
|-----|-------|
| `OpenClawBuildTimestamp` | UTC build timestamp |
| `OpenClawGitCommit` | Short git hash |

---

## Configuration Options

Customize signing via environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `SIGN_IDENTITY` | auto-detect | Certificate identity to sign with |
| `ALLOW_ADHOC_SIGNING=1` | — | Enable ad-hoc signing |
| `CODESIGN_TIMESTAMP` | `auto` | Controls timestamp generation |
| `SKIP_TEAM_ID_CHECK=1` | — | Bypass Team ID validation |
| Node version | Node 24 | Node 22 LTS (22.14+) is also supported |

---

## Ad-hoc Signing Caveat

When `ALLOW_ADHOC_SIGNING=1` is set:
- The script **automatically disables the Hardened Runtime** to prevent crashes from embedded frameworks lacking matching Team IDs
- Ad-hoc signatures generate a **fresh code identity on each build** — macOS sees each build as a different app
- **TCC permissions are NOT preserved** between ad-hoc builds

**Implication**: After each rebuild with ad-hoc signing, macOS will re-prompt for permissions like Notifications, Accessibility, Camera, etc.

**Solutions:**
- Use a persistent Developer ID certificate for day-to-day development
- Keep a stable pre-built binary and avoid rebuilding between sessions

---

## TCC Permission Stability

For permissions to persist across builds:
1. Use a **consistent bundle identifier** (`ai.openclaw.mac.debug` for dev, `ai.openclaw.mac` for production)
2. Sign with the **same certificate** (not ad-hoc)
3. Launch from the **same fixed path** (e.g., `dist/OpenClaw.app`)

---

## Related

- [macos-permissions.md](macos-permissions.md) — Managing TCC permissions
- [macos-bundled-gateway.md](macos-bundled-gateway.md) — Gateway and launchd setup
- [macos-overview.md](macos-overview.md) — macOS platform overview
