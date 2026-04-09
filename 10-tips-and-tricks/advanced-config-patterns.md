# Advanced Configuration Patterns

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/multi-agent
- https://docs.openclaw.ai/gateway/cli
- https://openclaw.ai (community discussion)

## Overview

This document covers advanced configuration techniques beyond the basics: environment variable interpolation, dynamic config, per-agent overrides, conditional settings, multi-instance setups, and config management best practices for power users.

---

## Environment Variable Interpolation

Reference environment variables directly in config using `${env:VAR}` syntax:

```json5
{
  channels: {
    telegram: {
      botToken: "${env:TELEGRAM_BOT_TOKEN}",
    },
    discord: {
      botToken: "${env:DISCORD_BOT_TOKEN}",
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "${env:OPENCLAW_DEFAULT_MODEL}",  // change model without editing config
      },
    },
  },
}
```

This is essential for:
- Keeping secrets out of the config file
- Version-controlling config safely (commit the file, not the secrets)
- Switching environments (dev/prod) via env vars

### .env File Pattern

Pair with a `.env` file (never committed):

```bash
# ~/.openclaw/.env
TELEGRAM_BOT_TOKEN=7123456789:AAF...
DISCORD_BOT_TOKEN=MTIz...
ANTHROPIC_API_KEY=sk-ant-...
OPENCLAW_DEFAULT_MODEL=anthropic/claude-sonnet-4-6
```

Load it before starting:
```bash
set -a && source ~/.openclaw/.env && set +a && openclaw gateway --daemon
```

Or add to your shell profile:
```bash
# ~/.zshrc or ~/.bashrc
set -a; source ~/.openclaw/.env; set +a
```

---

## Defaults + Overrides Pattern

Use `agents.defaults` for global settings, then override per-agent. Only changed keys need to be specified:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-haiku-3-5",   // cheap default for all agents
        fallbacks: ["openai/gpt-4o-mini"],
      },
      heartbeat: { every: "2h", quiet: "23:00-07:00" },
      imageMaxDimensionPx: 800,
    },
    list: [
      {
        id: "deep-work",
        // Override just the model — inherits everything else from defaults
        model: {
          primary: "anthropic/claude-opus-4-6",
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
      },
      {
        id: "always-on",
        // Override just the heartbeat
        heartbeat: { every: "30m", quiet: "00:00-05:00" },
      },
      {
        id: "minimal",
        // No overrides — uses 100% of defaults
      },
    ],
  },
}
```

---

## Multi-Account Channel Setup

Run multiple bot accounts on the same channel (e.g., a work bot and a personal bot on Telegram):

```json5
{
  channels: {
    telegram: {
      accounts: [
        {
          id: "personal-bot",
          botToken: "${env:TELEGRAM_PERSONAL_BOT_TOKEN}",
          dmPolicy: "pairing",
        },
        {
          id: "work-bot",
          botToken: "${env:TELEGRAM_WORK_BOT_TOKEN}",
          dmPolicy: "allowlist",
          allowFrom: ["tg:YOUR_USER_ID"],
        },
        {
          id: "family-bot",
          botToken: "${env:TELEGRAM_FAMILY_BOT_TOKEN}",
          dmPolicy: "pairing",
        },
      ],
    },
  },
  agents: {
    list: [
      {
        id: "personal",
        bindings: [{ channel: "telegram", account: "personal-bot" }],
      },
      {
        id: "work",
        bindings: [{ channel: "telegram", account: "work-bot" }],
      },
      {
        id: "family",
        bindings: [{ channel: "telegram", account: "family-bot" }],
      },
    ],
  },
}
```

---

## Named Auth Profiles

When you have multiple API keys for the same provider (e.g., personal vs. work billing):

```json5
{
  // Auth profiles are set up via: openclaw auth add anthropic --profile work
  agents: {
    list: [
      {
        id: "work",
        model: {
          primary: "anthropic/claude-opus-4-6@anthropic:work-key",   // @profile:name
        },
      },
      {
        id: "personal",
        model: {
          primary: "anthropic/claude-sonnet-4-6@anthropic:personal-key",
        },
      },
    ],
  },
}
```

The `@provider:profile-name` syntax pins a model to a specific auth profile. This lets you:
- Separate billing by agent
- Use different API keys for different rate limits
- Route some agents through subscription OAuth, others through API key

---

## Conditional Tool Allow/Deny Lists

Fine-grained control over which tools each agent can use:

```json5
{
  agents: {
    list: [
      {
        id: "safe",
        description: "Read-only assistant — no file writes or shell commands",
        tools: {
          deny: ["exec", "shell", "fs_write", "fs_delete", "process"],
        },
      },
      {
        id: "coding",
        description: "Full access — coding assistant with shell and git",
        tools: {
          allow: ["exec", "shell", "fs_read", "fs_write", "git", "github"],
          // deny list takes precedence over allow
        },
      },
      {
        id: "research",
        description: "Web research only — no local system access",
        tools: {
          allow: ["web_search", "web_fetch", "fs_read", "message"],
          deny: ["exec", "shell", "fs_write"],
        },
      },
    ],
  },
}
```

---

## Config File Includes (Modular Config)

For large configs, split into logical sections using includes (Community-reported — verify support in your version):

```json5
// ~/.openclaw/openclaw.json
{
  "$include": [
    "~/.openclaw/config.agents.json",
    "~/.openclaw/config.channels.json",
    "~/.openclaw/config.gateway.json",
  ],
}
```

This pattern lets you:
- Version-control agent config separately from channel secrets
- Share agent configs between machines without sharing channel tokens
- Manage large configs in smaller files

> **Unconfirmed**: `$include` directive support — check `openclaw config schema` for current syntax.

---

## Dynamic Model Selection with Aliases

Define model aliases for easy in-chat switching:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-4o-mini"],
      },
      models: {
        "anthropic/claude-opus-4-6":        { alias: "opus" },
        "anthropic/claude-sonnet-4-6":      { alias: "sonnet" },
        "anthropic/claude-haiku-3-5":       { alias: "haiku" },
        "openai/gpt-5.4":                   { alias: "gpt5" },
        "openai/gpt-4o-mini":               { alias: "mini" },
        "groq/llama-3.3-70b-versatile":     { alias: "fast" },
        "ollama/llama3.2":                  { alias: "local" },
      },
    },
  },
}
```

