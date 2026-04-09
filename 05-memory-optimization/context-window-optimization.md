# Context Window Optimization

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/reference/token-use (referenced)
- https://docs.openclaw.ai/reference/prompt-caching
- https://github.com/openclaw/openclaw/issues/17112 (cacheRetention config)

## Overview

Managing context window usage is critical for cost, performance, and avoiding rate limit errors. OpenClaw has built-in mechanisms for context management. This guide covers everything from basic image size settings to the `cacheRetention` configuration that interacts deeply with context management.

---

## Understanding Context Usage

```bash
# Check current session token usage
/status   # in chat — shows token counts

# Full status
openclaw status --all
```

Context grows with:
- Number of turns in the conversation
- Size of tool outputs (web scraping, file reads)
- Number of images in context
- Number of loaded skills
- Size of workspace files (SOUL.md, AGENTS.md, HEARTBEAT.md)

---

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

---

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

**When to use 1M context**:
- Long document analysis (entire codebases, legal documents, research papers)
- Sessions that accumulate many tool outputs before summarizing
- PDF processing over large document sets

**When NOT to use**:
- Everyday chat (wasteful — shorter sessions are cheaper)
- If your account tier doesn't support it (will produce 429 errors)

---

## Session Compaction

OpenClaw automatically compacts sessions when they get long. Compaction:
- Summarizes older context into a condensed representation
- Resets the compaction count in auth profile rotation
- Keeps the session usable without losing important history

Don't disable compaction. If sessions feel like they're "forgetting" too much, this is the intended behavior for long-running sessions — the summarization keeps the important context while discarding verbatim older turns.

**As of v2026.4.7**: Persisted compaction checkpoints allow session recovery after crashes. The compaction provider is also now pluggable — custom summarization pipelines can be registered.

---

## Skill Token Budget

Each loaded skill adds tokens to every session prompt. Use allowlists to limit:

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

**Rough token overhead per skill**: A typical SKILL.md runs 500–2,000 tokens. With 10 skills loaded, that's 5,000–20,000 extra tokens on every request. Per-agent allowlists prevent this from accumulating.

---

## The `cacheRetention` Configuration and Context Management

The `cacheRetention` setting — detailed in [caching-strategies.md](caching-strategies.md) — has a direct relationship with context window efficiency:

### How Cache Retention Reduces Effective Context Cost

When `cacheRetention: "long"` is set:
- The stable system prompt prefix (skills, tools, workspace files) is cached for 1 hour (Anthropic) or 24 hours (OpenAI)
- Repeated requests re-use the cached prefix rather than re-tokenizing it
- This means long sessions effectively pay for the context once, not on every turn

```json5
{
  agents: {
    defaults: {
      params: {
        cacheRetention: "long",   // reduces per-turn cost dramatically on long sessions
      },
    },
  },
}
```

### Cache Retention Modes (Summary)

| Value | Behavior | Best For |
|-------|----------|---------|
| `"none"` | No caching — full context cost every turn | Short one-off tasks; bursty agents |
| `"short"` | 5-minute TTL | Default; good for intermittent usage |
| `"long"` | 1-hour (Anthropic) / 24-hour (OpenAI) | Long-running sessions; agentic loops |

**Provider support note**: On Amazon Bedrock, `"long"` auto-downgrades to `"short"` for pre-Claude-4.5 models. On local Ollama models, no provider-side caching applies — KV cache in the model runtime is the equivalent.

For the full `cacheRetention` reference including per-model and per-agent override syntax, see [caching-strategies.md](caching-strategies.md).

---

## Context Pruning with Cache-TTL Mode

For long-running sessions, use `contextPruning` to remove stale tool results that have aged past the cache window:

```json5
{
  agents: {
    defaults: {
      params: {
        contextPruning: {
          mode: "cache-ttl",
          ttl: "1h",
          keepLastAssistants: 2,
          hardClearRatio: 0.4,
        },
      },
    },
  },
}
```

This prevents the situation where a long session accumulates huge tool outputs (web scrapes, file reads), they age past the cache TTL, and then re-tokenize in full on the next request.

