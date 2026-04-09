# Model Routing

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/model-failover
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/concepts/multi-agent

## Overview

This page explains the exact logic OpenClaw uses to select and route between models and auth profiles.

## Model Selection Order

OpenClaw selects models in this priority:

1. **Current session model** (set by `/model` or session override)
2. **Configured fallbacks** — `agents.defaults.model.fallbacks` in order
3. **Configured primary** — `agents.defaults.model.primary` at end (when run started from an override)

Inside each candidate, OpenClaw attempts **auth profile rotation** before advancing to the next model.

## Auth Profile Rotation Order

Within a single provider/model candidate:

1. **Explicit config order** — `auth.order[provider]` (if set)
2. **Configured profiles** — `auth.profiles` filtered by provider
3. **Stored profiles** — entries in `auth-profiles.json` for the provider

**Within each group, ordering is**:
- OAuth profiles first (before API keys)
- Then sorted by `lastUsed` (oldest first = round-robin)
- Cooldown/disabled profiles moved to end (ordered by soonest expiry)

## Session Stickiness

OpenClaw **pins the chosen auth profile per session** for cache efficiency:

- Does NOT rotate on every request
- Pinned profile reused until:
  - Session reset (`/new` or `/reset`)
  - Compaction completes (compaction count increments)
  - Profile enters cooldown or is disabled

**Auto-pinned vs User-pinned**:
- Auto-pinned: treated as preference — can rotate to another profile on rate limits/timeouts
- User-pinned (via `/model ...@<profileId>`): locked to that profile; if it fails, OpenClaw moves to next model candidate instead of switching profiles

## Full Runtime Flow

For a normal text run:

```
Resolve session model
    ↓
Build candidate chain: [session model, ...fallbacks]
    ↓
Try current provider with auth profile rotation
    ↓ (if provider exhausted with failover-worthy error)
Persist fallback override to session
    ↓
Retry with next model candidate
    ↓ (if failed)
Roll back only fallback-owned session fields
    ↓
If ALL candidates fail:
    Throw FallbackSummaryError (per-attempt detail + soonest cooldown expiry)
```

## Failover-Worthy Errors

Errors that trigger model fallback (vs errors that halt):
- Rate limit errors (429)
- Auth failures (401)
- Provider timeouts
- Model unavailable

## Allowlist Routing