Then in chat:
```
/model opus     → switches to claude-opus-4-6
/model fast     → switches to groq llama (fastest)
/model local    → switches to local Ollama model
```

---

## Workspace Profiles

Run different OpenClaw configurations for different contexts without maintaining multiple config files:

```bash
# Profile-based startup
OPENCLAW_PROFILE=work openclaw gateway --daemon --port 18790
OPENCLAW_PROFILE=personal openclaw gateway --daemon --port 18789
```

```
~/.openclaw/
├── openclaw.json              # default profile
├── openclaw.work.json         # work profile
└── openclaw.personal.json     # personal profile
```

Or use `OPENCLAW_CONFIG_PATH`:
```bash
OPENCLAW_CONFIG_PATH=~/.openclaw/work.json openclaw gateway
```

---

## High-Availability Failover Configuration

For users who want maximum uptime — multiple fallbacks + aggressive retry settings:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: [
          "openai/gpt-5.4",
          "google/gemini-2.5-pro",
          "groq/llama-3.3-70b-versatile",
          "openrouter/meta-llama/llama-3.1-70b-instruct",
          "ollama/llama3.2",          // local last resort — always available
        ],
        failover: {
          onErrors: ["rate_limit", "server_error", "timeout", "context_length"],
          retryDelayMs: 1000,
          maxRetries: 2,              // tries primary 3 times total before failing over
        },
      },
    },
  },
}
```

> **Note**: The `failover` sub-object field names are Community-reported. Check `openclaw config schema lookup agents.defaults.model` for exact supported keys.

---

## Workspace Initialization Template

Create a reusable script to bootstrap new workspaces with standard structure:

```bash
#!/usr/bin/env bash
# init-workspace.sh <workspace-name> <agent-type>
WORKSPACE=~/.openclaw/workspaces/$1

mkdir -p $WORKSPACE/{notes,drafts,tasks,skills}

cat > $WORKSPACE/AGENT.md << EOF
# $1 Agent

## Role
[Describe this agent's purpose]

## Workspace Structure
- /notes/     — persistent notes and knowledge
- /drafts/    — in-progress work
- /tasks/     — task lists and tracking

## Communication Style
- Be concise
- Use markdown for structure
- Ask before taking irreversible actions
EOF

cat > $WORKSPACE/HEARTBEAT.md << EOF
# Heartbeat Tasks

## Placeholder
Add actual tasks here. Delete this placeholder.
EOF

echo "Workspace initialized at $WORKSPACE"
```

---

## Secrets Management Patterns

### Pattern 1: Environment Variables (Recommended)

```bash
# ~/.openclaw/.env (chmod 600)
TELEGRAM_BOT_TOKEN=...
ANTHROPIC_API_KEY=...
```

### Pattern 2: macOS Keychain Integration (Community-reported)

```bash
# Store secret in Keychain
security add-generic-password -a openclaw -s TELEGRAM_BOT_TOKEN -w "your-token"

# Retrieve in a wrapper script
export TELEGRAM_BOT_TOKEN=$(security find-generic-password -a openclaw -s TELEGRAM_BOT_TOKEN -w)
openclaw gateway
```

### Pattern 3: 1Password CLI

```bash
# In a startup wrapper
export TELEGRAM_BOT_TOKEN=$(op read "op://Personal/OpenClaw Telegram/token")
export ANTHROPIC_API_KEY=$(op read "op://Personal/Anthropic API/key")
openclaw gateway
```

---

## Config Validation and Debugging

```bash
# Always validate after editing
openclaw config validate

# See the fully-merged config (shows how defaults + overrides combine)
openclaw config show --merged

# Trace where a specific value comes from
openclaw config trace agents.defaults.model.primary

# Check what config the running gateway is using
openclaw gateway status --config

# Preview what would change with a config set before applying
openclaw config set --dry-run agents.defaults.model.primary "openai/gpt-5.4"
```

---

## Hot-Reload vs Restart

| Change Type | Hot-Reload? | Requires Restart? |
|-------------|-------------|-----------------|
| `heartbeat` interval changes | Yes | No |
| Adding/changing a model | Yes | No |
| Adding a new channel | No | Yes |
| Changing bot tokens | No | Yes |
| Changing gateway port | No | Yes |
| Adding/removing agents | Yes | No |
| Skill changes | Yes | No |
| Plugin install | No | Yes |

```bash
# To apply changes safely
openclaw config validate && openclaw gateway restart
```

---

## Related Topics
- [../03-optimal-setups/software-config.md](../03-optimal-setups/software-config.md) — Core config reference
- [../03-optimal-setups/environment-variables.md](../03-optimal-setups/environment-variables.md) — Full env var reference
- [../03-optimal-setups/cli-reference.md](../03-optimal-setups/cli-reference.md) — CLI command reference
- [../04-security/api-key-management.md](../04-security/api-key-management.md) — API key security
- [hidden-features.md](hidden-features.md) — Other advanced techniques
