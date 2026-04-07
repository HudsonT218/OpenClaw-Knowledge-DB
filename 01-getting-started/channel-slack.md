# Slack Channel

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/slack.md
- https://docs.openclaw.ai/concepts/streaming.md

---

## Overview

Slack requires creating a Slack App with two tokens: a **bot token** (`xoxb-`) and an **app-level token** (`xapp-`). OpenClaw uses Socket Mode (no public endpoint needed), supports slash commands, interactive components, DMs, and preview streaming.

---

## Quick Setup

### 1. Create a Slack App

1. Go to [api.slack.com/apps](https://api.slack.com/apps) → **Create New App** → **From Scratch**
2. Name it and select your workspace

### 2. Enable Socket Mode

1. Under **Settings → Socket Mode**: toggle **Enable Socket Mode**
2. Create an app-level token with scope `connections:write`
3. Copy the `xapp-...` token

### 3. Set Required Scopes

Under **OAuth & Permissions → Bot Token Scopes**, add:
- `chat:write` — post messages
- `im:read` / `im:write` / `im:history` — DMs
- `channels:read` / `channels:history` — public channels
- `groups:read` / `groups:history` — private channels
- `reactions:write` — emoji reactions
- `files:write` — file uploads

### 4. Install to Workspace

Under **OAuth & Permissions**: click **Install to Workspace** and copy the `xoxb-...` bot token.

### 5. Subscribe to Events

Under **Event Subscriptions → Subscribe to bot events**:
- `message.im` — DMs
- `message.channels` — public channels
- `message.groups` — private channels
- `app_mention` — @mentions

### 6. Configure OpenClaw

```json5
{
  channels: {
    slack: {
      enabled: true,
      botToken: "xoxb-...",
      appToken: "xapp-...",
    },
  },
}
```

Start the gateway: `openclaw gateway run`

---

## Minimal Config

```json5
{
  channels: {
    slack: {
      enabled: true,
      botToken: "${SLACK_BOT_TOKEN}",
      appToken: "${SLACK_APP_TOKEN}",
      dm: {
        enabled: true,
        allowFrom: ["U123ABC456"],    // your Slack user ID
      },
    },
  },
}
```

---

## Channel Access Control

Restrict to specific channels and require @mention:

```json5
{
  channels: {
    slack: {
      enabled: true,
      botToken: "${SLACK_BOT_TOKEN}",
      appToken: "${SLACK_APP_TOKEN}",
      channels: {
        "#engineering": { allow: true, requireMention: true },
        "#general": { allow: true, requireMention: true },
        "#bot-playground": { allow: true, requireMention: false },
      },
      dm: {
        enabled: true,
        dmPolicy: "allowlist",
        allowFrom: ["U123ABC456"],
      },
    },
  },
}
```

> To get a Slack channel ID: right-click the channel name → **Copy link** — the ID is the last segment (`C1234567890`).

---

## Slash Commands

OpenClaw can expose a custom slash command in Slack. Under **Slash Commands** in your Slack App settings:

1. Create a new command (e.g. `/ask`)
2. Set the **Request URL** to your gateway's slash command endpoint
3. Configure in OpenClaw:

```json5
{
  channels: {
    slack: {
      slashCommand: {
        enabled: true,
        name: "openclaw",         // command name without /
        sessionPrefix: "slack:slash",
        ephemeral: true,          // reply visible only to sender
      },
    },
  },
}
```

Slash command sessions are isolated from DM sessions by default (via `sessionPrefix`).

---

## Preview Streaming

Slack supports preview streaming — OpenClaw posts a placeholder and edits it as the response generates:

```json5
{
  channels: {
    slack: {
      blockStreaming: true,
    },
  },
}
```

Slack uses `mrkdwn` formatting (not standard Markdown) — see [Markdown Formatting](../03-optimal-setups/markdown-formatting.md) for how OpenClaw converts output.

---

## Multi-Workspace Setup

Connect one gateway to multiple Slack workspaces:

```json5
{
  channels: {
    slack: {
      accounts: [
        {
          id: "work-slack",
          botToken: "xoxb-work-...",
          appToken: "xapp-work-...",
        },
        {
          id: "community-slack",
          botToken: "xoxb-community-...",
          appToken: "xapp-community-...",
        },
      ],
    },
  },
  agents: {
    routing: [
      { channel: "slack", account: "work-slack", agentId: "work" },
      { channel: "slack", account: "community-slack", agentId: "main" },
    ],
  },
}
```

---

## Session Isolation

When multiple users DM the bot, isolate their context:

```json5
{
  session: { dmScope: "per-channel-peer" },
}
```

---

## Enterprise Grid

For Slack Enterprise Grid, each workspace requires its own bot token. The app-level token covers the whole org.

Additional scope required: `admin.teams:read` may be needed depending on your org's policies.

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `SLACK_BOT_TOKEN` | Bot OAuth token (`xoxb-...`) |
| `SLACK_APP_TOKEN` | App-level token for Socket Mode (`xapp-...`) |

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| `invalid_auth` on startup | Bot token is wrong or expired — reinstall the app to workspace |
| App connects but never responds in channels | Verify the channel name matches exactly (including `#`) and `allow: true` is set |
| DMs not working | Add `im:read`, `im:write`, `im:history` scopes and reinstall |
| Bot doesn't see messages | Missing `message.channels` or `message.groups` event subscription |
| Slash command 404 | Verify gateway is accessible at the URL configured in Slack App settings |
| Reactions fail | Add `reactions:write` scope and reinstall |
| Preview streaming shows blank then jumps | This is Slack's edit rate-limiting — normal behavior |

---

## Related Documents

- [Channel Configuration](channel-configuration.md)
- [Channel Routing](channel-routing.md)
- [Streaming Guide](../03-optimal-setups/streaming-guide.md)
- [Markdown Formatting](../03-optimal-setups/markdown-formatting.md)
- [Access Control](../04-security/access-control.md)
