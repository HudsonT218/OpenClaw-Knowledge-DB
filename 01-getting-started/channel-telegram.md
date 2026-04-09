# Telegram Channel: Setup and Configuration Guide

**Last Updated**: 2026-04-09 (Cycle 19 — corrected token→botToken, dm.policy→dmPolicy)
**Confidence**: Verified (official docs, BotFather steps) + Community-reported (advanced patterns)
**Sources**:
- https://docs.openclaw.ai/channels/telegram
- https://open-claw.bot/docs/channels/telegram/
- https://clawtrust.ai/blog/openclaw-telegram-bot-setup
- https://www.c-sharpcorner.com/article/the-complete-guide-to-integrating-telegram-with-openclaw-2026-the-steps-most/
- https://skywork.ai/skypage/en/openclaw-telegram-bot-configuration/2037016917629997056
- https://www.aifreeapi.com/en/posts/openclaw-telegram-setup

## Overview

The Telegram channel is one of the most popular OpenClaw channels, widely used as a primary personal assistant interface. It supports long-polling (default), webhook mode, group chats, multi-account configurations, media handling, and per-account policy inheritance. The telegram channel received fixes and improvements in v2026.4.8.

---

## Step 1: Create a Bot with BotFather

1. Open Telegram and search for `@BotFather`
2. Start a chat and send `/newbot`
3. Follow the prompts: choose a display name, then a unique username (must end in `bot`)
4. BotFather replies with your bot token: `123456789:ABCdef...`
5. Save this token — it is your `TELEGRAM_BOT_TOKEN`

### Recommended BotFather Settings

After creation, configure these for best experience:

```
/setprivacy → Disable  (allow bot to read all group messages)
/setjoingroups → Disable  (prevent random users from adding bot to groups)
/setdescription → Set a description for the /help command
```

---

## Step 2: Get Your Telegram User ID

You need your numeric Telegram User ID for the allowlist:

1. Message `@userinfobot` on Telegram
2. It replies with your numeric ID (e.g., `123456789`)

---

## Step 3: Configure OpenClaw

### Minimal Configuration (Long Polling)

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "${TELEGRAM_BOT_TOKEN}",
      dmPolicy: "pairing",           // recommended — explicit approval required
    },
  },
}
```

### Recommended Production Configuration

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "${TELEGRAM_BOT_TOKEN}",
      dmPolicy: "allowlist",
      allowFrom: [123456789],        // your numeric Telegram User ID
      groupPolicy: "allowlist",
      groups: {
        "*": { requireMention: true },   // require @mention in all groups
      },
      streaming: true,               // stream partial responses for faster UX
      mediaMaxMb: 10,                // cap inbound media size (default 5)
    },
  },
}
```

---

## Step 4: Pair and Test

```bash
# Restart gateway after config change
openclaw gateway restart

# DM your bot on Telegram:
/pair
# → Bot sends an 8-character pairing code
# → Enter it in Control UI → Nodes → Pair

# Verify it's working:
/status
```

---

## DM Policy Options

| Policy | Behavior | Recommendation |
|--------|----------|----------------|
| `pairing` | First-time users need pairing approval | Personal bot — initial setup |
| `allowlist` | Only numeric IDs in `allowFrom` can DM | Personal bot — post-setup, most secure |
| `open` | Anyone who knows the bot username can use it | Not recommended — security risk |
| `disabled` | No DMs accepted | Group-only bots |

> **Security note (v2026.2.25+)**: Group sender auth does NOT inherit DM pairing-store approvals. If you allowlist users for DMs, they must also be allowlisted separately for group access.

---

## Polling vs Webhook Mode

### Default: Long Polling

Long polling is the default. The bot polls the Telegram API every few seconds for new messages. No inbound port required — works behind NAT/firewalls.

```json5
{
  channels: {
    telegram: {
      // Long polling is the default; no extra config needed
    },
  },
}
```

### Webhook Mode

For lower latency and reduced API calls. Requires a publicly accessible HTTPS endpoint:

