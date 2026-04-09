# Caching Strategies

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/prompt-caching
- https://docs.openclaw.ai/concepts/model-failover
- https://docs.openclaw.ai/gateway/configuration-reference
- https://github.com/openclaw/openclaw/issues/17112 (cacheRetention config feature)
- https://github.com/openclaw/openclaw/issues/21986 (Bedrock TTL bug — fixed PR #47121)
- https://github.com/openclaw/openclaw/issues/24497 (ZAI/Moonshot cache-ttl expansion)

## Overview

OpenClaw uses session stickiness and prompt caching to minimize costs and maximize speed. As of v2026.4.x, the `cacheRetention` configuration key gives fine-grained control over cache TTL behavior per agent and per model. Understanding caching behavior is one of the highest-leverage cost optimizations available.

---

## The `cacheRetention` Configuration Key

OpenClaw exposes three cache retention modes via the `cacheRetention` parameter:

| Value | Behavior | Notes |
|-------|----------|-------|
| `"none"` | Caching disabled | No `cache_control` breakpoints sent; pay full input token rate every request |
| `"short"` | 5-minute ephemeral cache | Default behavior; Anthropic standard TTL |
| `"long"` | 1-hour TTL (Anthropic/Vertex); 24-hour (OpenAI) | Requires eligible provider; auto-downgrades on unsupported models |

### Configuration Hierarchy

Settings merge in this priority order (highest wins):

1. `agents.list[].params.cacheRetention` — per-agent override
2. `agents.defaults.models["provider/model"].params.cacheRetention` — per-model override
3. `agents.defaults.params.cacheRetention` — global default

### Configuration Examples

**Global default (all agents use long cache):**
```json5
{
  agents: {
    defaults: {
      params: {
        cacheRetention: "long",
      },
    },
  },
}
```

**Per-agent override (disable caching for bursty notifier agents):**
```json5
{
  agents: {
    defaults: {
      params: { cacheRetention: "long" },  // global baseline
    },
    list: [
      {
        id: "notifier",
        name: "Notifier",
        params: {
          cacheRetention: "none",  // suppress caching for this agent
        },
      },
    ],
  },
}
```

**Per-model override (different TTL for different models):**
```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: { cacheRetention: "long" },
        },
        "openai/gpt-5.4": {
          params: { cacheRetention: "short" },
        },
      },
    },
  },
}
```

---

## Provider-Level Cache Support

Not all providers support all `cacheRetention` values. OpenClaw handles mismatches gracefully (auto-downgrade).

