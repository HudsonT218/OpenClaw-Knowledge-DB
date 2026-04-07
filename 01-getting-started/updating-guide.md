# Updating Guide

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/updating.md

## Overview

Keep OpenClaw up to date using `openclaw update` or by re-running the installer.

---

## Recommended: `openclaw update`

The fastest way to update. Detects your install type (npm or git), fetches the latest version, runs `openclaw doctor`, and restarts the gateway.

```bash
openclaw update
```

Switch channels or target a specific version:

```bash
openclaw update --channel beta
openclaw update --tag main
openclaw update --dry-run   # preview without applying
```

**Note on `--channel beta`**: Prefers beta, but the runtime falls back to stable/latest when the beta tag is missing or older than latest stable. Use `--tag beta` if you want the raw npm beta dist-tag for a one-off package update.

See [Development Channels](install-release-channels.md) for channel semantics.

---

## Alternative: Re-run the Installer

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

Add `--no-onboard` to skip onboarding. For source installs, pass `--install-method git --no-onboard`.

---

## Alternative: Manual npm, pnpm, or bun

```bash
npm i -g openclaw@latest
```

```bash
pnpm add -g openclaw@latest
```

```bash
bun add -g openclaw@latest
```

---

## Auto-Updater

The auto-updater is off by default. Enable it in `~/.openclaw/openclaw.json`:

```json
{
  "update": {
    "channel": "stable",
    "auto": {
      "enabled": true,
      "stableDelayHours": 6,
      "stableJitterHours": 12,
      "betaCheckIntervalHours": 1
    }
  }
}
```

| Channel | Behavior |
|---------|----------|
| `stable` | Waits `stableDelayHours`, then applies with deterministic jitter across `stableJitterHours` (spread rollout) |
| `beta` | Checks every `betaCheckIntervalHours` (default: hourly) and applies immediately |
| `dev` | No automatic apply. Use `openclaw update` manually |

The gateway also logs an update hint on startup (disable with `update.checkOnStart: false`).

---

## After Updating

### Step 1: Run Doctor

```bash
openclaw doctor
```

Migrates config, audits DM policies, and checks gateway health. See [Gateway Doctor](../03-optimal-setups/gateway-doctor.md).

### Step 2: Restart the Gateway

```bash
openclaw gateway restart
```

### Step 3: Verify

```bash
openclaw health
```

---

## Rollback

### Pin a Version (npm)

```bash
npm i -g openclaw@<version>
openclaw doctor
openclaw gateway restart
```

Tip: `npm view openclaw version` shows the current published version.

### Pin a Commit (Source Install)

```bash
git fetch origin
git checkout "$(git rev-list -n 1 --before="2026-01-01" origin/main)"
pnpm install && pnpm build
openclaw gateway restart
```

To return to latest: `git checkout main && git pull`.

---

## Troubleshooting

- Run `openclaw doctor` again and read the output carefully.
- For `openclaw update --channel dev` on source checkouts, the updater auto-bootstraps `pnpm` when needed. If you see a pnpm/corepack bootstrap error, install `pnpm` manually and rerun the update.
- Check [Gateway Troubleshooting](../03-optimal-setups/gateway-troubleshooting.md)
- Ask in Discord: https://discord.gg/clawd

---

## Related Docs

- [Installation Overview](installation.md) — all installation methods
- [Installer Internals](installer-internals.md) — installer script details
- [Gateway Doctor](../03-optimal-setups/gateway-doctor.md) — health checks after updates
- [Migration and Backup](migration-and-backup.md) — major version migration guides
