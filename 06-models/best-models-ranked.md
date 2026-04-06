# Best Models Ranked

**Last Updated**: 2026-04-06
**Confidence**: Verified (official guidance) + Community-reported
**Sources**:
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/start/onboarding (references "strongest latest-generation model")
- https://github.com/openclaw/openclaw (README — model note)

## Overview

OpenClaw works with 40+ model providers. This page summarizes the recommended models based on official docs guidance and community usage patterns.

## Official Guidance

From the OpenClaw README and docs:
> "For the best experience and lower prompt-injection risk use the **strongest latest-generation model** available to you."

The onboarding docs recommend setting your primary to the strongest model you have access to, and using fallbacks for cost/latency-sensitive tasks.

## Recommended Primary Models (As of April 2026)

| Rank | Model | Provider | Notes |
|------|-------|----------|-------|
| 1 | `anthropic/claude-opus-4-6` | Anthropic | Strongest for complex agentic tasks; highest prompt-injection resistance |
| 2 | `anthropic/claude-sonnet-4-6` | Anthropic | Best balance of speed, cost, and capability; default in many setups |
| 3 | `openai/gpt-5.4` | OpenAI | Strong alternative; useful as fallback |
| 4 | `google/gemini-2.5-pro` | Google | Strong vision and long context; good fallback option |
| 5 | `openai/codex` (via OAuth) | OpenAI | Best for coding tasks; routes via ChatGPT/Codex subscription |

## Community-Recommended Setup (Most Common)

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

## Model Selection Policy

From official docs:
- **Primary**: Set to the strongest latest-generation model available to you
- **Fallbacks**: Use for cost/latency-sensitive tasks and lower-stakes chat
- **Tool-enabled agents**: Avoid older/weaker model tiers (higher prompt-injection risk)

## Specialty Models

| Use Case | Config Key | Recommended |
|----------|-----------|-------------|
| Image analysis | `agents.defaults.imageModel` | Falls back to primary if omitted |
| PDF processing | `agents.defaults.pdfModel` | Falls back to imageModel, then primary |
| Image generation | `agents.defaults.imageGenerationModel` | `fal/*`, `openai/*`, `google/*` |
| Music generation | `agents.defaults.musicGenerationModel` | `google/*`, `minimax/*` |
| Video generation | `agents.defaults.videoGenerationModel` | `qwen/*`, `runway/*` |

## Local Models

For local/private setups, OpenClaw supports:
- **Ollama** — `ollama/<model-name>` — easiest local setup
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

## Free Options

OpenClaw supports scanning for free OpenRouter models:
```bash
openclaw models list --scan-openrouter-free
```

## Switching Models Mid-Conversation

```bash
/model               # open picker in chat
/model list          # see available models
/model 3             # select by number
/model anthropic/claude-opus-4-6   # select by name
/model status        # see current model
```

## Related Topics
- [model-comparison.md](model-comparison.md) — Full provider comparison
- [multi-model-setups.md](multi-model-setups.md) — Failover configuration
- [model-routing.md](model-routing.md) — Routing logic
- [local-vs-cloud.md](local-vs-cloud.md) — Local vs cloud tradeoffs
- [../02-error-fixes/model-errors.md](../02-error-fixes/model-errors.md) — Model error fixes
