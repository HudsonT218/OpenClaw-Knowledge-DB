# Performance Tuning

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/model-failover
- https://docs.openclaw.ai/tools/skills

## Overview

Tips for improving response speed, reducing latency, and optimizing resource usage.

## Model Selection for Speed

| Model | Speed | Best For |
|-------|-------|---------|
| `groq/llama-3.3-70b-versatile` | Fastest (LPU inference) | Quick questions, notifications |
| `anthropic/claude-sonnet-4-6` | Fast | Balanced primary model |
| `openai/gpt-5.4` | Moderate | General use |
| `anthropic/claude-opus-4-6` | Slower | Complex reasoning, agentic tasks |
| `ollama/llama3.2` (CPU) | Slow | Privacy, budget |
| `ollama/llama3.2` (GPU) | Fast | Privacy + speed |

**Speed tier config example**:
```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",  // balanced
        fallbacks: [
          "groq/llama-3.3-70b-versatile",         // fast/cheap fallback
        ],
      },
    },
  },
}
```

## Session Stickiness for Cache Hits

Keep sessions alive longer to benefit from provider-side prompt caching:

- Don't use `/new` or `/reset` unless you need a fresh context
- Auth profile stays pinned per session — maximizes cache reuse
- Keep SOUL.md/AGENTS.md stable to avoid cache invalidation

## Reduce Skill Token Overhead

Only load skills that are relevant:

```json5
{
  agents: {
    defaults: {
      skills: ["github", "tasks"],   // explicit allowlist
    },
  },
}
```

Use gating to conditionally load skills:
```yaml
---
name: heavy-skill
openclaw:
  requires:
    env: ["ENABLE_HEAVY_SKILL"]
---
```

## Image Dimension Cap

Lower the image max dimension to reduce vision token usage:

```json5
{
  agents: {
    defaults: {
      imageMaxDimensionPx: 800,   // down from default 1200
    },
  },
}
```

## Failover Chain Optimization

Put your fastest/cheapest models last in the fallback chain:

```json5
{
  model: {
    primary: "anthropic/claude-opus-4-6",   // best quality
    fallbacks: [
      "anthropic/claude-sonnet-4-6",        // slightly faster
      "openai/gpt-5.4",                     // alternative
      "groq/llama-3.3-70b-versatile",       // fastest/cheapest last resort
    ],
  },
}
```

## Auth Profile Rotation for High Volume

Multiple API keys to distribute load and avoid rate limits:

```json5
{
  auth: {
    profiles: [
      { provider: "anthropic", id: "key1", type: "api_key" },
      { provider: "anthropic", id: "key2", type: "api_key" },
      { provider: "anthropic", id: "key3", type: "api_key" },
    ],
  },
}
```

OpenClaw round-robins oldest-first within each type.

## Node.js Performance

OpenClaw requires Node 24 (recommended). Node 24 includes performance improvements over Node 22. Ensure you're on Node 24:

```bash
node --version
# if not v24:
nvm install 24 && nvm use 24
```

## Gateway Resource Usage

For low-RAM deployments:

```bash
# Limit Node.js heap size (if running manually)
NODE_OPTIONS="--max-old-space-size=512" openclaw gateway start
```

## Local Model Performance (Ollama)

```bash
# Keep model in memory between requests (no reload overhead)
export OLLAMA_KEEP_ALIVE=24h

# Use GPU if available (set in Ollama config)
# Verify GPU is being used:
ollama ps    # shows running models and GPU/CPU usage
```

## Monitor Performance

```bash
# Live metrics
openclaw logs --follow | grep -i "latency\|ms\|token\|cache"

# Session token usage
/status   # in chat
```

## Related Topics
- [software-config.md](software-config.md) — Full config examples
- [hardware-recommendations.md](hardware-recommendations.md) — Hardware guide
- [../05-memory-optimization/caching-strategies.md](../05-memory-optimization/caching-strategies.md) — Caching
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Model speed comparison
