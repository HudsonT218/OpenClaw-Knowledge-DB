# Initial Setup

**Last Updated**: 2026-04-08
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

---

## Pre-Setup Environment Checklist

Before running `openclaw onboard`, verify each item:

| Check | Command | Expected |
|-------|---------|----------|
| Node version | `node --version` | `v22.14.0` or higher |
| npm version | `npm --version` | `9.x` or higher |
| Internet access | `curl -I https://openclaw.ai` | `HTTP/2 200` |
| Port 18789 free | `lsof -i :18789` | No output (port unused) |
| Disk space | `df -h ~` | 500 MB+ free recommended |
| Shell profile writable | `ls -la ~/.zshrc` or `~/.bashrc` | Exists and writable |

---

## Common First-Run Mistakes

### Mistake 1: Running `onboard` Without `--install-daemon`

```bash
# This starts the wizard but does NOT install the background service
openclaw onboard

# Correct: installs Gateway as a persistent daemon
openclaw onboard --install-daemon
```

Without `--install-daemon`, the Gateway stops when you close the terminal. Add it even if you already ran `onboard`.

---

### Mistake 2: Wrong API Key Format

Each provider requires a specific format:

| Provider | Key Format | Notes |
|----------|-----------|-------|
| Anthropic | `sk-ant-api03-...` | Claude models |
| OpenAI | `sk-proj-...` or `sk-...` | GPT and o-series |
| Google | OAuth token or API key | Gemini models |
| Mistral | 32-char alphanumeric | |
| Groq | `gsk_...` | |

If the key fails validation during onboard, run:
```bash
openclaw config set agents.defaults.model.primary "anthropic/claude-sonnet-4-6"
openclaw config set agents.defaults.model.apiKey "sk-ant-api03-..."
openclaw gateway restart
```

---

### Mistake 3: Editing JSON5 with Invalid Syntax

`openclaw.json` uses JSON5 (comments allowed, trailing commas OK) but still strict about braces and quotes. A common mistake is adding a trailing comma after the last key in a JSON5 object with a nested object.

**Diagnose**:
```bash
openclaw doctor
```

Output will show the exact line causing the parse error. If the Gateway refuses to start, `openclaw doctor --fix` can repair common syntax issues.

---

### Mistake 4: Pairing the Wrong Channel First

The easiest pairing is Telegram — it requires just a bot token and works immediately. Avoid starting with WhatsApp or email if you are new to OpenClaw; they have more steps and are harder to debug.

Quick Telegram setup:
1. Message `@BotFather` on Telegram → `/newbot` → copy the token
2. Add to config:
```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "YOUR_TOKEN",
      dmPolicy: "pairing",
    },
  },
}
```
3. `openclaw gateway restart`
4. DM your bot → it will send a pairing code → confirm in Control UI

---

### Mistake 5: Assuming Hot-Reload Applies to Everything

Most config keys hot-reload without a Gateway restart. However, these require a restart:

- `gateway.port` changes
- Adding new skills or plugins
- Changing `OPENCLAW_STATE_DIR`
- Daemon service changes (`openclaw gateway install-daemon`)

When in doubt: `openclaw gateway restart`

---

### Mistake 6: Not Checking Logs When Something Fails

The single most useful debug command:
```bash
openclaw logs --follow
```

Or check the log file directly:
```bash
tail -f /tmp/openclaw/openclaw-*.log
```

---

## First Config: Recommended Baseline

This is a solid starting config for a fresh setup — covers model, workspace, and a Telegram channel with pairing required:

```json5
// ~/.openclaw/openclaw.json
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-4.1"],
      },
      heartbeat: {
        enabled: false,   // turn on once you have use cases ready
      },
    },
  },
  channels: {
    telegram: {
      enabled: true,
      botToken: "YOUR_TELEGRAM_BOT_TOKEN",
      dmPolicy: "pairing",   // require pairing before anyone can message
    },
  },
}
```

Apply changes:
```bash
openclaw gateway restart
openclaw doctor    # verify no config errors
openclaw gateway status  # confirm listening on 18789
```

---

## Post-Setup Verification Steps

Run these after onboarding to confirm everything works:

```bash
# 1. Gateway is running
openclaw gateway status

# 2. Config is valid
openclaw doctor

# 3. Model is reachable (sends a test ping)
openclaw health

# 4. Open the UI
openclaw dashboard

# 5. Send a test message in the Control UI
# Type: "What's 2 + 2?" — you should get a reply
```

If all five pass, you have a fully working OpenClaw setup.

---

## Workspace Setup Tips

The workspace is where agents write files. Choose it deliberately:

```bash
# Default (fine for most uses)
~/.openclaw/workspace/

# For Obsidian integration — point to your vault
~/Documents/Obsidian/MyVault/

# For development work — point to your projects directory
~/code/
```

Change via config:
```bash
openclaw config set agents.defaults.workspace "~/Documents/Obsidian/MyVault"
openclaw gateway restart
```

Agents can only read and write within the workspace by default. Do not set workspace to `/` or your entire home directory.

---

## Related Topics
- [installation.md](installation.md) — All install methods
- [first-run-guide.md](first-run-guide.md) — Beginner walkthrough
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and access control
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Which model to choose
