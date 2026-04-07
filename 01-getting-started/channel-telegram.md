# Telegram Channel

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/telegram.md
- https://docs.openclaw.ai/concepts/streaming.md

---

## Overview

Telegram is the **recommended first channel** for OpenClaw. It has the best native pairing UX (built-in `/pair` command), native bot commands, preview streaming, voice note transcription, and is available on all platforms.

---

## Quick Setup

1. Create a bot via [@BotFather](https://t.me/BotFather):
   - Send `/newbot`
   - Choose a name and username
   - Copy the **bot token**

2. Configure OpenClaw:

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "123456789:AAF...",
    },
  },
}
```

3. Start the gateway: `openclaw gateway run`
4. Open your bot in Telegram and send `/start`
5. Send `/pair` to get the pairing code

---

## Minimal Config

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "${TELEGRAM_BOT_TOKEN}",
      allowFrom: ["123456789"],     // your Telegram user ID
    },
  },
}
```

---

## Pairing Flow

Telegram has the smoothest pairing experience of any channel:

1. DM the bot and send `/pair`
2. The gateway returns a short pairing code
3. Enter the code in the Control UI or via CLI: `openclaw pair accept <code>`

Once paired, you can send any message and the bot responds using your personal session.

> To find your Telegram user ID: forward a message from your account to [@userinfobot](https://t.me/userinfobot).

---

## Group Chat Setup

Restrict the bot to specific groups and require @mention:

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "${TELEGRAM_BOT_TOKEN}",
      allowFrom: ["YOUR_USER_ID"],
      groups: {
        "telegram:group:-100123456789": {
          allow: true,
          requireMention: true,
        },
      },
    },
  },
}
```

To get a Telegram group ID: Forward a message from the group to [@userinfobot](https://t.me/userinfobot).

### Open Group (anyone can use the bot)

```json5
{
  channels: {
    telegram: {
      groupPolicy: "open",
      groups: {
        "*": {
          requireMention: false,
          allowFrom: ["*"],
        },
      },
    },
  },
}
```

> **Security note**: Open groups allow anyone to trigger the bot. Restrict tools for public groups — see [Sandbox and Tool Policy](../04-security/sandbox-tool-policy-elevated.md).

---

## Native Slash Commands

These Telegram commands work with OpenClaw by default:

| Command | Effect |
|---------|--------|
| `/start` | Initialize the bot conversation |
| `/pair` | Send pairing code for device pairing |
| `/pair pending` | Review pending pairing requests |
| `/new` | Start a fresh session (clears context) |
| `/reset` | Alias for `/new` |
| `/model <model>` | Switch model for current session (e.g. `/model opus`) |
| `/status` | Show agent and session status |
| `/compact` | Manually trigger context compaction |
| `/help` | List available commands |

Register these with BotFather via `/setcommands` so Telegram shows an autocomplete menu.

---

## Preview Streaming

Telegram supports live-update preview streaming natively:

```json5
{
  channels: {
    telegram: {
      blockStreaming: true,         // Telegram has blockStreaming on by default
    },
  },
}
```

> Unlike other channels, **Telegram enables block streaming by default**. Responses appear immediately and update as the model writes. Disable with `blockStreaming: false` if you prefer final-only delivery.

---

## Voice Notes

OpenClaw auto-transcribes Telegram voice notes using the configured audio provider:

```json5
{
  agents: {
    defaults: {
      audio: {
        provider: "openai",           // openai | deepgram | mistral | cli
        model: "whisper-1",
      },
    },
  },
}
```

Voice notes in groups require the sender to be in the `allowFrom` list first (pre-flight check before transcription).

See [Audio / Voice Notes](audio-voice-notes.md) for full provider config.

---

## Multi-Account Setup

Run two Telegram bots from one gateway:

```json5
{
  channels: {
    telegram: {
      accounts: [
        { id: "personal-bot", botToken: "TOKEN_1" },
        { id: "work-bot", botToken: "TOKEN_2" },
      ],
    },
  },
  agents: {
    list: [
      { id: "main", default: true },
      { id: "work", workspace: "~/.openclaw/workspace-work" },
    ],
    routing: [
      { channel: "telegram", account: "personal-bot", agentId: "main" },
      { channel: "telegram", account: "work-bot", agentId: "work" },
    ],
  },
}
```

---

## Sending Files

OpenClaw can send files, images, audio, and documents through Telegram:
- Images are sent as photos or documents depending on size/format
- Audio is sent as voice notes or audio files
- PDFs and other documents attach inline

No extra configuration is needed — the `message` tool handles attachments automatically.

---

## Session Isolation (per user)

When multiple users DM the same bot, isolate contexts:

```json5
{
  session: { dmScope: "per-channel-peer" },
  channels: {
    telegram: {
      enabled: true,
      botToken: "${TELEGRAM_BOT_TOKEN}",
      dmPolicy: "allowlist",
      allowFrom: ["USER_1_ID", "USER_2_ID"],
    },
  },
}
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `TELEGRAM_BOT_TOKEN` | Bot token from BotFather |

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Bot created but not responding | Verify gateway is running (`openclaw status`); check token |
| `/pair` returns no code | Verify sender is in `allowFrom` list, or set `dmPolicy: "open"` for testing |
| Bot not responding in groups | Add group ID to `groups` config with `allow: true` |
| Voice notes not transcribed | Configure `audio.provider` in agent defaults |
| Bot responds to every message (unwanted) | Set `requireMention: true` in the group config |
| Messages delayed | Telegram has polling by default — response latency is normal (1–3 seconds) |

---

## Related Documents

- [Channel Configuration](channel-configuration.md)
- [Channel Routing](channel-routing.md)
- [Audio / Voice Notes](audio-voice-notes.md)
- [Streaming Guide](../03-optimal-setups/streaming-guide.md)
- [Access Control](../04-security/access-control.md)
- [Talk Mode](talk-mode.md)