```json5
{
  channels: {
    telegram: {
      webhookUrl: "https://your-domain.com/openclaw/webhook/telegram",
      webhookPath: "/openclaw/webhook/telegram",   // local path to listen on
      webhookHost: "0.0.0.0",
      webhookPort: 8787,                           // local listener port
      webhookSecret: "${TELEGRAM_WEBHOOK_SECRET}", // optional but recommended
    },
  },
}
```

If your public endpoint differs from the local listener (e.g., behind Nginx or Cloudflare Tunnel), configure a reverse proxy to forward `https://your-domain.com/openclaw/webhook/telegram` to `http://localhost:8787`.

---

## Multi-Account Configuration

OpenClaw supports multiple Telegram bot accounts, useful for separate personal/work identities:

```json5
{
  channels: {
    telegram: {
      enabled: true,
      defaultAccount: "personal",        // explicit default (otherwise first normalized ID)
      accounts: {
        personal: {
          botToken: "${TELEGRAM_PERSONAL_TOKEN}",
          dmPolicy: "allowlist",
          allowFrom: [123456789],
        },
        work: {
          botToken: "${TELEGRAM_WORK_TOKEN}",
          dmPolicy: "allowlist",
          allowFrom: [123456789, 987654321],  // you + assistant
        },
      },
    },
  },
}
```

**Inheritance rules**:
- Named accounts inherit top-level `allowFrom` and `groupAllowFrom` when account-level values are unset
- Named accounts do **NOT** inherit `channels.telegram.accounts.default.allowFrom`
- `TELEGRAM_BOT_TOKEN` env var only applies to the default (unnamed) account

---

## Group Chat Configuration

### Getting a Group Chat ID

1. Add `@userinfobot` to your group
2. It will post the group's chat ID (a negative number like `-100123456789`)
3. Remove `@userinfobot` after getting the ID

### Group Chat Config

```json5
{
  channels: {
    telegram: {
      groupPolicy: "allowlist",
      groups: {
        "-100123456789": {              // Telegram group chat ID (negative number, as string key)
          allowFrom: [123456789],       // only this user can trigger the bot in the group
          requireMention: true,
        },
      },
    },
  },
}
```

### Bot Mention Requirement in Groups

In group chats, the bot only responds when explicitly @mentioned or when replying to a bot message. This prevents the bot from responding to all group messages.

---

## Media Handling

| Config Key | Default | Description |
|-----------|---------|-------------|
| `mediaMaxMb` | 5 | Max inbound media file size in MB |
| `timeoutSeconds` | (system default) | Override Telegram API client timeout |

Supported media types: photos, documents, voice messages, video, audio. Voice messages are transcribed if a speech-to-text model/skill is configured.

---

## Stream Mode

`streamMode: "partial"` enables progressive response streaming:
- Agent sends partial messages as it generates, rather than waiting for the full response
- Better UX for long responses
- Optional — disable if messages appear garbled or split unexpectedly

---

## Advanced: Agent Routing by Account

Route different Telegram accounts to different agents:

```json5
{
  agents: {
    routing: [
      {
        channel: "telegram",
        account: "work",
        agent: "work",
      },
      {
        channel: "telegram",
        account: "personal",
        agent: "personal",
      },
    ],
  },
}
```

---

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| Bot not responding to DMs | Token invalid or bot not started | Check token in BotFather, restart gateway |
| Bot responds to your DMs but ignores others | Policy is `allowlist` with only your ID | Intended behavior or add IDs to allowFrom |
| Bot responds in DMs but not group | Group not in `groups[]` allowlist | Add group chat ID to config |
| "Unauthorized" error in logs | Bot token wrong or revoked | Regenerate token in BotFather |
| Long messages cut off | Telegram 4096-char limit | Use `streamMode: "partial"` to split across messages |
| Webhook not receiving messages | HTTPS cert issue or wrong URL | Check cert validity, verify URL with Telegram API |
| Media files not processed | File exceeds `mediaMaxMb` | Increase `mediaMaxMb` or compress before sending |

---

## Related Topics
- [channel-configuration.md](channel-configuration.md) — All 20+ channel overview
- [channel-discord.md](channel-discord.md) — Discord channel guide
- [channel-slack.md](channel-slack.md) — Slack channel guide
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and allowlist details
- [../03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — Alerting via Telegram
