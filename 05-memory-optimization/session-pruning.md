# Session Pruning

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/session-pruning.md

---

## Overview

Session pruning trims **old tool results** from the context before each LLM call. It reduces context bloat from accumulated tool outputs (exec results, file reads, search results) without rewriting normal conversation text.

> **Pruning is in-memory only** — it does not modify the on-disk session transcript. Your full history is always preserved.

---

## Why It Matters

Long sessions accumulate tool output that inflates the context window. This increases cost and can force [compaction](context-window-optimization.md) sooner than necessary.

Pruning is especially valuable for **Anthropic prompt caching**. After the cache TTL expires, the next request re-caches the full prompt. Pruning reduces the cache-write size, directly lowering cost.

---

## How It Works

1. Wait for the cache TTL to expire (default 5 minutes)
2. Find old tool results for normal pruning (conversation text is left alone)
3. **Soft-trim** oversized results — keep the head and tail, insert `...`
4. **Hard-clear** the rest — replace with a placeholder
5. Reset the TTL so follow-up requests reuse the fresh cache

---

## Legacy Image Cleanup

OpenClaw also runs a separate idempotent cleanup for older legacy sessions that persisted raw image blocks in history:

- Preserves the **3 most recent completed turns** byte-for-byte (so prompt cache prefixes stay stable)
- Older already-processed image blocks in `user` or `toolResult` history can be replaced with `[image data removed - already processed by model]`
- This is separate from normal cache-TTL pruning — it exists to stop repeated image payloads from busting prompt caches on later turns

---

## Smart Defaults

OpenClaw auto-enables pruning for Anthropic profiles:

| Profile Type | Pruning Enabled | Heartbeat |
|-------------|----------------|-----------|
| Anthropic OAuth/token auth (including Claude CLI reuse) | Yes | 1 hour |
| API key | Yes | 30 min |

If you set explicit values, OpenClaw does not override them.

---

## Configuration

Pruning is **off by default** for non-Anthropic providers. To enable:

```json5
{
  agents: {
    defaults: {
      contextPruning: { mode: "cache-ttl", ttl: "5m" },
    },
  },
}
```

To disable: set `mode: "off"`.

**Available modes:**

| Mode | Behavior |
|------|---------|
| `cache-ttl` | Prune after cache TTL expires (default when auto-enabled) |
| `off` | Disable pruning entirely |

---

## Pruning vs Compaction

|  | Pruning | Compaction |
|--|---------|------------|
| **What** | Trims tool results | Summarizes conversation |
| **Saved to disk?** | No (per-request, in-memory only) | Yes (in transcript) |
| **Scope** | Tool results only | Entire conversation |
| **Trigger** | Cache TTL expiry | Context window full / `/compact` |

They complement each other — pruning keeps tool output lean between compaction cycles.

---

## Related Documents

- [Context Window Optimization](context-window-optimization.md)
- [Prompt Caching](prompt-caching.md)
- [Context Engine](../03-optimal-setups/context-engine.md)
- [Token Use and Costs](token-use.md)
