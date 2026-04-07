# Typing Indicators

**Last Updated**: 2026-04-07 (Session 11)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/typing-indicators

## Overview

Typing indicators are sent to the chat channel while a run is active. OpenClaw lets you control when they start and how often they refresh.

---

## Default Behavior (No Config)

When `agents.defaults.typingMode` is **unset**, OpenClaw uses legacy behavior:

| Context | When Typing Starts |
|---------|-------------------|
| Direct chats | Immediately when the model loop begins |
| Group chats with a mention | Immediately when the model loop begins |
| Group chats without a mention | Only when message text begins streaming |
| Heartbeat runs | Disabled |

---

## Modes

Set `agents.defaults.typingMode` to one of these values:

| Mode | When Typing Fires |
|------|-------------------|
| `never` | Never |
| `message` | First non-silent text delta (ignores the `NO_REPLY` silent token) |
| `thinking` | First reasoning delta (requires `reasoningLevel: "stream"`) |
| `instant` | As soon as the model loop begins, even if the run returns only a silent reply token |

**Order of how early it fires:** `never` → `message` → `thinking` → `instant`

---

## Configuration

```json5
{
  agent: {
    typingMode: "thinking",
    typingIntervalSeconds: 6,
  },
}
```

### Per-Session Override

```json5
{
  session: {
    typingMode: "message",
    typingIntervalSeconds: 4,
  },
}
```

Or via slash command:
```
/config session.typingMode=thinking
```

---

## Config Reference

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `agents.defaults.typingMode` | `never\|instant\|thinking\|message` | legacy | Controls when typing indicator starts |
| `agents.defaults.typingIntervalSeconds` | number | 6 | How often the typing indicator refreshes (not the start time) |

---

## Notes

- `message` mode won't show typing for silent-only replies when the whole payload is the `NO_REPLY` / `no_reply` token (matched case-insensitively)
- `thinking` mode only fires if the run streams reasoning (`reasoningLevel: "stream"` required); if no reasoning deltas are emitted, typing won't start
- **Heartbeat runs never show typing**, regardless of mode
- `typingIntervalSeconds` controls the **refresh cadence**, not the start time

---

## Related

- Thinking levels: [thinking-levels.md](thinking-levels.md)
- Heartbeat configuration: [heartbeat-configuration.md](heartbeat-configuration.md)
