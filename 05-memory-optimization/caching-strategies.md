# Caching Strategies

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/model-failover
- https://docs.openclaw.ai/gateway/configuration

## Overview

OpenClaw uses session stickiness and prompt caching to minimize costs and maximize speed. Understanding caching behavior helps you get the most out of your setup.

## Session-Level Caching (Auth Profile Stickiness)

OpenClaw pins the chosen auth profile per session to keep **provider caches warm**:

- Same auth profile = same prompt cache bucket at the provider
- Rotating profiles on every request would invalidate caches constantly
- Result: significantly faster responses and lower costs on cache hits

**What breaks the cache**:
- Session reset (`/new` or `/reset`)
- Compaction completing (compaction count increments)
- Profile entering cooldown or being disabled

**Implication**: Don't reset sessions unnecessarily if you want cache benefits.

## Provider-Level Prompt Caching

Anthropic, OpenAI, and Google all support prompt caching. OpenClaw leverages this automatically through session stickiness.

Key factors for maximizing cache hits:
1. Keep the same auth profile per session (OpenClaw does this automatically)
2. Use consistent system prompts (don't frequently modify SOUL.md or AGENTS.md)
3. Keep skills stable — adding/removing skills changes the system prompt

## Workspace Snapshot / Session Snapshot

OpenClaw maintains a session snapshot for performance:

> Skills watcher: when a `SKILL.md` changes, only the changed skill is re-read and re-injected. Other skills stay from the snapshot.

This means skill updates don't require a full session rebuild.

## Optimal Cache Hit Strategy

1. **Don't use `/reset` or `/new` unless necessary** — each new session starts fresh, no cache
2. **Keep SOUL.md/AGENTS.md stable** — changes invalidate the cached system prompt prefix
3. **Use the same model+profile across a session** — switching models clears caching
4. **Batch work in one session** — long sessions accumulate cache, short sessions don't benefit

## Compaction and Caching

When a session compacts (gets long), OpenClaw:
1. Summarizes older messages
2. The compaction count increments
3. This can trigger auth profile rotation re-evaluation
4. The new compacted session may have a slightly different prompt prefix (cache miss)

This is a necessary tradeoff — compaction keeps sessions usable; the cache miss is a small one-time cost.

## RAM Management for Local Models

For Ollama and local inference, the model stays loaded in RAM between requests. To maximize this:

- Set Ollama's `OLLAMA_KEEP_ALIVE` to a long duration: `24h` or `-1` (forever)
- Avoid running other RAM-heavy processes during active sessions
- Match your primary Ollama model to available VRAM to avoid CPU offloading

```bash
# In shell profile
export OLLAMA_KEEP_ALIVE=24h
```

## Related Topics
- [context-window-optimization.md](context-window-optimization.md) — Token management
- [resource-monitoring.md](resource-monitoring.md) — Monitor usage
- [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) — Local model RAM requirements
