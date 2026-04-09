# Channel Configuration Reference

**Last Updated**: 2026-04-09 (Cycle 19 — corrected Discord/Telegram token fields, guilds keyed-object format, multi-account object format)
**Confidence**: Verified (channel list, pairing system) + Community-reported (platform-specific tips)
**Sources**:
- https://docs.openclaw.ai/channels/pairing
- https://docs.openclaw.ai/gateway/configuration
- https://github.com/openclaw/openclaw (README — channel list)
- https://docs.openclaw.ai/concepts/multi-agent

## Overview

OpenClaw connects to 20+ messaging platforms via channel integrations. Each channel can be configured independently with its own DM policy, group access rules, account bindings, and agent routing. This document is the reference for configuring each major platform.

---

## Supported Channels (Full List)

| Channel | Type | Notes |
|---------|------|-------|
| WhatsApp | Mobile messaging | Popular entry point |
| Telegram | Mobile messaging | Best pairing UX (native `/pair` command) |
| Signal | Mobile messaging | End-to-end encrypted |
| iMessage | Apple ecosystem | macOS only; see `windows-setup.md` for workarounds |
| Discord | Gaming / community | `requireMention: true` recommended for servers |
| Slack | Workplace | Workspace bot setup; OAuth required |
| SMS | Mobile messaging | Via SMS gateway integration |
| Apple Watch | Wearable | Short messages; voice input |
| Android Widget | Mobile | Home screen widget |
| Snapchat | Social | Community use case; setup varies |
| Twitter/X DMs | Social | Via Twitter API |
| LinkedIn | Professional | Via LinkedIn messaging API |
| Messenger | Social | Facebook Messenger |
| Instagram | Social | Via Instagram messaging |
| Microsoft Teams | Workplace | Bot framework integration |
| Twilio | Voice/SMS | Developer-grade SMS/voice |
| Web UI | Browser | Built-in Control UI at localhost:18789 |
| Webhook | Programmatic | Custom HTTP endpoint for automation |

---

## Universal Channel Config Pattern

All channels share this base config structure:

```json5
{
  channels: {
    <channel-name>: {
      accounts: [
        {
          id: "my-account-id",  // your internal label
          // provider-specific auth fields
        },
      ],
      dmPolicy: "pairing",      // "pairing" | "open" | "allowlist"
      groups: {
        allowFrom: [],           // list of group/channel IDs to accept
        requireMention: true,   // must be @mentioned in groups
      },
    },
  },
}
```

---

## Telegram

Telegram has the best native pairing UX and is the recommended first channel.

### Setup

