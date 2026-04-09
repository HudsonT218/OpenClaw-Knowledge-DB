# CLI Command Reference

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/gateway/cli
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/help/faq

## Overview

OpenClaw exposes a rich CLI (`openclaw`) for managing the gateway, agents, models, skills, sessions, pairing, config, and diagnostics. This is the comprehensive reference. For quick power-user combos, see [power-user-tips.md](../10-tips-and-tricks/power-user-tips.md).

---

## Global Flags

These flags apply to most commands:

| Flag | Description |
|------|-------------|
| `--config <path>` | Override config file path |
| `--home <dir>` | Override `OPENCLAW_HOME` |
| `--port <n>` | Override gateway port (default `18789`) |
| `--json` | Output as JSON where supported |
| `--quiet` | Suppress non-essential output |
| `--verbose` | Verbose logging |
| `--help` / `-h` | Show help for any command |

---

## Gateway Commands

```bash
# Start the gateway (foreground)
openclaw gateway

# Start as a background daemon
openclaw gateway --daemon

# Stop the running gateway
openclaw gateway stop

# Restart gateway (re-reads config)
openclaw gateway restart

# Show gateway status
openclaw gateway status

# Check gateway connectivity + channel health
openclaw gateway health

# Upgrade the gateway binary in place
openclaw upgrade
```

---

## Status and Diagnostics

```bash
# Quick status — are all channels and models up?
openclaw status

# Full status including all agent states
openclaw status --all

# Deep probe — active connectivity checks on each channel
openclaw status --deep

# Run the self-diagnostic tool (checks config, auth, channels)
openclaw doctor

# Open the web dashboard
openclaw dashboard

# Print version info
openclaw version
```

---

## Configuration Commands

```bash
# Open config in $EDITOR
openclaw config edit

# Print full parsed config
openclaw config show

# Get a specific config value
openclaw config get agents.defaults.model.primary

# Set a config value
openclaw config set agents.defaults.model.primary "anthropic/claude-opus-4-6"

# Unset (remove) a config key
openclaw config unset agents.defaults.models

# Print the full config JSON Schema
openclaw config schema

# Look up schema for a specific path
openclaw config schema lookup agents.defaults.heartbeat

# Validate current config file
openclaw config validate

# Print config file path
openclaw config path

# Reset config to defaults (destructive — prompts for confirmation)
openclaw config reset
```

---

## Agent Commands

```bash
# List all configured agents
openclaw agents list

# List agents with their channel bindings
openclaw agents list --bindings

# Add a new agent by ID
openclaw agents add work
openclaw agents add personal

# Remove an agent
openclaw agents remove work

# Show agent status (running, sessions, model)
openclaw agents status work

# Send a message to a specific agent from the CLI
openclaw agents message work "Summarize my emails from today"
```

---

## Model Commands

```bash
# List all configured models + auth status
openclaw models list

# Check which models are currently authenticated
openclaw models status

# Scan OpenRouter for available free-tier models
openclaw models list --scan-openrouter-free

# Test a model (sends a quick probe message)
openclaw models test anthropic/claude-sonnet-4-6

# Switch the primary model
openclaw config set agents.defaults.model.primary "anthropic/claude-opus-4-6"

# Add a fallback model
openclaw models add-fallback groq/llama-3.3-70b-versatile
```

---

## Skills Commands

```bash
# List all installed skills
openclaw skills list

# Show details about a skill
openclaw skills info github

# Install a skill from ClaWHub
openclaw skills install github
openclaw skills install obsidian
openclaw skills install home-assistant

# Update a specific skill
openclaw skills update github

# Update all installed skills
openclaw skills update --all

# Uninstall a skill
openclaw skills uninstall github

# Show skill precedence resolution for a given name
openclaw skills resolve github

# Validate skill SKILL.md file
openclaw skills validate ./SKILL.md
```

---

## Pairing Commands

```bash
# List pending pairing requests on all channels
openclaw pairing list

# List pending requests for a specific channel
openclaw pairing list telegram
openclaw pairing list whatsapp
openclaw pairing list discord

# Approve a pending request by code
openclaw pairing approve telegram ABC12345

# Reject a pending request by code
openclaw pairing reject telegram ABC12345

# List all approved senders (allowFrom)
openclaw pairing allowlist telegram

# Remove an approved sender
openclaw pairing remove telegram tg:123456789

# Generate a new pairing code for the mobile app
openclaw pairing generate
```

---

## Session Commands

```bash
# List all active and recent sessions
openclaw sessions list

# Show details of a session
openclaw sessions show <session-id>

# Show conversation history for a session
openclaw sessions history <session-id>

# Abort a running session
openclaw sessions abort <session-id>

# Abort all running sessions
openclaw sessions abort --all

# Export a session to JSON
openclaw sessions export <session-id> --out session.json

# Delete session history
openclaw sessions delete <session-id>
```

