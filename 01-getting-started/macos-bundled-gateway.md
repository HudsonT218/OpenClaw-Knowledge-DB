# macOS Bundled Gateway

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/bundled-gateway.md

## Overview

The OpenClaw macOS app requires an external `openclaw` CLI installation — it does **not** bundle Node.js/Bun/the CLI directly. The macOS app manages the Gateway lifecycle via macOS launchd, but the CLI must be installed separately.

---

## Installation Requirements

1. Install **Node 24** (or Node 22 LTS ≥ 22.14+):
   ```bash
   # Via nvm
   nvm install 24
   nvm use 24
   ```

2. Install the OpenClaw CLI globally:
   ```bash
   npm install -g openclaw      # or
   pnpm install -g openclaw     # or
   bun install -g openclaw
   ```

---

## LaunchAgent Management

The Gateway runs as a per-user macOS LaunchAgent:

| Item | Value |
|------|-------|
| **Label** | `ai.openclaw.gateway` |
| **Plist path** | `~/Library/LaunchAgents/ai.openclaw.gateway.plist` |
| **CLI install** | `openclaw gateway install` |
| **App control** | "OpenClaw Active" toggle in the menu bar |

```bash
# Install LaunchAgent via CLI
openclaw gateway install

# Manual launchctl control
launchctl load ~/Library/LaunchAgents/ai.openclaw.gateway.plist
launchctl unload ~/Library/LaunchAgents/ai.openclaw.gateway.plist
```

---

## Operational Behavior

| Behavior | Detail |
|---------|--------|
| **Closing the app** | Does **not** stop the Gateway — launchd maintains it |
| **Already-running gateway** | App attaches to the existing instance rather than launching a new one |
| **Port conflict** | If a Gateway is already running on the configured port, the app attaches to it |

---

## Logging and Verification

Gateway logs are written to `/tmp/openclaw/openclaw-gateway.log`.

```bash
# Smoke check — test version and health
openclaw version
openclaw health

# Tail logs
tail -f /tmp/openclaw/openclaw-gateway.log
```

---

## Version Compatibility

The macOS app validates that the local CLI version matches the app version on each startup. If they diverge, a warning appears. Always update both together:

```bash
openclaw update
```

---

## Related

- [macos-overview.md](macos-overview.md) — macOS platform overview
- [macos-permissions.md](macos-permissions.md) — TCC permissions for stable identity
- [macos-signing.md](macos-signing.md) — Code signing for dev builds
- [install-nix.md](install-nix.md) — Alternative: Nix/Home Manager install
- [version-history.md](version-history.md) — Update channels and versioning
