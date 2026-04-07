# Context Window Optimization

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/reference/token-use (referenced)

## Overview

Managing context window usage is critical for cost, performance, and avoiding rate limit errors. OpenClaw has built-in mechanisms for context management.

## Understanding Context Usage

```bash
# Check current session token usage
/status   # in chat — shows token counts

# Full status
openclaw status --all
```

## Image Downscaling

Images in the context consume significant tokens. Cap the dimension:

```json5
{
  agents: {
    defaults: {
      imageMaxDimensionPx: 800,   // default is 1200; lower reduces vision tokens
    },
  },
}
```

Impact:
- `1200` (default) — ~1200px max dimension, higher quality, more tokens
- `800` — good balance of quality and token savings
- `512` — minimal tokens, may lose detail on complex screenshots

## The 1M Context Window (Anthropic)

Anthropic models support a 1M token context window via the `context1m` parameter, but it requires an eligible account:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: { context1m: true },   // enable 1M context
        },
      },
    },
  },
}
```

**Warning**: If your credential is not eligible, requests will fail with HTTP 429 "extra usage required for long context." To disable:
```json5
{ params: { context1m: false } }
```

## Session Compaction

OpenClaw automatically compacts sessions when they approach the context limit. Compaction:
- Summarizes older conversation turns into a compact entry saved in the session transcript
- Keeps recent messages intact
- Keeps tool calls paired with their matching `toolResult` entries (split points never break a pair)
- The full conversation history stays on disk — compaction only changes what the model sees next

**Before compacting, OpenClaw automatically reminds the agent to save important notes to memory files** — preventing context loss.

### Auto-Compaction Triggers

Auto-compaction fires when:
- The session nears the context limit (proactive)
- The model returns a context-overflow error (reactive — compacts and retries)

Common overflow error signatures: `request_too_large`, `context length exceeded`, `input exceeds the maximum number of tokens`, `input token count exceeds the maximum number of input tokens`, `input is too long for the model`, `ollama error: context length exceeded`.

### Manual Compaction

```
/compact                          # force compaction now
/compact Focus on API design      # guided compaction with instructions
```

### Compaction Configuration

```json5
{
  agents: {
    defaults: {
      compaction: {
        model: "openrouter/anthropic/claude-sonnet-4-6",  // use better model for summaries
        notifyUser: true,  // show "Compacting context..." notice (default: false/silent)
      },
    },
  },
}
```

### Compaction vs Pruning

| | Compaction | Pruning |
|--|-----------|---------|
| **What it does** | Summarizes older conversation | Trims old tool results |
| **Saved?** | Yes (in session transcript) | No (in-memory only, per request) |
| **Scope** | Entire conversation | Tool results only |

Session pruning (trimming tool output without summarizing) is a lighter-weight complement. Both can be used together.

**Troubleshooting:**
- **Compacting too often?** Try enabling session pruning to trim tool outputs first.
- **Context feels stale after compaction?** Use `/compact Focus on <topic>` to guide the summary.
- **Need a clean slate?** `/new` starts a fresh session without compacting.

### Compaction Lifecycle Hooks

You can hook into compaction events — useful for writing important context to workspace files before the summary:

```
before_compaction  # fires before compaction starts
after_compaction   # fires after compaction completes
```

See [../03-optimal-setups/cron-and-automation.md](../03-optimal-setups/cron-and-automation.md) for hooks configuration.

## Skill Token Budget

Each loaded skill adds tokens to every session. Use allowlists to limit:

```json5
{
  agents: {
    defaults: {
      skills: ["github", "tasks"],   // only 2 skills vs loading everything
    },
  },
}
```

Check how many skills are loaded:
```bash
openclaw skills list
```

## Context-Efficient Model Selection

For long-document work:
- `google/gemini-2.5-pro` — excellent long context with competitive pricing
- `anthropic/claude-sonnet-4-6` with `context1m: true` — 1M window if eligible

For everyday short chats:
- `groq/llama-3.3-70b-versatile` — fastest, cheapest for short contexts
- `anthropic/claude-sonnet-4-6` — good balance

## PDF Processing

The `pdf` tool uses a separate `pdfModel` to avoid consuming context on the primary model:

```json5
{
  agents: {
    defaults: {
      pdfModel: {
        primary: "google/gemini-2.5-pro",  // use a model with large context for PDFs
      },
    },
  },
}
```

## Monitoring Token Usage

```bash
# Per-session token usage
/status      # in chat

# Full system status
openclaw status --all

# Live logs showing token counts
openclaw logs --follow | grep -i "token"
```

## Related Topics
- [caching-strategies.md](caching-strategies.md) — Prompt caching
- [resource-monitoring.md](resource-monitoring.md) — Resource monitoring
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Cost-effective models
- [../02-error-fixes/model-errors.md](../02-error-fixes/model-errors.md) — HTTP 429 errors
