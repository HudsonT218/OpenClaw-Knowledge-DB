# Performance Tuning

**Last Updated**: 2026-04-09 (Cycle 18 — fixed bare model: block; flagged gateway.http/sessionsDir/lazyStart as Unconfirmed)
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
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-6",   // best quality
        fallbacks: [
          "anthropic/claude-sonnet-4-6",        // slightly faster
          "openai/gpt-5.4",                     // alternative
          "groq/llama-3.3-70b-versatile",       // fastest/cheapest last resort
        ],
      },
    },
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

---

## Connection and Network Tuning

### Gateway HTTP Keep-Alive

> **Unconfirmed**: The `gateway.http.keepAliveTimeoutMs` and `gateway.http.headersTimeoutMs` fields below are not present in the verified config schema (`openclaw config schema`). They may exist as undocumented advanced settings or may have been removed in a recent release. Verify with `openclaw config schema | jq '.properties.gateway'` before relying on them.

For high-throughput webhook integrations, keep-alive tuning may be available:

```json5
{
  gateway: {
    // Unconfirmed — verify with: openclaw config schema | jq '.properties.gateway'
    http: {
      keepAliveTimeoutMs: 30000,   // 30 second keep-alive
      headersTimeoutMs: 35000,     // slightly longer than keep-alive
    },
  },
}
```

### TLS Termination

Do TLS termination at a reverse proxy (nginx, Caddy, Traefik) rather than in the gateway. The gateway handles TLS in Node.js by default, which is less efficient:

```nginx
# nginx handles TLS; forwards plain HTTP to gateway
upstream openclaw {
    server 127.0.0.1:18789;
    keepalive 32;   # keep 32 connections open to gateway
}

server {
    listen 443 ssl http2;
    location / {
        proxy_pass http://openclaw;
        proxy_http_version 1.1;
        proxy_set_header Connection "";   # enables keep-alive
    }
}
```

---

## Disk I/O Optimization

### Session Storage Location

Session history is read/written on every message. Moving sessions to a fast SSD may improve latency.

> **Unconfirmed**: `gateway.sessionsDir` is not present in the verified config schema. Use `OPENCLAW_STATE_DIR` environment variable (confirmed) to redirect the entire state directory, which includes sessions. Alternatively verify `gateway.sessionsDir` with `openclaw config schema | jq '.properties.gateway'`.

```bash
# Confirmed: redirect entire state dir (includes sessions) via env var
export OPENCLAW_STATE_DIR=/fast-ssd/openclaw/state
```

```json5
{
  // Unconfirmed — verify with: openclaw config schema | jq '.properties.gateway'
  gateway: {
    sessionsDir: "/fast-ssd/openclaw/sessions",
  },
}
```

### Workspace on Fast Storage

If the agent reads many workspace files during inference, workspace location matters:

```json5
{
  agents: {
    defaults: {
      workspace: "/fast-ssd/openclaw/workspace",
    },
  },
}
```

---

## Startup and Cold-Start Performance

### Daemon Mode (vs. On-Demand)

Always run OpenClaw in daemon mode for consistent performance:

```bash
openclaw onboard --install-daemon   # installs as system daemon
```

This avoids cold-start delays when the first message arrives.

### Lazy vs. Eager Agent Loading

> **Unconfirmed**: The `lazyStart` field is not present in the verified config schema. It may exist as an undocumented option or may have been renamed. Verify with `openclaw config schema | jq '.properties.agents.properties.list.items'` before relying on it.

For multi-agent setups, agents not in use can remain dormant (if this field is supported):

```json5
{
  agents: {
    list: [
      {
        id: "always-on",
        lazyStart: false,   // Unconfirmed field — verify with config schema
      },
      {
        id: "rarely-used",
        lazyStart: true,    // Unconfirmed field — verify with config schema
      },
    ],
  },
}
```

---

## Benchmarking Your Setup

Use these commands to measure baseline performance and track improvements:

```bash
# Measure model response latency
time openclaw agent send --agent main "What is 2+2?"

# Test multiple models
for model in "anthropic/claude-sonnet-4-6" "groq/llama-3.3-70b-versatile" "openai/gpt-4o-mini"; do
  echo "Testing $model..."
  time openclaw models test "$model"
done

# Check session sizes
openclaw sessions stats

# Full status snapshot
openclaw status --all
```

---

## Performance Tuning Checklist

| Area | Action | Impact |
|------|--------|--------|
| Model | Use Groq as fallback for fast responses | High |
| Model | Use Haiku for simple queries | High |
| Context | Compact sessions when > 40k tokens | High |
| Skills | Only load skills each agent needs | Medium |
| Images | Cap at 800px (`imageMaxDimensionPx`) | Medium |
| Auth | Multiple API keys for round-robin | Medium |
| Node.js | Set heap limit with `NODE_OPTIONS` | Low |
| Network | TLS at nginx, not gateway | Low |
| Disk | Sessions on fast SSD | Low |
| Startup | Daemon mode, primary agents eager-loaded | Medium |

---

## Related Topics
- [software-config.md](software-config.md) — Full config examples
- [hardware-recommendations.md](hardware-recommendations.md) — Hardware guide
- [monitoring-and-observability.md](monitoring-and-observability.md) — Health monitoring
- [../05-memory-optimization/caching-strategies.md](../05-memory-optimization/caching-strategies.md) — Caching
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Model speed comparison
- [../02-error-fixes/performance-errors.md](../02-error-fixes/performance-errors.md) — Performance troubleshooting
