# Installing OpenClaw with Nix / Home Manager

**Last Updated**: 2026-04-07 (Session 30)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/nix.md

## Overview

OpenClaw can be installed declaratively using **`nix-openclaw`** — a Home Manager module that provides a complete, reproducible setup including the gateway, macOS companion app, and integrated tools such as Whisper, Spotify, and camera support.

**Key benefits:**
- Pre-configured gateway, macOS app, and utilities out-of-the-box
- Launchd service persistence across reboots
- Declarative plugin configuration in your flake
- One-command rollback: `home-manager switch --rollback`

---

## Prerequisites

- Determinate Nix installed (see: https://determinate.systems/posts/determinate-nix-installer)
- Home Manager set up as a flake module

---

## Installation Steps

### 1. Install Determinate Nix

Follow the official installer at the Determinate Systems site if you haven't already.

### 2. Create a local flake

Copy the agent-first template from the `nix-openclaw` repository:

```bash
git clone https://github.com/openclaw/nix-openclaw
cp -r nix-openclaw/templates/agent-first ~/my-openclaw-config
cd ~/my-openclaw-config
```

### 3. Configure secrets

Add your messaging bot tokens and API keys to `~/.secrets/`:

```bash
mkdir -p ~/.secrets
echo "sk-ant-..." > ~/.secrets/anthropic-api-key
echo "your-telegram-bot-token" > ~/.secrets/telegram-token
chmod 600 ~/.secrets/*
```

### 4. Edit your flake

Customize `flake.nix` in the template with your agent identity, channel tokens, and plugin preferences.

### 5. Apply the configuration

```bash
home-manager switch
```

### 6. Verify

Check that the launchd service is running and responds:

```bash
launchctl list | grep openclaw
openclaw status
```

---

## Nix Mode

Setting `OPENCLAW_NIX_MODE=1` enables **deterministic behavior** that disables auto-install flows (package manager prompts, auto-update checks, etc.). This is important in Nix environments where imperatively installed packages conflict with the declarative setup.

**Enable on macOS:**

```bash
defaults write ai.openclaw.mac openclaw.nixMode -bool true
```

**Enable via environment variable:**

```bash
export OPENCLAW_NIX_MODE=1
```

---

## Key Paths

| Variable | Default Location |
|----------|-----------------|
| `OPENCLAW_HOME` | User home directory |
| `OPENCLAW_STATE_DIR` | `~/.openclaw` |
| `OPENCLAW_CONFIG_PATH` | `$OPENCLAW_STATE_DIR/openclaw.json` |

---

## Rolling Back

If an update causes problems:

```bash
home-manager switch --rollback
```

This reverts to the previous generation, including the previous OpenClaw version and configuration.

---

## Related

- [installation.md](installation.md) — Standard installer and other methods
- [install-macos-vm.md](install-macos-vm.md) — macOS VM setup
- [environment-variables.md](../03-optimal-setups/environment-variables.md) — Environment variable reference