When `agents.defaults.models` is set, it becomes the **allowlist and catalog**:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": { alias: "Sonnet" },
        "openai/gpt-5.4": { alias: "GPT", description: "Fast fallback" },
      },
    },
  },
}
```

- `/model list` shows only models in this allowlist
- Session overrides selecting an unlisted model are rejected with "Model is not allowed"
- Clear the allowlist to allow any model: `openclaw config unset agents.defaults.models`

## Per-Agent Routing

Each agent in `agents.list` can override the default model:

```json5
{
  agents: {
    defaults: {
      model: { primary: "anthropic/claude-sonnet-4-6" },
    },
    list: [
      {
        id: "fast-agent",
        model: {
          primary: "groq/llama-3.3-70b-versatile",
          fallbacks: ["anthropic/claude-sonnet-4-6"],
        },
      },
    ],
  },
}
```

## Model Bindings in Multi-Agent

Inbound messages are routed to agents via bindings. The agent that receives the message uses its configured model:

```json5
{
  agents: {
    list: [
      {
        id: "work",
        bindings: [{ channel: "telegram", account: "work-bot" }],
        model: { primary: "anthropic/claude-opus-4-6" },
      },
      {
        id: "casual",
        bindings: [{ channel: "telegram", account: "personal-bot" }],
        model: { primary: "openai/gpt-5.4" },
      },
    ],
  },
}
```

## Switching Models in Chat

| Command | Effect |
|---------|--------|
| `/model` | Open model picker |
| `/model list` | List available models |
| `/model 3` | Select by number |
| `/model anthropic/claude-opus-4-6` | Select by full name |
| `/model status` | Show current model and auth profile |

**Switching behavior**:
- If agent is idle: next run uses new model immediately
- If run is active: switch is marked pending, takes effect at clean retry point
- If tool activity has already started: switch is pending until tool activity completes

---

## Model Selection Flowchart

Use this decision tree to pick the right model and routing strategy for your use case:

```
START: What is your primary requirement?
│
├── PRIVACY (no data leaves my machine)
│   └── Use: ollama/* or vllm/*
│       With no cloud fallbacks
│
├── COST (minimize API spend)
│   ├── High volume background tasks?
│   │   └── Use: deepseek/deepseek-v3.2 or google/gemini-2.5-flash-lite
│   ├── Mix of simple + complex tasks?
│   │   └── Use two-tier routing:
│   │       Primary: ollama/llama3.2 or deepseek/deepseek-v3.2
│   │       Fallback: anthropic/claude-sonnet-4-6
│   └── General use, cost-aware?
│       └── Use: anthropic/claude-sonnet-4-6 (not Opus)
│
├── SPEED (sub-second responses)
│   └── Use: groq/llama-3.3-70b-versatile
│       Fallback: google/gemini-2.5-flash
│
├── QUALITY (best reasoning, no cost limit)
│   └── Use: anthropic/claude-opus-4-6
│       Fallback: openai/gpt-5.4
│
├── CONTEXT (very long documents)
│   └── Use: google/gemini-2.5-pro (1M token context)
│       Fallback: anthropic/claude-opus-4-6 (200k)
│
├── CODING (agentic code generation)
│   ├── Complex multi-file?
│   │   └── Use: anthropic/claude-opus-4-6 or anthropic/claude-sonnet-4-6
│   └── Routine generation / completion?
│       └── Use: openai/gpt-5.4 or deepseek/deepseek-r1
│
├── RESEARCH (live web search)
│   └── Use: perplexity/sonar-pro
│       Fallback: anthropic/claude-sonnet-4-6 + search skill
│
└── RESILIENCE (maximize uptime, don't care about cost)
    └── Use: openrouter/auto as fallback
        Chains through all available providers automatically
```

---

## Practical Routing Configs

### Config 1: Standard Personal Assistant

The most common setup — quality primary with resilient fallback chain:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: [
          "openai/gpt-5.4",
          "google/gemini-2.5-pro",
          "deepseek/deepseek-v3.2",
        ],
      },
    },
  },
}
```

### Config 2: Cost-Optimized (Budget Conscious)

Routes to cheapest capable model first, escalates only on failure:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "deepseek/deepseek-v3.2",        // ~$0.53/M
        fallbacks: [
          "google/gemini-2.5-flash",              // ~$1.50/M
          "anthropic/claude-sonnet-4-6",          // ~$18/M — last resort
        ],
      },
    },
  },
}
```

### Config 3: Two-Tier (Local Primary, Cloud Quality Fallback)

Handles 80% of requests locally; escalates to cloud for complex tasks or when local fails:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "ollama/llama3.2",
        fallbacks: [
          "deepseek/deepseek-v3.2",
          "anthropic/claude-sonnet-4-6",
        ],
      },
    },
    list: [
      {
        id: "main",
        model: {
          primary: "anthropic/claude-sonnet-4-6",  // main agent gets cloud quality
        },
      },
      {
        id: "heartbeat",
        model: {
          primary: "ollama/llama3.2",              // heartbeat stays local/free
          fallbacks: ["google/gemini-2.5-flash-lite"],
        },
      },
    ],
  },
}
```

### Config 4: Speed-First (Sub-Agent Workflows)

For pipelines where latency matters most:

```json5
{
  agents: {
    list: [
      {
        id: "router-agent",
        model: {
          primary: "groq/llama-3.3-70b-versatile",  // fastest TTFT
          fallbacks: ["google/gemini-2.5-flash"],
        },
      },
      {
        id: "reasoning-agent",
        model: {
          primary: "anthropic/claude-sonnet-4-6",
          fallbacks: ["openai/gpt-5.4"],
        },
      },
    ],
  },
}
```

### Config 5: Privacy-Hardened (No Cloud Fallback)

Ensures data never leaves your machine, even on failure:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "ollama/llama3.2",
        fallbacks: [
          "ollama/mistral",       // local fallback 1
          "ollama/codellama",     // local fallback 2 (no cloud)
        ],
      },
    },
  },
}
```

### Config 6: OpenRouter Auto (Maximum Resilience)

For users who want automatic provider selection without manual chain maintenance:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: [
          "openai/gpt-5.4",
          "openrouter/auto",   // auto-routes to best available across 200+ models
        ],
      },
    },
  },
}
```

OpenRouter's Auto Exacto (March 2026) optimizes provider ordering for tool-calling requests automatically, reducing tool-call error rates by up to 88%.

---

## ClawRouter: Third-Party Agent-Native Router

**GitHub**: https://github.com/BlockRunAI/ClawRouter

Community project providing sub-1ms routing decisions for OpenClaw with:
- 41+ models supported
- USDC payments on Base and Solana via x402
- Designed specifically for OpenClaw's agent-native workloads

Note: Third-party project; review before using in production.

---

## GitHub Issues: Planned Routing Improvements

Two significant routing features are tracked as GitHub issues (open as of April 2026):

- **Issue #4658**: Intelligent model routing based on query complexity — automatic pre-routing tier that estimates task complexity and selects a model tier before the primary agent runs.
- **Issue #6421**: Two-Tier Model Routing for Task-Based Intelligence Delegation — formalize heartbeat/background agents using lightweight models, main agents using premium models, configurable per task type.

These are community-requested features. Workaround: use per-agent model configs (as shown in Config 3 above) to achieve similar behavior today.

---

## Related Topics
- [multi-model-setups.md](multi-model-setups.md) — Configuration examples
- [best-models-ranked.md](best-models-ranked.md) — Which models to use
- [model-comparison.md](model-comparison.md) — Provider latency and cost data
- [local-vs-cloud.md](local-vs-cloud.md) — Hybrid setup patterns
- [../02-error-fixes/model-errors.md](../02-error-fixes/model-errors.md) — Error fixes
