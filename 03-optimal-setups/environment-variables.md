# Environment Variables

**Last Updated**: 2026-04-07 (Session 30 — expanded with loading precedence, shell import, runtime-injected vars, UI theming, nvm TLS fix)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/getting-started
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/help/environment.md

## Overview

OpenClaw loads environment variables from multiple sources. Values are applied with a fixed precedence — earlier sources win and later sources cannot override them.

### Loading Precedence (Highest to Lowest)

1. Process environment from parent shell or daemon
2. Local `.env` in the current working directory
3. Global `.env` at `~/.openclaw/.env`
4. `env` block in `~/.openclaw/openclaw.json`
5. Optional login-shell import (if `env.shellEnv.enabled: true`)

> Ubuntu installations also check `~/.config/openclaw/gateway.env` as a compatibility fallback.

---

## Core Path Variables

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

## Config File `env` Block

Instead of shell-level exports, set variables directly in `openclaw.json`:

```json5
{
  env: {
    OPENROUTER_API_KEY: "sk-or-...",
    vars: { GROQ_API_KEY: "gsk-..." }
  }
}
```

Both `env.KEY` and `env.vars.KEY` formats are equivalent.

---

## Shell Environment Import

To inherit your login shell's full environment (e.g., for nvm, pyenv, or custom PATH):

```json5
{
  env: {
    shellEnv: {
      enabled: true,
      timeoutMs: 15000  // default: no timeout
    }
  }
}
```

Or via environment variable:
```bash
export OPENCLAW_LOAD_SHELL_ENV=1
export OPENCLAW_SHELL_ENV_TIMEOUT_MS=15000
```

---

## Runtime-Injected Variables

OpenClaw injects `OPENCLAW_SHELL` into spawned processes to identify the execution context:

| Value | Context |
|-------|---------|
| `exec` | Commands run via the exec tool |
| `acp` | ACP agent process |
| `acp-client` | ACP client context |
| `tui-local` | TUI running locally |

---

## UI Theming

```bash
OPENCLAW_THEME=light   # Force light theme
OPENCLAW_THEME=dark    # Force dark theme
# Or auto-detect from terminal's COLORFGBG variable
```

---

## ARM / Performance Variables

For ARM-based servers (Oracle Ampere, Hetzner CAX, AWS Graviton):

```bash
NODE_COMPILE_CACHE=/tmp/openclaw-compile-cache
OPENCLAW_NO_RESPAWN=1
```

---

## nvm TLS Fix

Node.js installed via nvm may lack modern root CA certificates, causing TLS failures when connecting to APIs:

```bash
NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt
```

Add to `~/.openclaw/.env` for persistent fix.

---

## Related Topics
- [software-config.md](software-config.md) — Config file structure and examples
- [performance-tuning.md](performance-tuning.md) — Performance tips
- [../01-getting-started/installation.md](../01-getting-started/installation.md) — Installation
- [../01-getting-started/platforms-linux.md](../01-getting-started/platforms-linux.md) — Linux-specific env setup
