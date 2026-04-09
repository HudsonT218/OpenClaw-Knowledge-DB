# Cost Optimization

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/providers
- https://docs.openclaw.ai/concepts/models
- https://openclaw.ai (community discussion)

## Overview

OpenClaw's multi-provider architecture gives you powerful tools for controlling AI costs. This page covers model selection for cost efficiency, failover strategies, token reduction techniques, subscription routing, and free-tier approaches.

---

## Understanding What Drives Cost

OpenClaw costs come from three main sources:

1. **LLM API calls** — billed per input + output token by cloud providers
2. **Tool calls** — some tools (image generation, TTS, STT, video) add separate API costs
3. **Context window size** — larger sessions = more input tokens on every message

Optimizing all three is possible within OpenClaw's configuration.

---

## Model Cost Reference

Approximate costs (check provider dashboards for current pricing):

| Model | Provider | Input ($/1M tokens) | Output ($/1M tokens) | Notes |
|-------|----------|--------------------|--------------------|-------|
| `claude-haiku-3-5` | Anthropic | ~$0.80 | ~$4.00 | Cheapest Anthropic; great for simple tasks |
| `claude-sonnet-4-6` | Anthropic | ~$3.00 | ~$15.00 | Best Anthropic value for complex tasks |
| `claude-opus-4-6` | Anthropic | ~$15.00 | ~$75.00 | Reserve for hardest tasks only |
| `gpt-4o-mini` | OpenAI | ~$0.15 | ~$0.60 | Very cheap; good for short tasks |
| `gpt-4o` | OpenAI | ~$2.50 | ~$10.00 | Good all-purpose OpenAI model |
| `gpt-5.4` | OpenAI | ~$10.00 | ~$30.00 | Premium; for complex reasoning |
| `gemini-2.0-flash` | Google | ~$0.075 | ~$0.30 | Cheapest quality option |
| `gemini-2.5-pro` | Google | ~$1.25 | ~$10.00 | High quality at moderate cost |
| `llama-3.3-70b-versatile` | Groq | ~$0.59 | ~$0.79 | Very fast + cheap |
| `deepseek-chat` | DeepSeek | ~$0.27 | ~$1.10 | Excellent value, strong quality |
| `llama3.2` | Ollama | Free | Free | Local; hardware cost only |

> **Note**: Prices change frequently. Always verify at the provider's pricing page. These figures are approximate as of early 2026.

---

## Strategy 1: Use Cheap Models for Routine Tasks

### Tiered Model Routing

The most effective cost strategy: use cheap models for simple tasks, expensive models only when needed.

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-haiku-3-5",  // cheap default
        fallbacks: [
          "openai/gpt-4o-mini",
          "groq/llama-3.3-70b-versatile",
        ],
      },
    },
    list: [
      {
        id: "deep-work",
        description: "Complex analysis, writing, and reasoning tasks",
        model: {
          primary: "anthropic/claude-sonnet-4-6",
          fallbacks: ["openai/gpt-5.4"],
        },
      },
      {
        id: "quick-tasks",
        description: "Short answers, lookups, simple questions",
        model: {
          primary: "openai/gpt-4o-mini",
          fallbacks: ["groq/llama-3.3-70b-versatile"],
        },
      },
    ],
  },
}
```

### In-Chat Model Switching

Teach yourself to switch models per task:
```
/model 1          # switch to cheap model for this conversation
/model sonnet     # switch to Sonnet for complex work
/model status     # check what you're on
```

---

## Strategy 2: Subscription Routing (Zero API Cost)

If you already pay for ChatGPT Plus, GitHub Copilot, or Claude Pro, you can route through those subscriptions at no additional API cost.

```bash
# Set up during onboarding
openclaw onboard openai    # connects ChatGPT Plus subscription
openclaw onboard           # interactive wizard shows all options
```

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "openai/gpt-5.4",    // routes via ChatGPT Plus OAuth
        fallbacks: [
          "anthropic/claude-sonnet-4-6",  // routes via Claude Pro OAuth
          "github-copilot/gpt-4o",        // routes via Copilot subscription
        ],
      },
    },
  },
}
```

### Subscription + API Hybrid

Use subscriptions as primary (free), fall back to API when rate-limited:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "openai/gpt-5.4",           // ChatGPT Plus — free via subscription
        fallbacks: [
          "openai/gpt-5.4@openai:api-key",   // Same model, API key fallback
          "groq/llama-3.3-70b-versatile",    // Very cheap paid fallback
        ],
      },
    },
  },
}
```

> **Note**: Subscription routing is subject to the provider's rate limits and fair-use policies. Heavy usage may be rate-limited.

---

## Strategy 3: Local Models (Zero Cloud Cost)

For privacy-sensitive or high-volume workloads, local models via Ollama, vLLM, or SGLang eliminate API costs entirely.

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "ollama/llama3.2",
        fallbacks: [
          "ollama/mistral",
          "anthropic/claude-haiku-3-5",  // cloud fallback only when local fails
        ],
      },
    },
  },
}
```

### Recommended Local Models by Use Case