---

## Cron Commands

```bash
# Add a cron job (interactive)
openclaw cron add

# Add a cron job non-interactively
openclaw cron add --schedule "0 9 * * 1-5" --message "Morning briefing"

# Add a cron job targeting a specific agent
openclaw cron add --schedule "0 18 * * 5" --agent work --message "Weekly review"

# List all cron jobs
openclaw cron list

# Show cron job details
openclaw cron show <id>

# Trigger a cron job immediately
openclaw cron run <id>

# Remove a cron job
openclaw cron remove <id>

# Disable a cron job without deleting it
openclaw cron disable <id>

# Enable a disabled cron job
openclaw cron enable <id>
```

---

## Onboarding / Auth Commands

```bash
# Run the interactive setup wizard
openclaw onboard

# Authenticate a specific provider
openclaw onboard anthropic
openclaw onboard openai
openclaw onboard google

# Re-run onboarding for a channel
openclaw onboard telegram
openclaw onboard discord

# Deauthorize a provider
openclaw auth revoke anthropic

# List auth profiles
openclaw auth list

# Show which profiles are active
openclaw auth status
```

---

## Logs Commands

```bash
# Show recent logs
openclaw logs

# Follow logs in real time
openclaw logs --follow

# Show logs for a specific agent
openclaw logs --agent work

# Show only error-level logs
openclaw logs --level error

# Show logs from last N minutes
openclaw logs --since 30m

# Write logs to a file
openclaw logs --out openclaw.log

# Access the raw log file directly (fallback if gateway is down)
# Log files are at: /tmp/openclaw/openclaw-<timestamp>.log
```

---

## Plugin Commands

```bash
# List installed plugins
openclaw plugins list

# Install a plugin
openclaw plugins install brave
openclaw plugins install comfyui

# Update a plugin
openclaw plugins update brave

# Uninstall a plugin
openclaw plugins uninstall brave

# Show plugin info
openclaw plugins info brave
```

---

## Workspace Commands

```bash
# Show the current workspace path
openclaw workspace path

# Open the workspace directory in the file manager
openclaw workspace open

# Initialize a new workspace with scaffold files
openclaw workspace init

# Show workspace status (AGENT.md, SKILLS, heartbeat config)
openclaw workspace status
```

---

## In-Chat Slash Commands

These are typed in the chat interface (Telegram, Discord, etc.):

| Command | Description |
|---------|-------------|
| `/model` | Open model picker |
| `/model list` | Show numbered model list |
| `/model 3` | Switch to model #3 from list |
| `/model anthropic/claude-opus-4-6` | Switch to a specific model |
| `/model status` | Show current model + auth profile |
| `/new` | Start a fresh session |
| `/reset` | Reset session state (keeps history) |
| `/abort` | Stop current running task |
| `/status` | Show session status and token usage |
| `/skills` | List currently loaded skills |
| `/pair` | Generate a pairing code for this device |
| `/pair pending` | Show pending device pairing requests |

---

## Common Pipelines

```bash
# Full health check after config change
openclaw config validate && openclaw gateway restart && openclaw status --deep

# Add a new model and verify it works
openclaw config set agents.defaults.model.primary "openai/gpt-5.4" && openclaw models test openai/gpt-5.4

# Check what's running, then tail logs
openclaw status && openclaw logs --follow

# Export all sessions before upgrading
openclaw sessions list --json | jq -r '.[].id' | xargs -I{} openclaw sessions export {} --out sessions/{}

# One-liner to find all auth issues
openclaw doctor | grep -i "error\|warn\|fail"
```

---

## Exit Codes

| Code | Meaning |
|------|---------|
| `0` | Success |
| `1` | General error |
| `2` | Configuration error |
| `3` | Authentication error |
| `4` | Network / connectivity error |
| `5` | Command not found / invalid subcommand |

---

## Environment Variable Overrides

Any config value can be overridden via environment variable. All use the prefix `OPENCLAW_`:

```bash
OPENCLAW_HOME=~/.openclaw-alt openclaw gateway   # alternate home
OPENCLAW_CONFIG_PATH=/etc/openclaw/config.json openclaw gateway
OPENCLAW_STATE_DIR=/var/openclaw openclaw gateway
OPENCLAW_PROFILE=work openclaw gateway
OPENCLAW_PORT=18790 openclaw gateway              # alternate port
```

---

## Related Topics
- [software-config.md](software-config.md) — Full config reference
- [environment-variables.md](environment-variables.md) — Env var reference
- [../10-tips-and-tricks/power-user-tips.md](../10-tips-and-tricks/power-user-tips.md) — Power user CLI combos
- [../02-error-fixes/runtime-errors.md](../02-error-fixes/runtime-errors.md) — CLI error troubleshooting
