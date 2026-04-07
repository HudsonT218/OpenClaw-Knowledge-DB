# Reactions Tool

**Last Updated**: 2026-04-07 (Session 9 — reactions tool reference from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/reactions

---

## Overview

The agent can add and remove emoji reactions on messages using the `message` tool with the `react` action. Reaction behavior varies by channel.

---

## How It Works

```json
{
  "action": "react",
  "messageId": "msg-123",
  "emoji": "thumbsup"
}
```

- `emoji` is required when adding a reaction.
- Set `emoji` to an empty string (`""`) to remove the bot's reaction(s).
- Set `remove: true` to remove a specific emoji (requires non-empty `emoji`).

---

## Channel Behavior

| Channel | Empty `emoji` | `remove: true` |
|---------|---------------|----------------|
| Discord | Removes all bot reactions on message | Removes just the specified emoji |
| Slack | Removes all bot reactions on message | Removes just the specified emoji |
| Google Chat | Removes app's reactions on message | Removes just the specified emoji |
| Telegram | Removes bot's reactions | Removes reactions but still requires non-empty `emoji` for tool validation |
| WhatsApp | Removes bot reaction | Maps to empty emoji internally (still requires `emoji` in tool call) |
| Zalo Personal (`zalouser`) | Requires non-empty `emoji` | Removes that specific emoji reaction |
| Feishu/Lark | Use `feishu_reaction` tool with actions `add`, `remove`, `list` | `remove` requires `emoji_type` and `reaction_id` |
| Signal | Controlled by `channels.signal.reactionNotifications` config | — |

---

## Signal Reaction Notifications

Signal inbound reaction notifications are controlled by `channels.signal.reactionNotifications`:

| Value | Behavior |
|-------|----------|
| `"off"` | Disables inbound reaction notification events |
| `"own"` (default) | Emits events when users react to bot messages |
| `"all"` | Emits events for all reactions in the conversation |

---

## Reaction Level Config

Per-channel `reactionLevel` config controls how broadly the agent uses reactions. Values: `off`, `ack`, `minimal`, `extensive`.

```json5
// Telegram
channels: {
  telegram: {
    reactionLevel: "ack",     // channels.telegram.reactionLevel
  }
}

// WhatsApp
channels: {
  whatsapp: {
    reactionLevel: "minimal", // channels.whatsapp.reactionLevel
  }
}
```

Set `reactionLevel` on individual channels to tune how actively the agent reacts on each platform.

---

## Related

- [Agent Send](agent-send-cli.md) — the `message` tool that includes `react`
- [Channel Configuration](../01-getting-started/channel-configuration.md) — channel-specific configuration
