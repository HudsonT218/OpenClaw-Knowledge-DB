# Performance Errors

**Last Updated**: 2026-04-08
**Confidence**: Verified (gateway behavior) + Community-reported (thresholds and workarounds)
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/gateway/configuration

## Overview

Performance errors in OpenClaw fall into four categories: slow response times, high memory usage, rate limit throttling, and timeout/abort conditions. This document covers the diagnosis and resolution of each.

---

## Error: Slow Response Times

**Symptom**: Agent takes 20-60+ seconds to reply to simple messages.

**Common causes and fixes**:

### Cause 1: Using an oversized model for the task

```json5
// Bad: using Opus for every message
{
  agents: { defaults: { model: { primary: "anthropic/claude-opus-4-6" } } }
}

// Better: tiered routing
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["groq/llama-3.3-70b-versatile"],
      },
    },
  },
}
```

Groq's LPU inference is typically the fastest available option for quick tasks.

### Cause 2: Large context window from session history

Check session size:
```bash
/status   # in chat -- shows token counts
openclaw sessions stats
```

If sessions are growing large, compact or reset:
```bash
openclaw sessions compact <session-id>
openclaw sessions reset <session-id>   # clears history entirely
```

Configure auto-compaction limits in config:
```json5
{
  agents: {
    defaults: {
      maxContextTokens: 40000,   // trigger compaction when exceeded
    },
  },
}
```

### Cause 3: Skills loading too many tokens

Each active skill adds tokens to every prompt. Audit skill usage:
```bash
openclaw skills list
openclaw status   # shows token usage breakdown
```

Disable unused skills or use per-agent skill scoping:
```json5
{
  agents: {
    list: [
      {
        id: "quick-chat",
        skills: [],   // no skills -- minimal prompt overhead
      },
    ],
  },
}
```

### Cause 4: Images in context

Large images dramatically increase input token count. Cap image resolution:
```json5
{
  agents: {
    defaults: {
      imageMaxDimensionPx: 800,  // down from default 1200
    },
  },
}
```

---

## Error: High RAM / Memory Usage

**Symptom**: Gateway process consuming 1-4+ GB RAM; system slowing down.

**Diagnosis**:
```bash
# Check gateway process memory
openclaw status --all

# Check session sizes
openclaw sessions stats
```

**Fixes**:

### Prune old sessions
```bash
# Delete sessions older than 30 days
openclaw sessions prune --older-than 30d

# Or more aggressively
openclaw sessions prune --older-than 7d
```

### Compact large sessions
```bash
openclaw sessions list   # find large sessions
openclaw sessions compact <session-id>
```

### Reduce concurrent agent load

If you have many agents, set some to lazy-start (load only when a message arrives):
```json5
{
  agents: {
    list: [
      {
        id: "rarely-used",
        lazyStart: true,
      },
    ],
  },
}
```

### Restart the gateway periodically

For long-running instances, a scheduled weekly restart clears accumulated memory:
```bash
# Cron job: restart gateway every Sunday at 3am
openclaw cron add --id "weekly-restart" --schedule "0 3 * * 0" \
  --command "openclaw gateway restart --graceful"
```

---

## Error: Rate Limit / Throttling (429 Too Many Requests)

**Symptom**: Responses fail with rate limit errors; logs show `429` or `RateLimitError`.

**Cause**: Too many requests to a single model provider in a short window.

**Fix 1: Add fallback providers**

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: [
          "openai/gpt-4o",
          "google/gemini-2.0-flash",
          "groq/llama-3.3-70b-versatile",
        ],
      },
    },
  },
}
```

OpenClaw automatically tries fallbacks on 429 errors. The failed provider enters a cooldown period.

**Fix 2: View and clear cooldowns**

```bash
# Check current cooldown state
openclaw auth cooldowns

# Clear a specific cooldown manually
openclaw auth cooldowns clear anthropic:default
```

**Fix 3: Add multiple auth profiles for the same provider**

Distribute load across multiple API keys:
```json5
{
  auth: {
    profiles: [
      { id: "anthropic-1", provider: "anthropic", apiKey: "$ANTHROPIC_KEY_1" },
      { id: "anthropic-2", provider: "anthropic", apiKey: "$ANTHROPIC_KEY_2" },
    ],
    order: {
      anthropic: ["anthropic-1", "anthropic-2"],  // round-robin
    },
  },
}
```

**Fix 4: Reduce heartbeat frequency**

If heartbeats are triggering rate limits:
```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "4h",   // increase interval
      },
    },
  },
}
```

---

## Error: Request Timeout / Agent Not Responding

**Symptom**: Request starts but never completes; gateway logs show timeout after 60-120 seconds.

**In-chat abort**:
```
/abort   # abort current run
/stop    # stop the agent
```

**CLI abort**:
```bash
openclaw sessions list
openclaw sessions abort <session-id>
```

**Cause: Model provider latency**

Some providers (especially for large models) can take 30-90 seconds for complex tasks. If timeouts are consistent:
1. Switch to a faster primary model
2. Add a fast fallback (Groq is recommended)
3. Break the task into smaller requests

**Cause: Network connectivity**

```bash
# Test model connectivity directly
openclaw models test anthropic/claude-sonnet-4-6

# Run full diagnostics
openclaw doctor
```

---

## Error: Gateway Consuming High CPU

**Symptom**: `openclaw gateway` process at 80-100% CPU sustained.

**Common causes**:

| Cause | Diagnosis | Fix |
|-------|-----------|-----|
| Runaway cron job | `openclaw cron history` | Disable the job: `openclaw cron disable <id>` |
| Stuck session | `openclaw sessions list` | Abort: `openclaw sessions abort <id>` |
| Heartbeat storm | Check heartbeat logs | Increase `heartbeat.every` interval |
| Log file growth | Check `/tmp/openclaw/` | Rotate logs; use `openclaw logs --export` |

```bash
# Graceful restart to clear stuck state
openclaw gateway restart --graceful

# Full restart if graceful doesn't work
openclaw gateway stop && openclaw gateway start
```

---

## Error: Canvas / Control UI Slow to Load

**Symptom**: Dashboard at `localhost:18789` is sluggish or takes 10+ seconds to load.

**Fixes**:
1. Use a Chromium-based browser (better WebSocket performance than Safari)
2. Check if the gateway is CPU/memory constrained (see above)
3. Reduce session history displayed by pruning old sessions
4. If using a custom UI, ensure it is a production build (not dev server)

---

## Performance Benchmarking

Use these commands to baseline and track performance:

```bash
# Response time per model
openclaw models test anthropic/claude-sonnet-4-6
openclaw models test groq/llama-3.3-70b-versatile

# Session stats (find large sessions)
openclaw sessions stats

# Check current token usage
openclaw status --all
```

---

## Related Topics

- [../03-optimal-setups/performance-tuning.md](../03-optimal-setups/performance-tuning.md) — Proactive tuning
- [../05-memory-optimization/context-window-optimization.md](../05-memory-optimization/context-window-optimization.md) — Token management
- [../06-models/model-routing.md](../06-models/model-routing.md) — Failover and routing
- [runtime-errors.md](runtime-errors.md) — General runtime errors
- [model-errors.md](model-errors.md) — Model-specific errors
