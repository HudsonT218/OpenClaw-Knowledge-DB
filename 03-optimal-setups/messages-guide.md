# Messages: Inbound, Queuing, and Debouncing

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/messages.md

---

## Overview

Understanding how OpenClaw handles inbound messages helps you tune debouncing, queuing, reply threading, and group context behavior. This page covers the message lifecycle from inbound receipt to agent reply.

---

## Message Flow

```
Inbound message
  -> routing/bindings -> session key
  -> queue (if a run is already active)
  -> agent run (streaming + tools)
  -> outbound replies (channel limits + chunking)
```

Key config areas:
- `messages.*` — prefixes, queueing, and group behavior
- `agents.defaults.*` — block streaming and chunking defaults
- Channel overrides (`channels.whatsapp.*`, etc.) — per-channel caps and streaming toggles

---

## Inbound Deduplication

Channels can redeliver the same message after reconnects. OpenClaw keeps a short-lived cache keyed by channel/account/peer/session/message ID so duplicate deliveries don't trigger another agent run.

---

## Inbound Debouncing

Rapid consecutive messages from the **same sender** can be batched into a single agent turn.

```json5
{
  messages: {
    inbound: {
      debounceMs: 2000,          // global default
      byChannel: {
        whatsapp: 5000,
        slack: 1500,
        discord: 1500,
      },
    },
  },
}
```

**Behavior:**
- Debounce scoped per channel + conversation
- Uses the most recent message for reply threading/IDs
- Applies to **text-only** messages; media/attachments flush immediately
- Control commands bypass debouncing

---

## Queuing and Followups

If a run is already active, inbound messages can be:

| Mode | Behavior |
|------|----------|
| `interrupt` | Cancel current run, start new one |
| `steer` | Inject into current run as guidance |
| `followup` | Queue as a follow-up turn after current run |
| `collect` | Collect messages; batch into one turn after current run completes |
| `backlog` variants | Various backlog strategies |

Configure via `messages.queue` (and `messages.queue.byChannel`).

---

## Inbound Body Structure

OpenClaw separates:

| Field | Content |
|-------|---------|
| `Body` | Full prompt text sent to the agent (may include channel envelopes + history wrappers) |
| `CommandBody` | Raw user text for directive/command parsing |
| `RawBody` | Legacy alias for `CommandBody` |

### History context in non-DM chats

When a channel supplies history context, it uses a shared wrapper:
```
[Chat messages since your last reply - for context]
[Current message - respond to this]
```

For **non-direct chats** (groups, channels, rooms), the current message body is prefixed with the sender label — consistent with how history entries appear.

**History buffers are pending-only**: they include group messages that did NOT trigger a run (e.g., mention-gated messages not addressed to the bot) and **exclude** messages already in the session transcript.

Configure history buffer size:
```json5
{
  messages: {
    groupChat: {
      historyLimit: 20,  // global default
    },
  },
  channels: {
    slack: { historyLimit: 10 },
    telegram: { accounts: { myId: { historyLimit: 15 } } },
  },
}
```

Set `historyLimit: 0` to disable history context.

---

## Sessions and Devices

Sessions are owned by the **gateway**, not by clients:

- Direct chats collapse into the agent's main session
- Groups/channels get their own session keys
- Session store and transcripts live on the gateway host

**Multi-device:** Multiple devices/channels can map to the same session, but history is not synced back to every client. Use one primary device for long conversations. The Control UI and TUI show the gateway-backed session transcript (source of truth).

---

## Prefixes, Threading, and Reply Config

| Config | Effect |
|--------|--------|
| `messages.responsePrefix` | Global outbound prefix |
| `channels.<channel>.responsePrefix` | Per-channel prefix |
| `channels.<channel>.accounts.<id>.responsePrefix` | Per-account prefix |
| `channels.whatsapp.messagePrefix` | WhatsApp inbound prefix |
| `replyToMode` | Control reply threading behavior |

---

## Reasoning Visibility

- `/reasoning on|off|stream` controls whether reasoning is shown
- Reasoning still counts toward token usage when produced by the model
- Telegram supports reasoning stream into the draft bubble

See [Thinking Levels](thinking-levels.md).

---

## Related

- [Streaming and Chunking](streaming-guide.md) — how replies are sent
- [Channel Configuration](../01-getting-started/channel-configuration.md) — per-channel setup
- [Agent Loop](agent-loop.md) — agent run lifecycle
- [Cron and Automation](cron-and-automation.md) — automated message sending
