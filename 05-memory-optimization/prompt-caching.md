# Prompt Caching

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/prompt-caching.md

---

## Overview

Prompt caching allows model providers to reuse unchanged prompt prefixes across turns instead of re-processing them every time. This lowers token cost, speeds up responses, and makes long-running sessions more predictable.

OpenClaw normalizes provider cache stats into `cacheRead` and `cacheWrite` across all providers.

---

## Primary Config Knobs

### `cacheRetention` (global default, per-model, per-agent)

```yaml
# Global default for all models
agents:
  defaults:
    params:
      cacheRetention: "long"  # none | short | long

# Per-model override
    models:
      "anthropic/claude-opus-4-6":
        params:
          cacheRetention: "short"

# Per-agent override
  list:
    - id: "alerts"
      params:
        cacheRetention: "none"
```

**Merge order**: `agents.defaults.params` → `agents.defaults.models["provider/model"].params` → `agents.list[].params`

### `contextPruning.mode: "cache-ttl"`

Prunes old tool-result context after cache TTL windows, so post-idle requests don't re-cache oversized history:

```yaml
agents:
  defaults:
    contextPruning:
      mode: "cache-ttl"
      ttl: "1h"
```

### Heartbeat keep-warm

Keep cache windows warm to reduce cache writes after idle gaps:

```yaml
agents:
  defaults:
    heartbeat:
      every: "55m"  # Just under 1h cache TTL
```

---

## Provider Behavior

### Anthropic (direct API)

- `cacheRetention` supported; default seeds `"short"` for Anthropic model refs when unset
- `"short"` → 5-minute ephemeral cache
- `"long"` → 1-hour TTL (only on direct `api.anthropic.com` hosts)
- Exposes both `cacheRead` and `cacheWrite` counters

### OpenAI (direct API)

- Caching is automatic on supported models — no cache markers needed
- Uses `prompt_cache_key` for stable routing; `prompt_cache_retention: "24h"` when `cacheRetention: "long"` is set
- Exposes `cacheRead` only; `cacheWrite` stays `0` (OpenAI doesn't publish a cache-write field)
- Behaves like an initial-prefix cache; stable long-prefix turns typically plateau at ~4864 cached tokens

### Anthropic Vertex

- Same `cacheRetention` support as direct Anthropic
- `"long"` maps to real 1-hour prompt-cache TTL on Vertex AI endpoints

### Amazon Bedrock

- Anthropic Claude models support `cacheRetention` pass-through
- Non-Anthropic Bedrock models are forced to `cacheRetention: "none"` at runtime

### Google Gemini (direct API)

- Exposes `cacheRead` via `cachedContentTokenCount`
- When `cacheRetention` is set on a direct Gemini model, OpenClaw automatically creates, reuses, and refreshes `cachedContents` resources for system prompts — no manual setup needed

### OpenRouter Anthropic models

For `openrouter/anthropic/*` models, OpenClaw injects Anthropic `cache_control` on system/developer prompt blocks to improve reuse — but only when the request targets a verified OpenRouter route (`openrouter.ai`).

---

## System-Prompt Cache Boundary

OpenClaw splits the system prompt into a **stable prefix** and a **volatile suffix** separated by an internal cache boundary:

| Above boundary (stable) | Below boundary (volatile) |
|------------------------|--------------------------|
| Tool definitions | `HEARTBEAT.md` |
| Skills metadata | Runtime timestamps |
| Workspace project files | Per-turn metadata |

Key design choices:
- Workspace files are ordered **before** `HEARTBEAT.md` so heartbeat churn doesn't bust the stable prefix
- System-prompt fingerprints are normalized (whitespace, line endings, hook-added context) so semantically unchanged prompts share cache
- Applies consistently across Anthropic, OpenAI, Google, and CLI transports

---

## Tuning Patterns

### Recommended default (mixed traffic)

```yaml
agents:
  defaults:
    model:
      primary: "anthropic/claude-opus-4-6"
    models:
      "anthropic/claude-opus-4-6":
        params:
          cacheRetention: "long"
  list:
    - id: "research"
      default: true
      heartbeat:
        every: "55m"         # Keep 1h cache warm
    - id: "alerts"
      params:
        cacheRetention: "none"  # No caching for bursty notifiers
```

### Cost-first baseline

1. Set baseline `cacheRetention: "short"`
2. Enable `contextPruning.mode: "cache-ttl"`
3. Only use heartbeat keep-warm for agents that benefit

---

## Cache Diagnostics

### `/status` and `/usage`

`/status` shows per-session `cacheRead` / `cacheWrite` from the most recent turn. Falls back to transcript usage log when live session data is sparse.

### `diagnostics.cacheTrace` config

```yaml
diagnostics:
  cacheTrace:
    enabled: true
    filePath: "~/.openclaw/logs/cache-trace.jsonl"
    includeMessages: true   # default true
    includePrompt: true     # default true
    includeSystem: true     # default true
```

### Env toggles (one-off debugging)

```bash
OPENCLAW_CACHE_TRACE=1                         # Enable cache tracing
OPENCLAW_CACHE_TRACE_FILE=/path/to/file.jsonl  # Override output path
OPENCLAW_CACHE_TRACE_MESSAGES=0|1              # Toggle message capture
OPENCLAW_CACHE_TRACE_PROMPT=0|1                # Toggle prompt capture
OPENCLAW_CACHE_TRACE_SYSTEM=0|1                # Toggle system prompt capture
```

---

## Live Regression Tests

OpenClaw maintains live cache regression tests:

```bash
OPENCLAW_LIVE_TEST=1 OPENCLAW_LIVE_CACHE_TEST=1 pnpm test:live:cache
```

**Recent OpenAI results (2026-04-04):**

| Scenario | cacheRead | Hit Rate |
|----------|-----------|---------|
| Stable prefix | 4864 | 96.6% |
| Tool transcript | 4608 | 89.6% |
| Image transcript | 4864 | 95.4% |
| MCP-style transcript | 4608 | 89.1% |

---

## Quick Troubleshooting

| Symptom | Check |
|---------|-------|
| High `cacheWrite` on most turns | Volatile content in stable prefix; verify model/provider supports cache settings |
| High Anthropic `cacheWrite` | Cache breakpoint landing on content that changes every request |
| Low OpenAI `cacheRead` | Stable prefix < 1024 tokens; same `prompt_cache_key` not being reused |
| No effect from `cacheRetention` | Model key doesn't match `agents.defaults.models["provider/model"]` |
| Bedrock Nova/Mistral with cache | Expected — forced to `none` at runtime |

---

## Related

- [Token Use and Costs](token-use.md) — token counting and cost estimation
- [Context Window Optimization](context-window-optimization.md) — context management
- [Session History Management](session-history-management.md) — session pruning
- [Memory Config Reference](memory-config-reference.md) — memory provider configuration
