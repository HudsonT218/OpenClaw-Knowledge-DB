# Group Messages

**Last Updated**: 2026-04-07 (Session 30)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/group-messages.md

## Overview

OpenClaw can participate in group conversations on channels that support it (WhatsApp, Telegram, Discord, etc.). Group behavior is controlled by the **activation mode**, **session isolation**, and **group policy** settings.

---

## Activation Modes

| Mode | Behavior |
|------|---------|
| `mention` (default) | Agent only responds when directly @-mentioned or when its name/number matches a mention pattern |
| `always` | Agent responds to every message; returns `NO_REPLY` when it cannot add value |

### Configuring Activation Mode

Define mention patterns via regex in `openclaw.json`:

```json5
{
  channels: {
    whatsapp: {
      groups: {
        activation: "mention",
        mentionPatterns: ["@?openclaw", "\\+?15555550123"]
      }
    }
  }
}
```

### Toggle at Runtime (Owner-Only)

```
/activation mention    → switch to mention-only mode
/activation always     → respond to every message
/status                → display current activation mode
```

These commands require the sender to be on the owner allowlist.

---

## Session Isolation

Group sessions use dedicated session keys separate from DM sessions:

```
agent:<agentId>:whatsapp:group:<jid>
agent:<agentId>:telegram:group:<chatId>
```

This means:
- Group conversations have their own context window and history
- A group cannot read your private DM session history
- Heartbeats are **not** sent to group threads

---

## Context Formatting

When the agent receives group messages, OpenClaw structures the context so the agent understands:

- **Unresponded messages** (prior group messages the agent didn't reply to): presented with a context header
- **Triggering message** (the one that prompted the response): presented under a separate marker
- **Sender metadata**: each message batch ends with sender information so the agent knows who it's talking to

---

## Group Policy

By default, group channels use `policy: "allowlist"`, meaning messages from unapproved senders (or groups) are ignored until explicitly allowed.

```json5
{
  channels: {
    telegram: {
      groups: {
        policy: "allowlist",        // "open", "pairing", or "allowlist"
        allowFrom: ["-1001234567890"]  // Telegram group chat IDs
      }
    }
  }
}
```

---

## Session Store Entry

A group session entry is created in the sessions store the first time a group triggers a response. You can inspect it with:

```bash
openclaw sessions list
openclaw sessions info agent:main:telegram:group:-1001234567890
```

---

## Typing Indicators

Group typing indicators follow the agent's default `typingIndicator` setting. No special group-specific override is needed unless you want different behavior per channel.

---

## Related

- [channel-configuration.md](channel-configuration.md) — Channel-level config options
- [channel-pairing.md](channel-pairing.md) — Pairing/approval for DM access
- [channel-telegram.md](channel-telegram.md) — Telegram-specific group configuration
- [channel-whatsapp.md](channel-whatsapp.md) — WhatsApp group integration
- [channel-discord.md](channel-discord.md) — Discord server/channel configuration