| Use Case | Model | Size | Quality |
|----------|-------|------|---------|
| General chat | `llama3.2` | 3B / 7B | Good |
| General chat (better) | `llama3.1:8b` | 8B | Very good |
| Coding | `qwen2.5-coder:7b` | 7B | Very good |
| Long context | `gemma3:9b` | 9B | Good |
| Fast lightweight | `phi4-mini` | 3.8B | Moderate |
| Best quality local | `llama3.3:70b` | 70B | Excellent (needs 40GB+ VRAM) |

See [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) for full local setup guide.

---

## Strategy 4: Token Reduction

Every token saved reduces cost. These settings have the most impact:

### Image Size Reduction

Images are expensive. Downscale before sending to models:

```json5
{
  agents: {
    defaults: {
      imageMaxDimensionPx: 800,   // default is larger; 800px is usually enough
    },
  },
}
```

### Limit Skills Per Agent

Each skill adds tokens to every request. Only load relevant skills:

```json5
{
  agents: {
    list: [
      {
        id: "coding",
        skills: ["github", "git"],      // only coding skills
      },
      {
        id: "personal",
        skills: ["obsidian", "calendar"],  // only personal skills
      },
    ],
  },
}
```

### Conditional Skill Loading

Use `openclaw.requires.env` in SKILL.md to gate skills:

```markdown
---
openclaw.requires.env: GITHUB_TOKEN
---
# GitHub Skill
...
```

If `GITHUB_TOKEN` is not set, this skill is skipped entirely — no tokens consumed.

### Session Compaction

OpenClaw auto-compacts long sessions. Don't disable this:

```json5
{
  agents: {
    defaults: {
      // Do NOT set sessionCompaction: false — this increases costs significantly
    },
  },
}
```

Use `/new` to start fresh sessions when switching tasks. Shorter sessions = lower per-message token counts.

---

## Strategy 5: Free Tier Models

### OpenRouter Free Tier

OpenRouter provides access to some models with no cost:

```bash
# Scan for currently available free models
openclaw models list --scan-openrouter-free
```

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "openrouter/meta-llama/llama-3.1-8b-instruct:free",
        fallbacks: [
          "groq/llama-3.3-70b-versatile",
        ],
      },
    },
  },
}
```

> **Note**: Free models on OpenRouter have rate limits and may have availability gaps. Use as a primary for low-priority agents only.

### Groq Free Tier

Groq offers a generous free tier with fast inference:

```json5
{
  agents: {
    list: [
      {
        id: "quick",
        model: {
          primary: "groq/llama-3.3-70b-versatile",  // fast + cheap
        },
      },
    ],
  },
}
```

---

## Strategy 6: Intelligent Fallback Ordering

Order fallbacks to minimize cost while maintaining quality:

```json5
{
  model: {
    primary: "anthropic/claude-haiku-3-5",      // cheapest first
    fallbacks: [
      "openai/gpt-4o-mini",                     // still cheap
      "groq/llama-3.3-70b-versatile",           // very cheap + fast
      "anthropic/claude-sonnet-4-6",            // quality fallback
      "openai/gpt-5.4",                         // expensive last resort
    ],
  },
}
```

Failover triggers on:
- API errors (rate limits, server errors)
- Timeout exceeded
- Context window exceeded (switches to model with larger window)

---

## Monitoring Your Costs

### In-Chat Token Check

```
/status    # shows token count for current session
```

### Logs

```bash
# Check token usage in logs
openclaw logs | grep -i "token\|usage\|cost"
```

### Per-Provider Dashboards

Monitor actual spend at provider dashboards:
- Anthropic: https://console.anthropic.com/usage
- OpenAI: https://platform.openai.com/usage
- Google: https://console.cloud.google.com/billing
- Groq: https://console.groq.com/usage
- OpenRouter: https://openrouter.ai/activity

---

## Cost Optimization Checklist

- [ ] Are you using subscription routing for models you already pay for?
- [ ] Is your default model the cheapest option that meets your needs?
- [ ] Are expensive models (Opus, GPT-5.4) only in fallbacks, not as primary?
- [ ] Is `imageMaxDimensionPx` set to 800 or lower?
- [ ] Are skills limited per-agent to only what's needed?
- [ ] Are you using `/new` to start fresh sessions when switching tasks?
- [ ] For high-volume repetitive tasks, have you considered a local model?
- [ ] Is session compaction enabled (it should be by default)?

---

## Example: Minimal Cost Config

A configuration optimized for minimum API spend while retaining quality fallbacks:

```json5
{
  agents: {
    defaults: {
      imageMaxDimensionPx: 800,
      model: {
        primary: "openai/gpt-5.4",           // ChatGPT Plus subscription (free)
        fallbacks: [
          "anthropic/claude-sonnet-4-6",     // Claude Pro subscription (free)
          "openai/gpt-4o-mini",              // ~$0.15/1M input — near-zero cost
          "groq/llama-3.3-70b-versatile",   // ~$0.59/1M input — very cheap
          "ollama/llama3.2",                 // free (local)
        ],
      },
    },
  },
}
```

---

## Related Topics
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Model rankings
- [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) — Local model setup
- [../06-models/multi-model-setups.md](../06-models/multi-model-setups.md) — Failover configuration
- [../05-memory-optimization/context-window-optimization.md](../05-memory-optimization/context-window-optimization.md) — Token reduction