**How it works**: After `ttl` expires, tool result content from before the TTL window is pruned from context. `keepLastAssistants: 2` ensures the last 2 assistant turns are preserved regardless of age. `hardClearRatio: 0.4` triggers a full context reset if context fills 40% of the window — a safety valve against runaway sessions.

---

## Context-Efficient Model Selection

For long-document work:
- `google/gemini-2.5-pro` — excellent long context (up to 1M tokens) with competitive pricing (~$1.25/1M input)
- `anthropic/claude-sonnet-4-6` with `context1m: true` — 1M window if eligible (~$3/1M input)
- `openai/gpt-5.4` — large context window, good reasoning at ~$10/1M input

For everyday short chats:
- `groq/llama-3.3-70b-versatile` — fastest, cheapest for short contexts (~$0.59/1M input)
- `anthropic/claude-haiku-3-5` — cheapest Anthropic at ~$0.80/1M input
- `openai/gpt-4o-mini` — ultra-cheap at ~$0.15/1M input

For cost-context tradeoff decisions, see [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md).

---

## PDF Processing

The `pdf` tool uses a separate `pdfModel` to avoid consuming context on the primary model:

```json5
{
  agents: {
    defaults: {
      pdfModel: {
        primary: "google/gemini-2.5-pro",  // use a model with large context for PDFs
        fallbacks: ["anthropic/claude-sonnet-4-6"],
      },
    },
  },
}
```

Why this matters: PDF processing can consume enormous context. Routing to Gemini keeps those tokens off your primary model's context, preserving the primary model's window for the actual conversation.

---

## Workspace File Size Management

Files in your workspace (SOUL.md, AGENTS.md, HEARTBEAT.md, skills) all contribute to the stable context prefix. Managing their size directly controls base context consumption:

| File | Typical Size | Advice |
|------|-------------|--------|
| `SOUL.md` | 500–2,000 tokens | Keep focused; avoid prose padding |
| `AGENTS.md` | 200–1,000 tokens | List agents concisely |
| `HEARTBEAT.md` | 100–500 tokens | Focused task list, not a journal |
| Each `SKILL.md` | 500–2,000 tokens | Trim after initial testing |

```bash
# Check which workspace files are being loaded
openclaw status --all   # will show config path and loaded workspace

# List workspace content
ls -lh ~/.openclaw/workspace/
```

**Tip**: Write a SKILL.md and test it, then aggressively trim any instructions the agent doesn't actually need. Skills are often over-documented when first written.

---

## Monitoring Token Usage

```bash
# Per-session token usage
/status      # in chat

# Full system status
openclaw status --all

# Live logs showing token counts
openclaw logs --follow | grep -i "token"

# Watch cache efficiency (high cache % = low effective cost)
openclaw logs --follow | grep -i "cache"
```

### What Good Token Numbers Look Like

For a typical daily-driver setup:
- **Input tokens per turn**: 2,000–8,000 (mostly context/skills, not message content)
- **Cache hit rate**: 60–90% on long sessions with `cacheRetention: "long"`
- **Output tokens**: 500–2,000 per response

If input tokens per turn exceed 15,000, audit your loaded skills and workspace file sizes.

---

## Context Optimization Checklist

- [ ] `imageMaxDimensionPx` set to 800 or lower (if using vision)
- [ ] `cacheRetention: "long"` set for long-running sessions
- [ ] Skills per agent limited to what's actually needed (not loading all 13,700 ClawHub skills)
- [ ] `contextPruning` configured for agentic loops with heavy tool use
- [ ] PDF processing uses a dedicated `pdfModel` (Gemini for large docs)
- [ ] `context1m: true` only set if the account tier supports it
- [ ] Workspace files (SOUL.md, SKILLS, HEARTBEAT.md) trimmed and concise
- [ ] Session not reset unnecessarily (each reset loses cache warmth)

---

## Related Topics
- [caching-strategies.md](caching-strategies.md) — Full `cacheRetention` reference, cache diagnostics, provider support table
- [resource-monitoring.md](resource-monitoring.md) — Resource and token monitoring
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Cost-effective models by context size
- [../02-error-fixes/model-errors.md](../02-error-fixes/model-errors.md) — HTTP 429 errors
- [../03-optimal-setups/cost-optimization.md](../03-optimal-setups/cost-optimization.md) — Full cost reduction strategies
