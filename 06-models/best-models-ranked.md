# Best Models Ranked

**Last Updated**: 2026-04-06
**Confidence**: Verified (official guidance) + Community-reported
**Sources**:
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/start/onboarding (references "strongest latest-generation model")
- https://github.com/openclaw/openclaw (README — model note)

## Overview

OpenClaw works with 40+ model providers. This page summarizes the recommended models based on official docs guidance and community usage patterns, including a task-based routing decision matrix for cost optimization.

## Official Guidance

From the OpenClaw README and docs:
> "For the best experience and lower prompt-injection risk use the **strongest latest-generation model** available to you."

The onboarding docs recommend setting your primary to the strongest model you have access to, and using fallbacks for cost/latency-sensitive tasks.

---

## Recommended Primary Models (As of April 2026)

| Rank | Model | Provider | Notes |
|------|-------|----------|-------|
| 1 | `anthropic/claude-opus-4-6` | Anthropic | Strongest for complex agentic tasks; highest prompt-injection resistance |
| 2 | `anthropic/claude-sonnet-4-6` | Anthropic | Best balance of speed, cost, and capability; default in many setups |
| 3 | `openai/gpt-5.4` | OpenAI | Strong alternative; useful as fallback |
| 4 | `google/gemini-2.5-pro` | Google | Strong vision and long context; good fallback option |
| 5 | `openai/codex` (via OAuth) | OpenAI | Best for coding tasks; routes via ChatGPT/Codex subscription |

---

## Task-Type Decision Matrix

Not every task needs a frontier model. The community consensus is to match model tier to task complexity — this is one of the highest-leverage cost optimizations available.

| Task Type | Complexity | Recommended Model | Why |
|-----------|-----------|-------------------|-----|
| Architecture decisions, novel debugging | High | Claude Opus 4.6 (`$30/M`) | Maximum reasoning; highest prompt-injection resistance |
| Multi-file refactoring, PR reviews | High | Claude Opus 4.6 or Sonnet 4.6 | Needs full context understanding |
| Code generation, content writing | Medium | Claude Sonnet 4.6 (`$18/M`) or DeepSeek R1 (`$2.74/M`) | Good quality/cost ratio |
| Sub-agent workers in parallel tasks | Medium | DeepSeek R1 (`$2.74/M`) | ~10x cheaper than Opus; solid reasoning |
| Heartbeat check-ins (every 30 min) | Low | Gemini 2.5 Flash-Lite (`$0.50/M`) | 60x cheaper than Opus for lightweight status checks |
| Quick lookups, formatting, summaries | Low | DeepSeek V3.2 (`$0.53/M`) or Gemini Flash | Sub-$1/M; sufficient quality |
| Vision tasks | Any | Claude Sonnet 4.6 or Gemini 2.5 Pro | Both strong; Gemini has broader context |
| Local/private (no data egress) | Any | `ollama/llama3.2` or `ollama/gemma2` | 100% local; zero API cost |

### Cost Savings from Model Routing

Community estimates for a typical power user with multi-model routing:

| Scenario | Single-model cost | Routed cost | Savings |
|----------|------------------|-------------|---------|
| Light user | ~$200/month | ~$70/month | ~65% |
| Power user | ~$943/month | ~$347/month | ~63% |
| Heavy user | ~$2,750/month | ~$1,000/month | ~64% |

---

## Community-Recommended Setup (Most Common)

**Basic setup** (speed + quality balance):
```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-5.4", "google/gemini-2.5-pro"],
      },
    },
  },
}
```

**Cost-optimized multi-tier setup** (community pattern from VelvetShark guide):
```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["deepseek/deepseek-r1", "groq/llama-3.3-70b-versatile"],
      },
    },
    list: [
      {
        id: "heavy",
        name: "Deep Work",
        model: {
          primary: "anthropic/claude-opus-4-6",
          fallbacks: ["openai/gpt-5.4"],
        },
      },
      {
        id: "heartbeat-agent",
        name: "Heartbeat",
        model: {
          primary: "google/gemini-2.5-flash-lite",  // ~$0.50/M
          fallbacks: ["deepseek/deepseek-v3"],
        },
      },
    ],
  },
}
```

---

## Model Selection Policy

From official docs:
- **Primary**: Set to the strongest latest-generation model available to you
- **Fallbacks**: Use for cost/latency-sensitive tasks and lower-stakes chat
- **Tool-enabled agents**: Avoid older/weaker model tiers (higher prompt-injection risk)
- **Heartbeat agents**: Always use a budget model; heartbeats fire frequently and rarely need frontier reasoning

---

## Specialty Models

| Use Case | Config Key | Recommended |
|----------|-----------|-------------|
| Image analysis | `agents.defaults.imageModel` | Falls back to primary if omitted |
| PDF processing | `agents.defaults.pdfModel` | Falls back to imageModel, then primary |
| Image generation | `agents.defaults.imageGenerationModel` | `fal/*`, `openai/*`, `google/*` |
| Music generation | `agents.defaults.musicGenerationModel` | `google/*`, `minimax/*` |
| Video generation | `agents.defaults.videoGenerationModel` | `qwen/*`, `runway/*` |

---

## Which Model for Which Channel?

Pairing heavier models with higher-value channels is a practical pattern:

| Channel | Suggested Model Tier | Rationale |
|---------|---------------------|-----------|
| Primary chat (Telegram/WhatsApp) | Sonnet or Opus | High-value personal interactions |
| Work channel (Slack/Teams) | Opus | Professional output quality matters |
| Discord group | Sonnet | Volume can be high; Sonnet is cost-effective |
| Automated webhooks/cron | Flash-Lite or DeepSeek | No human in the loop; cost-optimize |
| Heartbeat agent | Flash-Lite | Runs constantly; must be cheap |

---

## Local Models

For local/private setups, OpenClaw supports:
- **Ollama** — `ollama/<model-name>` — easiest local setup (as of v2026.4.7, vision capabilities are auto-detected for Ollama models)
- **vLLM** — for high-throughput local inference
- **SGLang** — another local inference option

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "ollama/llama3.2",
        fallbacks: ["anthropic/claude-sonnet-4-6"],  // cloud fallback
      },
    },
  },
}
```

**New in v2026.4.7**: Ollama vision capability detection — OpenClaw now automatically detects whether a local Ollama model supports vision and enables the `image_analyze` tool accordingly.

---

## Free Options

OpenClaw supports scanning for free OpenRouter models:
```bash
openclaw models list --scan-openrouter-free
```

OpenRouter also offers an auto-router that dynamically selects a model based on prompt complexity:
```json5
// config entry — routes by complexity automatically
"openrouter/openrouter/auto": { alias: "Auto" }
```

---

## Switching Models Mid-Conversation

```bash
/model               # open picker in chat
/model list          # see available models
/model 3             # select by number
/model anthropic/claude-opus-4-6   # select by name
/model status        # see current model
```

---

## Related Topics
- [model-comparison.md](model-comparison.md) — Full provider comparison table
- [multi-model-setups.md](multi-model-setups.md) — Failover configuration
- [model-routing.md](model-routing.md) — Routing logic and auth profile rotation
- [local-vs-cloud.md](local-vs-cloud.md) — Local vs cloud tradeoffs
- [../03-optimal-setups/cost-optimization.md](../03-optimal-setups/cost-optimization.md) — Full cost reduction guide
- [../02-error-fixes/model-errors.md](../02-error-fixes/model-errors.md) — Model error fixes