| Provider | `"short"` | `"long"` | Notes |
|----------|-----------|----------|-------|
| Anthropic (direct) | Yes (5 min) | Yes (1 hour) | Full support; explicit `cache_read_input_tokens` in usage |
| Anthropic Vertex AI | Yes (5 min) | Yes (1 hour) | Identical behavior to direct Anthropic |
| Amazon Bedrock — Claude 4.5+ | Yes | Yes | Auto-downgrades `"long"` → `"short"` on older Claude models |
| Amazon Bedrock — Claude pre-4.5 | Yes | No — auto-downgrades | Claude Opus 4.0/4.1, Sonnet 4.0, 3.7, 3.5 Haiku/Sonnet only support 5 min |
| OpenAI | Automatic | 24-hour retention | Conservative prefix plateau; cache hit rates 82-97% |
| Google Gemini | Auto-creates `cachedContents` | Via `cachedContents` refresh | Auto-refreshes on system prompts; no manual setup needed |
| OpenRouter (Anthropic routes) | Yes | Yes (verified routes) | Cache markers injected when targeting verified Anthropic routes |
| MiniMax | Yes (5 min, auto-refresh on hits) | N/A | 90% cheaper cache reads ($0.03 vs $0.30/1M tokens) |
| ZAI (GLM-5) | Yes (via cache-ttl pruning) | N/A | Added in recent release (issue #24497) |
| Moonshot / Kimi K2 | Yes (via cache-ttl pruning) | N/A | Added in recent release (issue #24497) |
| Ollama / local models | N/A | N/A | No provider-side caching; KV cache in model runtime |

**Bedrock note**: Bug #21986 (fixed PR #47121, March 2026) — `cacheRetention: "long"` previously caused API rejections on pre-4.5 Bedrock Claude models with "Extra inputs are not permitted". Fixed by automatic runtime downgrade.

---

## How OpenClaw's Prompt Cache Boundary Works

OpenClaw splits the system prompt into **stable** and **volatile** sections to maximize byte-identical prefixes across turns:

- **Stable section** (comes first): tool definitions, workspace files, skills, SOUL.md content
- **Volatile section** (comes last): heartbeat timestamps, session metadata, current turn info

This ordering ensures the stable prefix is cache-eligible even when volatile fields change every request. Changing SOUL.md, adding/removing skills, or modifying AGENTS.md will invalidate the stable prefix — minimize these changes during active sessions.

---

## Cache Hit Behavior by Provider

**Anthropic**: Moving full-history reuse — the cache breakpoint advances through conversation on each turn. Near-full history is reused on repeated turns. Cache stats visible in `openclaw status` as a percentage.

**OpenAI**: Conservative prefix plateau behavior. Caches approximately the first 4,600 tokens of a stable prefix. Hit rates range from 82-97% depending on transcript type. Behaves more like an initial-prefix cache than Anthropic's full-history approach.

**Google Gemini**: OpenClaw automatically creates, reuses, and refreshes `cachedContents` resources for system prompts. No manual `cachedContents` handle required.

---

## Context Pruning with Cache-TTL Mode

For long-running sessions, OpenClaw supports `"cache-ttl"` context pruning — removing stale tool results after the cache window expires to prevent oversized history re-caching post-idle.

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

| Parameter | Description |
|-----------|-------------|
| `mode: "cache-ttl"` | Enable TTL-based pruning |
| `ttl` | Window after which stale results are pruned (e.g. `"5m"`, `"1h"`) |
| `keepLastAssistants` | Minimum assistant turns to retain regardless of TTL |
| `hardClearRatio` | Context ratio threshold triggering a hard clear (0.0-1.0) |

---

## Session-Level Caching (Auth Profile Stickiness)

OpenClaw pins the chosen auth profile per session to keep **provider caches warm**:

- Same auth profile = same prompt cache bucket at the provider
- Rotating profiles on every request would invalidate caches constantly
- Result: significantly faster responses and lower costs on cache hits

**What breaks the session cache**:
- Session reset (`/new` or `/reset`)
- Compaction completing (compaction count increments)
- Profile entering cooldown or being disabled

**Implication**: Don't reset sessions unnecessarily if you want cache benefits.

---

## Workspace Snapshot / Session Snapshot

OpenClaw maintains a session snapshot for performance:

> Skills watcher: when a `SKILL.md` changes, only the changed skill is re-read and re-injected. Other skills stay from the snapshot.

This means skill updates don't require a full session rebuild.

---

## Optimal Cache Hit Strategy

In priority order:

1. **Set `cacheRetention: "long"` globally** — gets the most from long-lived sessions
2. **Don't use `/reset` or `/new` unless necessary** — each new session starts fresh, no cache
3. **Keep SOUL.md/AGENTS.md stable** — changes invalidate the cached system prompt prefix
4. **Keep skills stable** — adding/removing skills changes the system prompt prefix
5. **Use the same model+profile across a session** — switching models clears caching
6. **Batch work in one session** — long sessions accumulate cache, short sessions don't benefit
7. **Disable caching (`"none"`) on bursty notifier agents** — these never benefit from cache; saving the overhead reduces noise in billing reports

---

## Cache Diagnostics

OpenClaw provides tracing tools for debugging cache behavior:

```bash
# Enable cache tracing via config
# In openclaw.config.json5:
# diagnostics: { cacheTrace: true }

# Or via environment variables:
export OPENCLAW_CACHE_TRACE=1
export OPENCLAW_CACHE_TRACE_FILE=/tmp/openclaw-cache-trace.jsonl
export OPENCLAW_CACHE_TRACE_MESSAGES=1

# View live cache stats in chat
/status    # shows cache hit % for current session
```

**Cache % > 100%**: A known display bug (#48148) can show cache percentages above 100% in `openclaw status` when multiple cache read/write events occur in the same turn. This is a display-only issue and does not affect actual cache behavior.

---

## Compaction and Caching

When a session compacts (gets long), OpenClaw:
1. Summarizes older messages
2. The compaction count increments
3. This can trigger auth profile rotation re-evaluation
4. The new compacted session may have a slightly different prompt prefix (cache miss)

As of v2026.4.7, **persisted compaction checkpoints** allow session recovery after crashes. The compaction provider is also now pluggable — custom summarization pipelines can be registered.

---

## RAM Management for Local Models

For Ollama and local inference, the model stays loaded in RAM between requests. The model's KV cache functions as the local equivalent of provider-side prompt caching:

- Set Ollama's `OLLAMA_KEEP_ALIVE` to a long duration: `24h` or `-1` (forever)
- Avoid running other RAM-heavy processes during active sessions
- Match your primary Ollama model to available VRAM to avoid CPU offloading

```bash
# In shell profile
export OLLAMA_KEEP_ALIVE=24h
```

---

## Related Topics
- [context-window-optimization.md](context-window-optimization.md) — Token management and context windows
- [resource-monitoring.md](resource-monitoring.md) — Monitor cache usage and costs
- [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) — Local model RAM requirements
- [../03-optimal-setups/cost-optimization.md](../03-optimal-setups/cost-optimization.md) — Full cost reduction strategies
- [../06-models/model-routing.md](../06-models/model-routing.md) — Auth profile and model selection logic
