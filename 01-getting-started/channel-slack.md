# Slack Channel: Setup and Configuration Guide

**Last Updated**: 2026-04-09 (Cycle 19 — corrected dm.policy→dmPolicy, channelPolicy→groupPolicy, allowedChannels→channels)
**Confidence**: Verified (official docs, Slack app setup) + Community-reported (multi-workspace patterns)
**Sources**:
- https://docs.openclaw.ai/channels/slack
- https://open-claw.bot/docs/channels/slack/
- https://lumadock.com/tutorials/openclaw-slack-integration
- https://gist.github.com/rafaelquintanilha/9ca5ae6173cd0682026754cfefe26d3f
- https://openclaw-ai.com/en/docs/channels/slack/
- https://www.learnclawdbot.org/docs/channels/slack

## Overview

The Slack channel connects OpenClaw to Slack workspaces. The default transport is Socket Mode (WebSocket-based, no inbound HTTP endpoint needed), making it suitable for setups behind firewalls. HTTP Event Subscriptions (webhook mode) is also supported for production deployments. The Slack channel received Socket Mode improvements in v2026.4.8.

---

## Step 1: Create a Slack App

1. Go to [api.slack.com/apps](https://api.slack.com/apps)
2. Click **Create New App** → **From scratch**
3. Name your app (e.g., "OpenClaw") and select your workspace
4. Click **Create App**

---

## Step 2: Configure Bot Permissions

Navigate to **OAuth & Permissions** → **Bot Token Scopes** and add:

| Scope | Purpose |
|-------|---------|
| `app_mentions:read` | Detect when bot is @mentioned |
| `channels:history` | Read messages in public channels |
| `channels:read` | List public channels |
| `chat:write` | Post messages |
| `files:write` | Upload files/attachments |
| `groups:history` | Read messages in private channels |
| `groups:read` | List private channels |
| `im:history` | Read DM messages |
| `im:read` | Read DM metadata |
| `im:write` | Open DM conversations |
| `mpim:history` | Read group DM messages |
| `users:read` | Look up user info for @mentions |

Click **Install to Workspace** → **Allow** → Copy the **Bot Token** (starts with `xoxb-`)

---

## Step 3: Enable Socket Mode and Create App Token

1. Go to **Socket Mode** in the sidebar
2. Toggle **Enable Socket Mode** to On
3. When prompted, name the app token (e.g., "openclaw-socket")
4. Select scope: `connections:write`
5. Click **Generate** → Copy the **App Token** (starts with `xapp-`)

> Socket Mode keeps a persistent WebSocket connection to Slack's servers — no inbound port or public URL required.

---

## Step 4: Subscribe to Bot Events

Navigate to **Event Subscriptions** → Enable Events → Subscribe to Bot Events:

| Event | Purpose |
|-------|---------|
| `app_mention` | Bot responds when @mentioned |
| `message.channels` | Respond in public channels |
| `message.groups` | Respond in private channels |
| `message.im` | Respond to DMs |
| `message.mpim` | Respond in group DMs |

Save Changes.

---

## Step 5: Configure OpenClaw

```json5
{
  channels: {
    slack: {
      enabled: true,
      botToken: "${SLACK_BOT_TOKEN}",     // xoxb-...
      appToken: "${SLACK_APP_TOKEN}",     // xapp-... (required for Socket Mode)
      dmPolicy: "pairing",                // recommended
    },
  },
}
```

### Environment Variables

```bash
export SLACK_BOT_TOKEN="xoxb-your-token"
export SLACK_APP_TOKEN="xapp-your-token"
```

Both tokens are required when using Socket Mode. `SLACK_BOT_TOKEN` and `SLACK_APP_TOKEN` env vars apply to the default account only.

---

## Socket Mode vs HTTP Mode

### Socket Mode (Default)

```json5
{
  channels: {
    slack: {
      // Socket Mode is the default; mode field can be omitted
      botToken: "${SLACK_BOT_TOKEN}",
      appToken: "${SLACK_APP_TOKEN}",
    },
  },
}
```

Advantages:
- No inbound HTTP port required
- Works behind NAT/firewalls
- Simpler TLS setup (no certificate needed)

Limitation: Max 10 concurrent WebSocket connections per app (Slack platform limit).

### HTTP Mode (Event Subscriptions)

```json5
{
  channels: {
    slack: {
      mode: "http",
      botToken: "${SLACK_BOT_TOKEN}",
      signingSecret: "${SLACK_SIGNING_SECRET}",  // from Basic Information in Slack
      port: 3000,
      path: "/slack/events",
    },
  },
}
```

For HTTP mode, configure the Request URL in Slack Event Subscriptions to point to your public endpoint: `https://your-domain.com/slack/events`

---

## DM Policy and Access Control

| Policy | Behavior |
|--------|----------|
| `pairing` | Users need to pair via `/pair` command first |
| `allowlist` | Only specified Slack User IDs can interact |
| `open` | All workspace members can use the bot |
| `disabled` | No DMs or channel interactions |

### Getting Slack User IDs

1. Open Slack → click on a user's profile
2. Click the three dots (More) → Copy member ID
3. Or via Slack API: `https://slack.com/api/users.list?token=YOUR_TOKEN`

---

## Channel-Specific Configuration

```json5
{
  channels: {
    slack: {
      enabled: true,
      botToken: "${SLACK_BOT_TOKEN}",
      appToken: "${SLACK_APP_TOKEN}",
      dmPolicy: "allowlist",
      allowFrom: ["U01234ABCDE"],         // Slack User IDs
      groupPolicy: "allowlist",
      channels: ["C01234ABCDE"],          // Slack Channel IDs
    },
  },
}
```

To get a Channel ID: Right-click a channel → View channel details → Copy Channel ID at the bottom.

---

## Running Multiple Agents as Slack Teammates

Community pattern for deploying specialized agents each appearing as a different Slack bot user:

```
Slack Workspace
├── @coder-bot    → OpenClaw "coder" agent
├── @researcher   → OpenClaw "researcher" agent
└── @scheduler    → OpenClaw "scheduler" agent
```

Each bot requires:
- A separate Slack App with its own `botToken` and `appToken`
- A separate OpenClaw agent in config

```json5
{
  channels: {
    slack: {
      accounts: {
        coder: {
          botToken: "${SLACK_CODER_BOT_TOKEN}",
          appToken: "${SLACK_CODER_APP_TOKEN}",
        },
        researcher: {
          botToken: "${SLACK_RESEARCHER_BOT_TOKEN}",
          appToken: "${SLACK_RESEARCHER_APP_TOKEN}",
        },
      },
    },
  },
  agents: {
    routing: [
      { channel: "slack", account: "coder",      agent: "coder" },
      { channel: "slack", account: "researcher", agent: "researcher" },
    ],
  },
}
```

---

## Slash Commands (Optional)

Register slash commands in your Slack App:
1. Navigate to **Slash Commands** → **Create New Command**
2. Command: `/ask` (or any name)
3. Request URL: `https://your-domain.com/slack/slash` (HTTP mode only — not available in Socket Mode)

For Socket Mode, use @mentions or message the bot directly instead of slash commands.

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| Bot not responding | Missing `message.*` event subscriptions | Add events in Slack App settings |
| Socket Mode connection fails | Wrong `appToken` or scope | Verify `xapp-` token has `connections:write` |
| "not_allowed_token_type" error | Using `botToken` where `appToken` is needed | Ensure both tokens are correct and properly scoped |
| Bot ignores DMs | `dmPolicy: "allowlist"` with no IDs | Add your Slack User ID to `allowFrom` |
| Bot responds to @mentions but not in channels | Missing `message.channels` event subscription | Add to Slack App → Event Subscriptions |
| Max 10 connections error | Slack platform limit for Socket Mode | Use HTTP mode or reduce simultaneous connections |
| Messages not delivered | Rate limiting from Slack | Add exponential backoff; avoid burst messaging |

---

## Related Topics
- [channel-configuration.md](channel-configuration.md) — Overview of all channels
- [channel-discord.md](channel-discord.md) — Discord channel guide
- [channel-telegram.md](channel-telegram.md) — Telegram channel guide
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and allowlist details
- [../06-models/multi-agent-patterns.md](../06-models/multi-agent-patterns.md) — Multi-agent routing
