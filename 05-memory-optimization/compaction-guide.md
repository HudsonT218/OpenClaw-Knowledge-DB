# Compaction Guide

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/compaction.md

---

## Overview

**Compaction** is OpenClaw's automatic conversation summarization system. When a session approaches the model's context window limit, compaction summarizes older turns into a compact representation, allowing conversations to continue indefinitely without losing important context.

> **Key distinction from pruning:** Compaction creates a summary of older turns (lossy but intelligent). Session pruning trims tool result payloads (lossless but mechanical). Use compaction for long conversations; use pruning as a lighter-weight complement.

---

## How Compaction Works

1. Older conversation turns are identified for summarization
2. Memory save: agent is prompted to write critical information to workspace files **before** compaction runs
3. Turn pairs are preserved: "keeps assistant tool calls paired with their matching `toolResult` entries"
4. Summarized content replaces the raw turns in the active context
5. Full conversation history persists on disk — compaction only affects what the model sees

---

## Activation Triggers

### Automatic (Context Overflow)

Compaction auto-triggers when sessions near the context window capacity. It also triggers on specific model error responses:

| Error Signal | Example |
|-------------|---------|
| `request_too_large` | OpenAI / Anthropic API error |
| `context length exceeded` | Anthropic error message |
| `input exceeds the maximum number of tokens` | Various providers |

### Error-Based Retry

When an overflow error occurs mid-run, the system can automatically retry with a compacted context buffer.

### Manual Trigger

```
/compact
/compact focus on the authentication flow changes
```

The optional instruction text guides what the summary prioritizes.

---

## Configuration

### Specify a Compaction Model

By default, compaction uses the primary agent model. Override with a dedicated model:

```json5
{
  compaction: {
    model: "openrouter/anthropic/claude-sonnet-4-6"
  }
}
```

Using a cheaper/faster model for compaction is a cost optimization strategy.

### Notify User on Compaction

```json5
{
  compaction: {
    notifyUser: true
  }
}
```

When enabled, the agent sends a message to the channel when compaction triggers.

---

## Memory Integration

Before compaction runs, the system automatically prompts the agent to save critical information to memory files. This ensures important context survives the summarization:

- Key decisions made during the conversation
- User preferences discovered
- Important state that shouldn't be lost

The agent writes to `memory/YYYY-MM-DD.md` and optionally to `MEMORY.md` before the compact operation executes.

---

## Plugin Hooks

Compaction exposes hooks for automation:

| Hook | Trigger |
|------|---------|
| `before_compaction` | Fires before summarization starts |
| `after_compaction` | Fires after new context is ready |

Use these in custom plugins to synchronize external state or trigger notifications.

---

## Compaction vs. Session Pruning

| Feature | Compaction | Session Pruning |
|---------|------------|----------------|
| Method | Summarizes old turns | Trims tool result payloads |
| Context impact | Large reduction (summary replaces many turns) | Moderate reduction (trims large tool outputs) |
| Information loss | Some (summarized) | Minimal (tool results truncated) |
| Trigger | Context overflow, manual | Automatic lightweight trim |
| Memory cost | LLM call required | No LLM call |
| Use case | Long conversations | Frequent tool use with large outputs |

---

## Disk Persistence

Full conversation history persists on disk at:
```
~/.openclaw/agents/<agentId>/sessions/<sessionId>/
```

Compaction only affects what the model sees in its context window. You can always review the full history via session logs.

---

## Advanced Options

For server-side compaction, custom context engines, and reserved token configuration, see the [Context Engine](context-engine.md) documentation and the [Session History Management](../05-memory-optimization/session-history-management.md) deep dive.

---

## Related

- [Session Pruning](../05-memory-optimization/session-pruning.md)
- [Context Engine](context-engine.md)
- [Memory Configuration](../05-memory-optimization/memory-config-reference.md)
- [Session History Management](../05-memory-optimization/session-history-management.md)
