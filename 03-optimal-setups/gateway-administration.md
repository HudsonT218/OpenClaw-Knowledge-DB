# Gateway Administration Reference

**Last Updated**: 2026-04-06
**Confidence**: Verified (CLI commands) + Community-reported (operational patterns)
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/install

## Overview

The OpenClaw Gateway is the central daemon process that manages agents, sessions, model connections, channel integrations, and cron jobs. This document covers the full administrative CLI for managing a running gateway.

---

## Gateway Lifecycle Commands

```bash
# Start the gateway (foreground)
openclaw gateway start

# Start as background daemon
openclaw gateway start --daemon

# Install as OS service (start on boot)
openclaw onboard --install-daemon

# Stop the gateway
openclaw gateway stop

# Restart the gateway
openclaw gateway restart

# Restart gracefully (waits for active sessions to complete)
openclaw gateway restart --graceful

# View gateway status
openclaw status

# Open the Control UI dashboard in browser
openclaw dashboard
```

---

## Config Management

### Editing Config

```bash
# Open config in default editor
openclaw config edit

# Get a specific config value
openclaw config get agents.defaults.model.primary

# Set a config value (hot-reload — no restart needed for most keys)
openclaw config set agents.defaults.model.primary "anthropic/claude-opus-4-6"

# Unset a config value
openclaw config unset providers.anthropic.apiKey

# Validate config without restarting
openclaw config validate

# Get the config file path
openclaw config path

# View full config (with secrets redacted)
openclaw config show
```

### Config Hot-Reload

Most config keys take effect immediately without a gateway restart. A few require restart:

| Key | Hot-reloads? | Notes |
|-----|-------------|-------|
| `agents.defaults.model` | Yes | Applies to new sessions |
| `agents.defaults.heartbeat` | Yes | Applies to next heartbeat tick |
| `channels.*` | No — restart needed | Channel connections must be re-established |
| `cron.jobs` | Yes | New jobs active immediately |
| `gateway.port` | No — restart needed | Port binding can't change live |
| `gateway.controlUi.root` | No — restart needed | UI rebuild requires restart |
| `agents.list` | Yes | New agents available immediately |
| `auth.profiles` | Yes | Auth rotation updates immediately |

When in doubt, run `openclaw config validate` then `openclaw gateway restart`.

### Config Schema Exploration

```bash
# View full config schema with documentation
openclaw config schema

# Look up a specific path
openclaw config schema lookup agents.defaults.heartbeat.quiet

# Dump schema as JSON (for programmatic use)
openclaw config schema --json
```

---

## Agent Administration

```bash
# List all configured agents
openclaw agents list

# Inspect a specific agent's config and state
openclaw agent inspect <agent-id>

# Show all agents' status including model and auth
openclaw status --all-agents

# View agent logs (live)
openclaw logs --agent <agent-id> --follow

# Send a message to an agent from the CLI
openclaw agent send --agent <agent-id> "Run the morning briefing"

# Ask a secondary agent directly (agent helper)
openclaw agent helper --agent <agent-id> "What's the status of the deploy?"
```

---

## Session Management

```bash
# List active sessions
openclaw sessions list

# View a session's history
openclaw sessions history <session-id>

# View session count per agent
openclaw sessions stats

# Compact a specific session (summarize old context)
openclaw sessions compact <session-id>

# Reset (clear) a session
openclaw sessions reset <session-id>

# Delete old sessions (cleanup)
openclaw sessions prune --older-than 30d
```

---

## Model and Auth Management

```bash
# List all available models
openclaw models list

# Scan OpenRouter for free models
openclaw models list --scan-openrouter-free

# Check current model for each agent
openclaw status

# Test model connectivity
openclaw models test anthropic/claude-sonnet-4-6

# List auth profiles
openclaw auth list

# Refresh OAuth tokens
openclaw auth refresh --all

# View cooldown status
openclaw auth cooldowns

# Clear a cooldown manually
openclaw auth cooldowns clear <provider:profile-id>

# Test auth for a provider
openclaw auth test anthropic
```

---

## Skills Administration

```bash
# List installed skills
openclaw skills list

# List with version info
openclaw skills list --versions

# Install a skill
openclaw skills install <skill-slug>

# Install a specific version
openclaw skills install <slug>@<version>

# Update a specific skill
openclaw skills update <skill-slug>

# Update all skills
openclaw skills update --all

# Check for available skill updates
openclaw skills check-updates

# Remove a skill
openclaw skills remove <skill-slug>

# View skill diff before update
openclaw skills diff <skill-slug>

# View skill changelog
openclaw skills changelog <skill-slug>
```

---

## Cron Job Management

