# Initial Setup

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/getting-started
- https://docs.openclaw.ai/gateway/configuration
- https://github.com/openclaw/openclaw (README.md)

## Overview

After installing, `openclaw onboard --install-daemon` is the single recommended setup command. It walks through model configuration, gateway startup as a system service, and channel pairing.

## Quick Setup (5 minutes)

### Step 1: Install

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
```

### Step 2: Run Onboarding

```bash
openclaw onboard --install-daemon
```

The wizard walks you through:
- Choosing a model provider (Anthropic, OpenAI, Google, etc.)
- Setting an API key or OAuth
- Configuring the Gateway daemon (runs at startup)

Takes ~2 minutes.

### Step 3: Verify Gateway is Running

```bash
openclaw gateway status
```

Expected output: Gateway listening on port **18789**.

### Step 4: Open the Dashboard

```bash
openclaw dashboard
```

Opens the Control UI at http://127.0.0.1:18789 in your browser. If it loads, everything is working.

### Step 5: Send Your First Message

Type a message in the Control UI chat. You should receive an AI reply.

## Gateway Configuration File

Config lives at `~/.openclaw/openclaw.json` (JSON5 format — comments allowed).

The gateway watches this file and hot-reloads most changes without a restart.

### Minimal Config Example

```json5
// ~/.openclaw/openclaw.json
{
  agents: { defaults: { workspace: "~/.openclaw/workspace" } },
  channels: { whatsapp: { allowFrom: ["+15555550123"] } },
}
```

### Full Model + Channel Config Example

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-5.4"],
      },
      models: {
        "anthropic/claude-sonnet-4-6": { alias: "Sonnet" },
        "openai/gpt-5.4": { alias: "GPT" },
      },
    },
  },
  channels: {
    telegram: {
      enabled: true,
      botToken: "123:abc",
      dmPolicy: "pairing",
    },
  },
}
```

## Config Editing Methods

| Method | Command |
|--------|---------|
| Interactive wizard | `openclaw onboard` or `openclaw configure` |
| CLI one-liners | `openclaw config set agents.defaults.heartbeat.every "2h"` |
| Control UI | Open http://127.0.0.1:18789 → Config tab |
| Direct file edit | Edit `~/.openclaw/openclaw.json` (hot-reloads) |

### Useful Config CLI Commands

```bash
openclaw config get agents.defaults.workspace
openclaw config set agents.defaults.model.primary "anthropic/claude-opus-4-6"
openclaw config unset plugins.entries.brave.config.webSearch.apiKey
openclaw config schema   # Print JSON Schema for the full config
```

## Gateway Service Management

```bash
openclaw gateway status   # Check if running
openclaw gateway restart  # Restart
openclaw gateway stop     # Stop
openclaw gateway start    # Start
```

## Strict Config Validation

OpenClaw only accepts configurations that fully match the schema. Unknown keys or invalid values cause the Gateway to **refuse to start**.

When validation fails:
- Only diagnostic commands work: `openclaw doctor`, `openclaw logs`, `openclaw health`, `openclaw status`
- Run `openclaw doctor` to see exact issues
- Run `openclaw doctor --fix` (or `--yes`) to apply repairs

## Important Paths

| Path | Purpose |
|------|---------|
| `~/.openclaw/openclaw.json` | Main config file |
| `~/.openclaw/workspace/` | Default agent workspace |
| `~/.openclaw/credentials/` | Auth tokens and allowlists |
| `~/.openclaw/skills/` | Shared/managed skills |
| `~/.agents/skills/` | Personal agent skills |
| `/tmp/openclaw/openclaw-*.log` | Log files |

## Environment Variable Overrides

```bash
OPENCLAW_HOME           # Home directory for internal path resolution
OPENCLAW_STATE_DIR      # Override the state directory
OPENCLAW_CONFIG_PATH    # Override the config file path
```

## Connect a Channel

After initial setup, connect a messaging channel. Easiest first options:
- **Telegram**: Just need a bot token — `docs.openclaw.ai/channels/telegram`
- **Discord**: Bot token + guild setup
- **WhatsApp**: Requires phone pairing

## Related Topics
- [installation.md](installation.md) — All install methods
- [first-run-guide.md](first-run-guide.md) — Beginner walkthrough
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and access control
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Which model to choose
