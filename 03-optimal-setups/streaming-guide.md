# Streaming and Chunking

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/streaming.md

---

## Overview

OpenClaw has two separate streaming layers for channel messages:

1. **Block streaming**: emit completed **blocks** as the assistant writes — normal channel messages (not token deltas)
2. **Preview streaming**: update a temporary **preview message** while generating (Telegram, Discord, Slack)

> There is **no true token-delta streaming** to channel messages. Preview streaming is message-based (send + edits/appends).

---

## Block Streaming

Block streaming sends assistant output in coarse chunks as it becomes available.

### Controls

| Config | Default | Description |
|--------|---------|-------------|
| `agents.defaults.blockStreamingDefault` | `"off"` | Enable/disable block streaming globally |
| `*.blockStreaming` | — | Per-channel override (`"on"` / `"off"`) |
| `agents.defaults.blockStreamingBreak` | — | `"text_end"` or `"message_end"` |
| `agents.defaults.blockStreamingChunk` | — | `{ minChars, maxChars, breakPreference? }` |
| `agents.defaults.blockStreamingCoalesce` | — | `{ minChars?, maxChars?, idleMs? }` merge streamed blocks |
| `agents.defaults.humanDelay` | `"off"` | Pause between blocks |
| `*.textChunkLimit` | — | Hard channel cap (e.g., `channels.whatsapp.textChunkLimit`) |
| `*.chunkMode` | `"length"` | `"length"` or `"newline"` (paragraph splits) |
| `channels.discord.maxLinesPerMessage` | 17 | Split tall replies to avoid Discord UI clipping |

**Important:** Non-Telegram channels require `*.blockStreaming: true` to enable block streaming, even if `blockStreamingDefault` is `"on"`.

### Break semantics

| `blockStreamingBreak` | Behavior |
|----------------------|----------|
| `"text_end"` | Emit blocks as they become available; flush on each `text_end` |
| `"message_end"` | Wait until assistant message finishes, then flush (may still emit multiple chunks if long) |

---

## Chunking Algorithm

The `EmbeddedBlockChunker` applies:

1. **Low bound** (`minChars`): don't emit until buffer ≥ `minChars` (unless forced)
2. **High bound** (`maxChars`): prefer splits before `maxChars`; split at `maxChars` if forced
3. **Break preference**: `paragraph` → `newline` → `sentence` → `whitespace` → hard break
4. **Code fence safety**: never split inside fences; when forced at `maxChars`, close + reopen fence to preserve valid Markdown

`maxChars` is clamped to the channel `textChunkLimit`.

---

## Coalescing (Merge Streamed Blocks)

Prevents single-line spam while providing progressive output. Waits for idle gaps before flushing:

```json5
{
  agents: {
    defaults: {
      blockStreamingCoalesce: {
        idleMs: 800,      // Wait for idle gap before flushing
        minChars: 1500,   // Minimum chars to accumulate (prevents tiny fragments)
        maxChars: 4000,   // Flush if buffer exceeds this
      },
    },
  },
}
```

Default `minChars` is bumped to 1500 for Signal/Slack/Discord unless overridden. Channel overrides via `*.blockStreamingCoalesce`.

---

## Human-Like Pacing

Add a randomized pause between block replies for natural conversational feel:

```json5
{
  agents: {
    defaults: {
      humanDelay: "natural",  // "off" | "natural" (800-2500ms) | "custom"
      // For "custom":
      // humanDelay: { mode: "custom", minMs: 500, maxMs: 2000 }
    },
  },
}
```

Applies only to **block replies** — not final replies or tool summaries.

---

## Quick Reference: Streaming Modes

| Goal | Config |
|------|--------|
| Stream chunks progressively | `blockStreamingDefault: "on"` + `blockStreamingBreak: "text_end"` + `*.blockStreaming: true` (non-Telegram) |
| Stream everything at end | `blockStreamingBreak: "message_end"` |
| No block streaming | `blockStreamingDefault: "off"` (default) |

---

## Preview Streaming Modes

Preview streaming shows a live typing indicator / real-time text update in the chat.

| Mode | Description |
|------|-------------|
| `off` | No preview streaming |
| `partial` | Single preview message replaced with latest text |
| `block` | Preview updates in chunked/appended steps |
| `progress` | Progress/status preview during generation, final answer at completion |

### Per-channel support

| Channel | `off` | `partial` | `block` | `progress` |
|---------|-------|-----------|---------|-----------|
| Telegram | ✅ | ✅ | ✅ | → `partial` |
| Discord | ✅ | ✅ | ✅ | → `partial` |
| Slack | ✅ | ✅ | ✅ | ✅ |

Configure via `channels.<channel>.streaming`.

### Telegram behavior
- Uses `sendMessage` + `editMessageText` preview updates across DMs and groups/topics
- Preview streaming is skipped when Telegram block streaming is explicitly enabled (to avoid double-streaming)
- `/reasoning stream` can write reasoning to preview

### Discord behavior
- Uses send + edit preview messages
- `block` mode uses draft chunking
- Preview streaming skipped when Discord block streaming is explicitly enabled

### Slack behavior
- `partial` can use Slack native streaming (`chat.startStream`/`append`/`stop`) when available
- Toggle: `channels.slack.nativeStreaming` (default: `true`)
- `block` uses append-style draft previews
- `progress` uses status preview text, then final answer

---

## Legacy Key Migration

These old keys are auto-migrated:

| Channel | Old key | New key |
|---------|---------|---------|
| Telegram | `streamMode` + boolean `streaming` | `streaming` enum |
| Discord | `streamMode` + boolean `streaming` | `streaming` enum |
| Slack | `streamMode` | `streaming` enum |
| Slack | boolean `streaming` | `nativeStreaming` |

---

## Related

- [Messages Guide](messages-guide.md) — inbound message handling, debouncing, queuing
- [Channel Configuration](../01-getting-started/channel-configuration.md) — per-channel setup
- [Agent Loop](agent-loop.md) — how the agent processes messages
