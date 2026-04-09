# Environment Variables

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/environment
- https://docs.openclaw.ai/start/getting-started
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/gateway/security

## Overview

OpenClaw supports environment variables for overriding paths, running multiple instances, and passing sensitive credentials without storing them in config files. Variables are loaded from multiple sources with a defined precedence order.

### Loading Precedence (highest to lowest)

1. Process environment (already set in shell before OpenClaw starts)
2. `~/.openclaw/.env` file (recommended for service installs)
3. `.env` in current working directory
4. `env:` block in `openclaw.json` config
5. Shell env import: opt-in, set `env.shellEnv.enabled: true` (with `OPENCLAW_LOAD_SHELL_ENV=1` env var)

**Note**: Service installations (systemd/LaunchAgent) may not inherit your shell environment. Use `~/.openclaw/.env` to reliably supply credentials in service mode.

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

## Runtime Marker Variables (Auto-Set)

These are injected automatically by OpenClaw into spawned processes. Do not set them manually.

| Variable | Values | Set When |
|----------|--------|---------|
| `OPENCLAW_SHELL` | `exec`, `acp`, `acp-client`, `tui-local` | Injected into spawned shell contexts |

## Display and Theme Variables

| Variable | Purpose | Valid Values |
|----------|---------|-------------|
| `OPENCLAW_THEME` | Override TUI color palette | `light`, `dark` (default: auto-detected) |
| `COLORFGBG` | Terminal background hint for palette selection | Terminal-provided (e.g., `15;0` for dark) |

```bash
# Force dark theme
OPENCLAW_THEME=dark openclaw dashboard
```

## Shell Environment Import

| Variable | Purpose | Default |
|----------|---------|---------|
| `OPENCLAW_LOAD_SHELL_ENV` | Enable login shell environment import | Disabled (`0`) |
| `OPENCLAW_SHELL_ENV_TIMEOUT_MS` | Timeout for shell import operation | `15000` |

Shell env import spawns a login shell (`-l`) and captures its environment. Useful when API keys are set in `~/.zshrc` or `~/.bash_profile`:

```bash
OPENCLAW_LOAD_SHELL_ENV=1 openclaw gateway start
```

Or enable persistently in config:
```json5
{
  env: {
    shellEnv: {
      enabled: true,
      timeoutMs: 15000
    }
  }
}
```

## Security Environment Variables

| Variable | Purpose |
|----------|---------|
| `OPENCLAW_GATEWAY_PASSWORD` | Gateway password (avoids storing in config) |
| `OPENCLAW_DISABLE_BONJOUR` | Disables mDNS discovery entirely |
| `OPENCLAW_ALLOW_INSECURE_PRIVATE_WS` | Break-glass: plaintext WebSocket on private networks |

```bash
# Service install — set password without exposing in config
echo "OPENCLAW_GATEWAY_PASSWORD=your-strong-password" >> ~/.openclaw/.env
```

## Provider API Key Variables

Recognized API key variables (used by OpenClaw provider authentication):

| Variable | Provider |
|----------|---------|
| `ANTHROPIC_API_KEY` | Anthropic (Claude) |
| `OPENAI_API_KEY` | OpenAI (GPT models) |
| `GEMINI_API_KEY` | Google Gemini |
| `GROQ_API_KEY` | Groq |
| `BRAVE_API_KEY` | Brave Search (web search tool) |
| `OPENROUTER_API_KEY` | OpenRouter |
| `ELEVENLABS_API_KEY` | ElevenLabs TTS |
| `HONCHO_API_KEY` | Honcho memory backend |
| `TELEGRAM_BOT_TOKEN` | Telegram channel |
| `DISCORD_BOT_TOKEN` | Discord channel |
| `SLACK_BOT_TOKEN` | Slack channel (xoxb- prefix) |
| `SLACK_APP_TOKEN` | Slack Socket Mode (xapp- prefix) |

For API key rotation (multiple keys), use comma/semicolon-separated format:
```bash
ANTHROPIC_API_KEYS="sk-ant-key1,sk-ant-key2,sk-ant-key3"
# or numbered format:
ANTHROPIC_API_KEY_1="sk-ant-key1"
ANTHROPIC_API_KEY_2="sk-ant-key2"
```

## Node / Node.js Variables

| Variable | Purpose | Example |
|----------|---------|---------|
| `NODE_EXTRA_CA_CERTS` | CA certificate store for nvm Node installs | `/etc/ssl/certs/ca-certificates.crt` |

## Using env: Block in Config (Inline Injection)

The config file can inject env vars into the Gateway process:

```json5
{
  env: {
    OPENROUTER_API_KEY: "sk-or-...",
    BRAVE_API_KEY: "${BRAVE_API_KEY}",     // passthrough from process env
    CUSTOM_ENDPOINT: "https://api.example.com"
  }
}
```

Use `${VAR_NAME}` substitution syntax to reference process env vars anywhere in config:

```json5
{
  channels: {
    telegram: {
      botToken: "${TELEGRAM_BOT_TOKEN}"
    }
  }
}
```

## Full Reference

The official full environment variable reference:
https://docs.openclaw.ai/help/environment

## Related Topics
- [software-config.md](software-config.md) — Config examples
- [config-schema-reference.md](config-schema-reference.md) — Full config schema reference
- [performance-tuning.md](performance-tuning.md) — Performance tips
- [../01-getting-started/installation.md](../01-getting-started/installation.md) — Installation
- [../04-security/api-key-management.md](../04-security/api-key-management.md) — API key security