```bash
# List all cron jobs
openclaw cron list

# Enable a cron job
openclaw cron enable <job-id>

# Disable a cron job
openclaw cron disable <job-id>

# Run a cron job immediately (test/manual trigger)
openclaw cron run <job-id>

# View cron job execution history
openclaw cron history

# View history for a specific job
openclaw cron history <job-id>
```

---

## Logs and Diagnostics

```bash
# View live logs (all agents)
openclaw logs --follow

# View logs for a specific agent
openclaw logs --agent <agent-id> --follow

# Filter logs by level
openclaw logs --level error --follow

# Search logs
openclaw logs --grep "heartbeat"

# View logs from a time range
openclaw logs --since "1h"
openclaw logs --since "2026-04-05T08:00:00"

# Export logs
openclaw logs --export > ~/openclaw-logs-$(date +%Y%m%d).txt

# Run the diagnostics tool
openclaw doctor

# Auto-fix common issues
openclaw doctor --fix

# Auto-fix without prompts
openclaw doctor --yes
```

---

## Dashboard (Control UI)

The built-in Control UI is a web dashboard accessible at `http://localhost:18789`.

```bash
# Open in default browser
openclaw dashboard

# Show the dashboard URL
openclaw dashboard --url

# Use a custom UI
openclaw config set gateway.controlUi.root "$HOME/.openclaw/my-custom-ui"
openclaw gateway restart
openclaw dashboard
```

The dashboard provides:
- Real-time agent status
- Session history and search
- Model and auth profile visualization
- Log viewer
- Config editor (GUI)
- Skill management

---

## Remote Access

If you need to access the Control UI or gateway from a remote machine:

### Option 1: Tailscale Serve (Recommended)

```bash
# Share gateway over Tailscale with HTTPS
tailscale serve https:443 / http://127.0.0.1:18789

# Access from any Tailscale-connected device at:
# https://<your-machine-name>.<tailnet-name>.ts.net
```

### Option 2: Reverse Proxy (Nginx)

```nginx
server {
    listen 443 ssl;
    server_name openclaw.yourdomain.com;
    ssl_certificate /etc/letsencrypt/live/openclaw.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/openclaw.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:18789;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Update gateway config to allow the remote origin:
```json5
{
  gateway: {
    controlUi: {
      allowedOrigins: ["https://openclaw.yourdomain.com"],
    },
  },
}
```

---

## Update and Maintenance

```bash
# Check for updates
openclaw update --check

# Apply update
openclaw update

# Update to a specific version
openclaw update --version 1.2.3

# After update: verify and repair if needed
openclaw doctor
openclaw status

# If something breaks after update: rollback
npm install -g openclaw@<previous-version>
```

---

## Backup and Restore

```bash
# Backup entire OpenClaw state
tar -czf openclaw-backup-$(date +%Y%m%d).tar.gz \
  ~/.openclaw/openclaw.json \
  ~/.openclaw/credentials/ \
  ~/.openclaw/workspace/

# Restore
tar -xzf openclaw-backup-20260406.tar.gz -C ~/

# Back up a specific workspace
cp -r ~/.openclaw/workspace-work/ ~/backups/openclaw-workspace-work-$(date +%Y%m%d)/
```

**Note**: Never commit `credentials/` to a git repository. Use `.gitignore` if your workspace is under version control.

---

## Gateway Configuration Reference (Top-Level Keys)

| Key | Type | Description |
|-----|------|-------------|
| `gateway.port` | number | Port to listen on (default: 18789) |
| `gateway.host` | string | Bind address (default: "127.0.0.1") |
| `gateway.controlUi.enabled` | boolean | Enable/disable the Control UI |
| `gateway.controlUi.root` | string | Path to custom UI build |
| `gateway.controlUi.allowedOrigins` | string[] | CORS origins for remote access |
| `agents.defaults` | object | Default config applied to all agents |
| `agents.list` | array | Named agent definitions |
| `agents.routing` | array | Message routing rules |
| `channels` | object | Channel integrations |
| `providers` | object | Provider API keys |
| `auth.profiles` | array | Auth profile definitions |
| `auth.order` | object | Auth profile rotation order per provider |
| `cron.jobs` | array | Scheduled cron job definitions |
| `skills.load.extraDirs` | string[] | Additional skill directories |

---

## Related Topics
- [software-config.md](software-config.md) — Detailed config patterns
- [environment-variables.md](environment-variables.md) — Env var reference
- [../02-error-fixes/runtime-errors.md](../02-error-fixes/runtime-errors.md) — Runtime error fixes
- [../09-faq/technical-faq.md](../09-faq/technical-faq.md) — Technical Q&A
- [../04-security/network-security.md](../04-security/network-security.md) — Remote access security
