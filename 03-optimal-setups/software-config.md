# Optimal Software Configuration

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/concepts/multi-agent

## Overview

This page contains battle-tested configuration patterns for common OpenClaw setups.

## Single-User Personal Assistant (Most Common)

The standard setup for one person using OpenClaw as a personal AI assistant:

```json5
// ~/.openclaw/openclaw.json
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
      heartbeat: {
        every: "2h",
        quiet: "22:00-07:00",
      },
      imageMaxDimensionPx: 1000,
    },
  },
  channels: {
    telegram: {
      enabled: true,
      botToken: "YOUR_TELEGRAM_BOT_TOKEN",
      dmPolicy: "pairing",
    },
  },
  gateway: {
    port: 18789,
  },
}
```

## Power User Setup (Multi-Channel + Fallbacks)

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: [
          "anthropic/claude-sonnet-4-6",
          "openai/gpt-5.4",
          "groq/llama-3.3-70b-versatile",
        ],
      },
      heartbeat: {
        every: "1h",
        quiet: "23:00-06:00",
      },
    },
  },
  channels: {
    telegram: {
      enabled: true,
      botToken: "YOUR_BOT_TOKEN",
      dmPolicy: "pairing",
    },
    discord: {
      enabled: true,
      botToken: "YOUR_DISCORD_BOT_TOKEN",
      dmPolicy: "pairing",
      requireMention: true,
    },
    whatsapp: {
      enabled: true,
      dmPolicy: "pairing",
    },
  },
  gateway: {
    port: 18789,
    controlUi: {
      enabled: true,
    },
  },
}
```

## Multi-Agent Setup (Work + Personal)

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-sonnet-4-6" },
    },
    list: [
      {
        id: "work",
        workspace: "~/.openclaw/workspace-work",
        model: { primary: "anthropic/claude-opus-4-6" },
        skills: ["github", "calendar", "email", "tasks"],
        bindings: [{ channel: "telegram", account: "work-bot" }],
        heartbeat: { every: "1h", quiet: "20:00-08:00" },
      },
      {
        id: "personal",
        workspace: "~/.openclaw/workspace-personal",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        skills: ["obsidian", "home-assistant", "web-research"],
        bindings: [{ channel: "whatsapp" }],
        heartbeat: { every: "2h", quiet: "23:00-07:00" },
      },
      {
        id: "coding",
        workspace: "~/.openclaw/workspace-coding",
        model: {
          primary: "openai/codex",
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
        skills: ["github", "git"],
        bindings: [{ channel: "discord", account: "coding-bot" }],
      },
    ],
  },
  channels: {
    telegram: {
      accounts: [
        { id: "work-bot", botToken: "WORK_BOT_TOKEN" },
      ],
    },
    discord: {
      accounts: [
        { id: "coding-bot", botToken: "DISCORD_BOT_TOKEN" },
      ],
    },
    whatsapp: { dmPolicy: "pairing" },
  },
}
```

## Privacy-First Setup (Local Models)

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      model: {
        primary: "ollama/llama3.2",
        fallbacks: [
          "ollama/mistral",
          "anthropic/claude-sonnet-4-6",  // cloud fallback only
        ],
      },
    },
  },
  channels: {
    telegram: {
      enabled: true,
      botToken: "YOUR_BOT_TOKEN",
      dmPolicy: "pairing",
      allowFrom: ["tg:YOUR_USER_ID"],  // allowlist only you
    },
  },
}
```

## Configuration Validation

Always validate after editing:

```bash
openclaw doctor           # check for issues
openclaw gateway restart  # apply changes
openclaw status           # verify everything is up
```

## Related Topics
- [environment-variables.md](environment-variables.md) — Env var overrides
- [performance-tuning.md](performance-tuning.md) — Performance tips
- [hardware-recommendations.md](hardware-recommendations.md) — Hardware guide
- [../01-getting-started/initial-setup.md](../01-getting-started/initial-setup.md) — Setup walkthrough
