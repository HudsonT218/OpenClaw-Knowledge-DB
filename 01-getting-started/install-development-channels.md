# Development and Beta Release Channels

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/development-channels.md

## Overview

OpenClaw provides three update channels with different stability guarantees. Switching channels allows you to test beta features, track the development branch, or stay on stable releases.

---

## Available Channels

| Channel | npm dist-tag | Stability | Notes |
|---------|-------------|-----------|-------|
| **stable** | `latest` | Production-ready | Recommended for most deployments |
| **beta** | `beta` | Pre-release candidates | Falls back to `latest` if beta is unavailable or outdated |
| **dev** | `dev` | Tracks `main` branch | Experimental; may have breaking changes; not for production |

---

## Switching Channels

The `--channel` flag persists the selection in configuration and determines how future updates are sourced:

```bash
openclaw update --channel stable
openclaw update --channel beta
openclaw update --channel dev
```

---

## One-Time Version Selection

Use `--tag` to target a specific version without changing persistent channel settings:

```bash
# Target a specific beta version (one-time, no persistence)
openclaw update --tag 2026.4.1-beta.1

# Target a dist-tag one-time
openclaw update --tag beta

# Target main branch (source checkout)
openclaw update --tag main

# Fully qualified package spec
openclaw update --tag openclaw@2026.4.1-beta.1
```

**Limitations:**
- Applies only to package-based installs (not source checkouts)
- Does not persist between subsequent updates
- Downgrades require confirmation (downgrade protection)

---

## Preview Mode (Dry Run)

Preview what an update would do without applying it:

```bash
openclaw update --dry-run
openclaw update --channel beta --dry-run
openclaw update --tag 2026.4.1-beta.1 --dry-run
openclaw update --dry-run --json
```

---

## Check Current Status

```bash
openclaw update status
```

---

## Plugin Synchronization

When switching channels, plugin sources are automatically synchronized:
- **dev channel**: prefers bundled plugin versions (from repo)
- **stable/beta channels**: restores npm-sourced plugin packages

---

## Release Tagging Standards

| Tag format | Usage |
|-----------|-------|
| `vYYYY.M.D` | Stable releases |
| `vYYYY.M.D-beta.N` | Beta candidates |

Tags are **immutable** — never reused or relocated. npm dist-tags are the authoritative source for package-manager installs.

---

## Platform Notes

Beta and dev builds may omit macOS app distributions. The corresponding git tags and npm dist-tags remain publishable even if the `.app` bundle is absent.

---

## Related

- [version-history.md](version-history.md) — Full update guide, auto-updater config, version detective
- [install-bun.md](install-bun.md) — Bun runtime (dev/test use only)
- [install-nix.md](install-nix.md) — Nix installation with declarative version pinning
