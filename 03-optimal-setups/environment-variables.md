# Environment Variables

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/getting-started
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/help/environment (referenced)

## Overview

OpenClaw supports environment variables for overriding paths and running multiple instances. These are useful for CI/automation, service accounts, and multi-profile setups.

## Core Path Variables

| Variable | Purpose | Default |
|----------|---------|---------|
| `OPENCLAW_HOME` | Home directory for internal path resolution | `~/.openclaw` |
| `OPENCLAW_STATE_DIR` | Override the state directory | `~/.openclaw` |
| `OPENCLAW_CONFIG_PATH` | Override the config file path | `~/.openclaw/openclaw.json` |
| `OPENCLAW_PROFILE` | Switch workspace profile | (none) |
| `OPENCLAW_GATEWAY_URL` | Point CLI at a remote gateway | `http://127.0.0.1:18789` |

## OPENCLAW_PROFILE

Run different workspace profiles without changing config:

```bash
# Work profile — uses ~/.openclaw/workspace-work
OPENCLAW_PROFILE=work openclaw dashboard

# Personal profile — uses ~/.openclaw/workspace-personal
OPENCLAW_PROFILE=personal openclaw dashboard
```

## Running a Second Instance

Run a completely separate OpenClaw instance:

```bash
# Instance 2 with different config and port
OPENCLAW_CONFIG_PATH=~/.openclaw/openclaw-alt.json \
OPENCLAW_STATE_DIR=~/.openclaw-alt \
openclaw gateway --port 18790
```

## Remote Gateway

Point the CLI at a remote or non-default gateway:

```bash
export OPENCLAW_GATEWAY_URL="http://your-server:18789"
openclaw status
openclaw dashboard
```

Or via config:
```json5
{
  gateway: {
    remoteUrl: "http://your-server:18789",
  },
}
```

## CI/Automation Usage

For running OpenClaw in CI or as a service account:

```bash
# Override all paths to avoid touching user home
OPENCLAW_HOME=/opt/openclaw \
OPENCLAW_STATE_DIR=/opt/openclaw/state \
OPENCLAW_CONFIG_PATH=/opt/openclaw/config.json \
openclaw gateway start
```

## Shell Profile Setup

Add to `~/.zshrc` or `~/.bashrc` for persistent config:

```bash
# Optional: point to remote gateway
export OPENCLAW_GATEWAY_URL="http://127.0.0.1:18789"

# Optional: default profile
export OPENCLAW_PROFILE=personal
```

## Installation-Related Variables

| Variable | Purpose |
|----------|---------|
| `SHARP_IGNORE_GLOBAL_LIBVIPS` | Fix sharp build errors: set to `1` |

```bash
SHARP_IGNORE_GLOBAL_LIBVIPS=1 npm install -g openclaw@latest
```

## Ollama Variables (For Local Model Setup)

| Variable | Purpose | Example |
|----------|---------|---------|
| `OLLAMA_KEEP_ALIVE` | How long to keep models in RAM | `24h` or `-1` |
| `OLLAMA_HOST` | Ollama server address | `0.0.0.0:11434` |

```bash
# Add to shell profile for persistent model caching
export OLLAMA_KEEP_ALIVE=24h
```

## Full Reference

The official full environment variable reference:
https://docs.openclaw.ai/help/environment

## Related Topics
- [software-config.md](software-config.md) — Config examples
- [performance-tuning.md](performance-tuning.md) — Performance tips
- [../01-getting-started/installation.md](../01-getting-started/installation.md) — Installation