1. Create a bot via [@BotFather](https://t.me/BotFather) → get bot token
2. Add token to config:

```json5
{
  channels: {
    telegram: {
      botToken: "123456789:AAF...",  // from BotFather
      dmPolicy: "pairing",
    },
  },
}
```

3. Start the gateway: `openclaw gateway start`
4. Open your bot in Telegram, send `/start`
5. Send `/pair` to get the pairing code

### Telegram-Specific Commands

| Command | Effect |
|---------|--------|
| `/pair` | Sends bootstrap code for device pairing |
| `/pair pending` | Review pending pairing requests |
| `/start` | Initialize the bot conversation |
| `/new` | Start a new session |
| `/model <model>` | Set model for current session |
| `/status` | Show agent and session status |

### Group Chat Setup

```json5
{
  channels: {
    telegram: {
      groups: {
        allowFrom: ["telegram:group:-100123456789"],  // specific group IDs
        requireMention: true,                         // must @mention the bot
      },
    },
  },
}
```

To get a Telegram group ID: Forward a message from the group to [@userinfobot](https://t.me/userinfobot).

---

## WhatsApp

WhatsApp is the most-used channel globally based on community testimonials.

### Setup

WhatsApp integration typically uses the WhatsApp Business API or a WhatsApp gateway service. Follow the in-app onboarding wizard:

```bash
openclaw onboard
# Select WhatsApp from the channel list
# Follow QR code scan or API key entry
```

### Config

```json5
{
  channels: {
    whatsapp: {
      accounts: [
        {
          id: "personal-whatsapp",
          // Auth handled via onboarding wizard or WhatsApp Business API credentials
        },
      ],
      dmPolicy: "pairing",  // Required — never use "open" on WhatsApp
      groups: {
        requireMention: true,
      },
    },
  },
}
```

### Pairing on WhatsApp

After onboarding, pair your personal number:
1. Message the bot: `!pair` or the configured pair command
2. Follow the on-screen instructions to accept the pairing request

---

## Discord

Discord is popular for teams and communities. Use `requireMention: true` in servers to avoid triggering on every message.

### Setup

1. Create a Discord application at https://discord.com/developers/applications
2. Create a bot user, copy the bot token
3. Invite the bot to your server with appropriate permissions (Send Messages, Read Messages, Add Reactions)

```json5
{
  channels: {
    discord: {
      token: "${DISCORD_BOT_TOKEN}",
      dmPolicy: "pairing",
      groupPolicy: "allowlist",
      guilds: {
        "1234567890": {              // Guild (server) ID as key
          channels: {
            "CHANNEL_ID": { allow: true, requireMention: true },
          },
        },
      },
    },
  },
}
```

### Discord-Specific Notes

- DMs to the bot bypass `requireMention` — still governed by `dmPolicy`
- Use specific `allowFrom` channel IDs rather than allowing the entire server
- Bot token format in config: `"Bot <token>"` (with `Bot ` prefix)
- The community notably uses Discord as a "co-pilot" that builds features on command (@jonahships_ testimonial)

---

## Slack

Slack requires creating a Slack App and using OAuth for workspace authentication.

### Setup

1. Create a Slack App at https://api.slack.com/apps
2. Enable Socket Mode or configure Event Subscriptions
3. Add required scopes: `chat:write`, `im:read`, `channels:read`
4. Install to workspace and get bot token

```json5
{
  channels: {
    slack: {
      accounts: [
        {
          id: "work-slack",
          botToken: "xoxb-...",    // bot user OAuth token
          appToken: "xapp-...",   // app-level token (if using Socket Mode)
        },
      ],
      dmPolicy: "pairing",
      groups: {
        allowFrom: [
          "slack:channel:C1234567890",  // specific Slack channel IDs
        ],
        requireMention: true,
      },
    },
  },
}
```

### Slack-Specific Notes

- Socket Mode is recommended over HTTP webhooks (no public endpoint needed)
- To get a Slack channel ID: right-click the channel name → Copy link → extract the ID from the URL
- Enterprise Slack may require additional app approval

---

## iMessage

iMessage works on macOS only via AppleScript and requires macOS 12+.

```json5
{
  channels: {
    imessage: {
      accounts: [
        {
          id: "imessage-personal",
          // No token needed — uses local macOS Messages app
        },
      ],
      dmPolicy: "pairing",
    },
  },
}
```

### iMessage Limitations

- macOS only — no cross-platform support
- Requires the Messages app to be open and the machine to be running
- Works best with macOS daemon setup (`openclaw onboard --install-daemon`)
- If the machine sleeps, iMessage messages queue and deliver when it wakes

For Windows users who need iMessage: use an iPhone + Telegram/WhatsApp as the primary channel instead. See `windows-setup.md`.

---

## Signal

Signal uses the Signal Protocol; OpenClaw connects via the Signal CLI or a Signal gateway service.

```json5
{
  channels: {
    signal: {
      accounts: [
        {
          id: "signal-personal",
          phoneNumber: "+15555551234",  // your Signal number
          // Further auth via onboarding wizard
        },
      ],
      dmPolicy: "pairing",
    },
  },
}
```

### Signal Setup Notes

- Signal requires linking as a "companion device" to your phone
- The linking QR code is shown during `openclaw onboard`
- Signal has strict rate limits — avoid very high-frequency heartbeat on Signal channels

---

## Webhook Channel

The webhook channel lets you POST messages to OpenClaw programmatically. Useful for automation, CI/CD integrations, and external triggers.

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "automation-webhook",
          path: "/webhooks/automation",      // URL path to listen on
          secret: "your-webhook-secret",     // for signature validation
          agent: "automation-agent",         // route to specific agent
        },
      ],
      dmPolicy: "open",  // webhook — no pairing needed (protected by secret)
    },
  },
}
```

### Sending a Message via Webhook

```bash
# POST a message to the webhook
curl -X POST https://your-gateway.com/webhooks/automation \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-webhook-secret" \
  -d '{"message": "Run the daily report"}'
```

---

## Multi-Account Channel Setup

You can connect multiple accounts for the same channel (e.g., a personal and a work Telegram bot):

```json5
{
  channels: {
    telegram: {
      accounts: {
        "personal-bot": { botToken: "${TELEGRAM_PERSONAL_TOKEN}" },
        "work-bot":     { botToken: "${TELEGRAM_WORK_TOKEN}" },
      },
    },
  },
  agents: {
    routing: [
      { channel: "telegram", account: "work-bot", agent: "work" },
      { channel: "telegram", account: "personal-bot", agent: "personal" },
    ],
  },
}
```

---

## dmPolicy Reference

| Policy | Behavior | Use When |
|--------|----------|----------|
| `pairing` | Only paired users can interact | Personal use (recommended default) |
| `allowlist` | Only users in `allowFrom` list | Known, pre-approved contacts only |
| `open` | Anyone can interact | Development/testing only — never in production |

---

## Channel Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Bot not responding on Telegram | Bot token invalid or gateway not running | Check `openclaw status`; verify token |
| Discord bot not triggering | `requireMention: true` + forgot to @mention | Mention the bot or disable `requireMention` |
| iMessage not receiving | Messages app not running | Ensure Messages.app is open; check daemon |
| Webhook 401 error | Missing or wrong `X-Webhook-Secret` header | Include the secret header in POST requests |
| Pairing code expired | Code is > 1 hour old | Generate a new code via `/pair` |
| Wrong agent receiving messages | Missing routing rules | Add `agents.routing` entries |

---

## Related Topics
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing codes and DM policies
- [../06-models/multi-agent-patterns.md](../06-models/multi-agent-patterns.md) — Routing to agents
- [../01-getting-started/initial-setup.md](../01-getting-started/initial-setup.md) — First-run setup
- [../01-getting-started/windows-setup.md](../01-getting-started/windows-setup.md) — iMessage alternatives on Windows
