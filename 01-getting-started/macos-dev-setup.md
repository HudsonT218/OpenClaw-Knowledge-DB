# macOS Developer Setup

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/dev-setup.md (2026-04-07)

---

## Overview

This guide covers building and running the OpenClaw macOS application from source code.

---

## Prerequisites

| Requirement | Version |
|------------|---------|
| Xcode | 26.2+ (for Swift development) |
| Node.js | 24 recommended (22.14+ LTS also supported) |
| Package manager | pnpm |

---

## Build Steps

### Step 1 — Install Dependencies

```bash
pnpm install
```

### Step 2 — Build and Package

```bash
./scripts/package-mac-app.sh
```

This creates the packaged application in `dist/OpenClaw.app`.

The script automatically applies **ad-hoc signing** if no Apple Developer ID certificate exists. See the macOS app README on GitHub for additional configuration details.

### Step 3 — Install the CLI

The application requires a global `openclaw` CLI tool. Install via the app's **General settings tab** or manually:

```bash
npm install -g openclaw@<version>
```

Alternative package managers (pnpm, bun) are supported, though Node is recommended for gateway runtime.

---

## Troubleshooting

### Build Issues

Mismatches between toolchain and SDK typically require updating macOS and Xcode to align versions.

Verification commands:
```bash
xcodebuild -version
xcrun swift --version
```

### Permission Crashes

Speech Recognition or Microphone access failures may stem from a corrupted TCC cache.

**Fix:**
```bash
tccutil reset All ai.openclaw.mac.debug
```

Or temporarily change the `BUNDLE_ID` in the packaging script to get a fresh permission prompt.

### Gateway Delays

Persistent "Starting..." status suggests a zombie process occupying the port.

**Diagnosis and fix:**
```bash
# Check gateway status
openclaw gateway status

# Stop the service
openclaw gateway stop

# Find the listener
lsof -nP -iTCP:18789 -sTCP:LISTEN
```

---

## Signing Notes

- **Ad-hoc signing** is applied automatically when no Apple Developer ID exists
- The stable debug bundle ID is `ai.openclaw.mac.debug`
- Build metadata includes timestamp and commit hash
- Environment variables: `SIGN_IDENTITY`, `ALLOW_ADHOC_SIGNING`, `SKIP_TEAM_ID_CHECK`

For production macOS app builds with full distribution signing, see [macOS Signing](macos-signing.md).

---

## Pi Development Workflow

For developing the Pi integration specifically, see [Pi Development Workflow](pi-dev-workflow.md) for test commands, live provider testing setup, and state directory structure.

---

## Related Docs

- [macOS Signing](macos-signing.md) — package script, ad-hoc caveats, TeamID enforcement
- [macOS Overview](macos-overview.md) — platform modes and capabilities
- [macOS Gateway Lifecycle](macos-gateway-lifecycle.md) — launchd, attach-only mode, dev builds
- [CI Integration](../03-optimal-setups/ci-integration.md) — CI pipeline for development builds
