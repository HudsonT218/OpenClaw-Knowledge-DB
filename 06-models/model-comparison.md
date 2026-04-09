# Model Provider Comparison

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers
- https://docs.openclaw.ai/concepts/model-providers
- https://velvetshark.com/openclaw-multi-model-routing (cost data, April 2026)
- https://blink.new/blog/openclaw-slow-latency-performance-fix-2026 (latency benchmarks)
- https://developer.tenten.co/best-openclaw-model-guide-don-t-choose-wrong-top-5-ai-deep-dive (model comparison)
- https://github.com/BlockRunAI/ClawRouter (ClawRouter project)
- https://github.com/openclaw/openclaw/issues/4658 (routing feature request)

## Overview

OpenClaw supports 40+ model providers. This page compares the major ones — including specific model cost data for cost-routing decisions.

## Major Provider Summary

| Provider | Key Prefix | Auth Method | Strength | Use Case |
|----------|-----------|-------------|---------|---------|
| Anthropic | `anthropic/` | API Key or Claude CLI | Best agentic reasoning, prompt injection resistance | Primary model for power users |
| OpenAI | `openai/` | API Key or OAuth (ChatGPT) | Strong all-around; best coding via Codex | Primary or fallback; coding |
| Google | `google/` | API Key or Gemini CLI OAuth | Long context, vision; widest language support | Vision tasks, fallback, multilingual |
| Groq | `groq/` | API Key | Extremely fast (LPU inference) | Speed-critical tasks, low latency |
| DeepSeek | `deepseek/` | API Key | Cost-effective (~$0.50-2.74/M tokens), strong coding | Budget-conscious primary or sub-agent |
| Mistral | `mistral/` | API Key | European data residency | GDPR-sensitive use cases |
| Ollama | `ollama/` | Local (no key) | Private, local execution | Air-gapped, privacy setups |
| OpenRouter | `openrouter/` | API Key | Unified access to 200+ models; auto-router option | Model diversity, free tier, flexibility |
| Perplexity | `perplexity/` | API Key | Built-in web search | Research-heavy tasks |
| xAI | `xai/` | API Key | Grok models | Alternative to OpenAI |

---

## Cost Comparison: Key Models (April 2026)

Approximate pricing per 1 million input tokens. Use this for model routing decisions.

| Model | Provider Prefix | Cost/1M tokens | Tier | Best For |
|-------|----------------|---------------|------|---------|
| `claude-opus-4-6` | `anthropic/` | ~$30 | Frontier | Complex reasoning, architecture, multi-file refactoring |
| `claude-sonnet-4-6` | `anthropic/` | ~$18 | Mid-tier | Daily code gen, content creation, primary model |
| `gpt-5.4` | `openai/` | ~$15.75 | Frontier | Complex reasoning; strong coding |
| `gemini-2.5-pro` | `google/` | ~$7-10 | Mid-tier | Long context, vision, strong fallback |
| `gemini-2.5-flash` | `google/` | ~$1.50 | Budget | Fast responses, lightweight tasks |
| `deepseek-r1` | `deepseek/` | ~$2.74 | Budget-reasoning | Sub-agents; ~10x cheaper than Opus |
| `deepseek-v3` / `deepseek-v3.2` | `deepseek/` | ~$0.53 | Budget | Heartbeats, summaries, quick lookups |
| `gemini-2.5-flash-lite` | `google/` | ~$0.50 | Ultra-budget | Heartbeat agents, cron check-ins |
| `llama-3.3-70b-versatile` | `groq/` | ~$0.59 | Budget-fast | Low latency; speed-critical paths |
| `ollama/*` | `ollama/` | $0 (local) | Local | Privacy-sensitive; zero ongoing cost |

**Note**: Prices are approximate and change frequently. Verify current pricing at each provider's pricing page before making routing decisions.

---

## Latency Characteristics

| Provider | Latency Profile | Notes |
|----------|----------------|-------|
| Groq | Fastest (~100-300ms TTFT) | LPU inference; extremely low time-to-first-token |
| Anthropic (Haiku/Flash) | Fast (~500-800ms) | Smaller models; fast streaming |
| Anthropic (Sonnet/Opus) | Medium (~1-3s) | Larger models; high quality |
| DeepSeek (Groq-hosted) | Fast | Via Groq's infrastructure |
| Google Gemini Flash | Fast (~400-700ms) | Flash-class models are fast |
| Ollama (local, M4) | 2-5s (7B), 5-15s (30B) | Depends on hardware |
| OpenRouter | Variable | Depends on routed provider |

## Full Provider List

| Provider | Notes |
|----------|-------|
| Alibaba Model Studio | `alibaba/` |
| Amazon Bedrock | `bedrock/` — requires AWS credentials |
| Arcee AI | `arcee/` — Trinity models |
| BytePlus (International) | For international users |
| Chutes | `chutes/` |
| ComfyUI | Local image generation workflows |
| Cloudflare AI Gateway | `cloudflare-ai-gateway/` — proxy |
| DeepSeek | `deepseek/` |
| fal | `fal/` — image/video generation |
| Fireworks | `fireworks/` |
| GitHub Copilot | `github-copilot/` — routes via Copilot subscription |
| GLM | `glm/` |
| Google (Gemini) | `google/` |
| Groq | `groq/` — fastest inference |
| Hugging Face | `huggingface/` |
| Kilocode | `kilocode/` |
| LiteLLM | `litellm/` — unified gateway for custom providers |
| MiniMax | `minimax/` — music generation |
| Mistral | `mistral/` |
| Moonshot AI | `moonshot/` — Kimi + Kimi Coding |
| NVIDIA | `nvidia/` — official OpenClaw sponsor |
| Ollama | `ollama/` — local models |
| OpenAI | `openai/` — API + Codex OAuth |
| OpenCode | `opencode/` |
| OpenCode Go | `opencode-go/` |
| OpenRouter | `openrouter/` |
| Perplexity | `perplexity/` — web search built in |
| Qianfan | `qianfan/` — Chinese market |
| Qwen Cloud | `qwen/` — Alibaba |
| Runway | `runway/` — video generation |
| SGLang | `sglang/` — local models |
| StepFun | `stepfun/` |
| Together AI | `together/` |
| Venice | `venice/` — privacy-focused |
| Vercel AI Gateway | `vercel-ai-gateway/` |
| vLLM | `vllm/` — local models |
| Volcengine (Doubao) | `volcengine/` — Chinese market |
| xAI | `xai/` — Grok |
| Xiaomi | `xiaomi/` |
| Z.AI | `zai/` |

## Subscription-Based Routing (OAuth)

These providers support routing via an existing subscription:

| Provider | Subscription | Setup |
|----------|-------------|-------|
| OpenAI | ChatGPT Plus/Pro | `openclaw onboard` → OpenAI OAuth |
| OpenAI | Codex | `openclaw onboard` → Codex OAuth |
| GitHub | Copilot | `openclaw onboard` → Copilot OAuth |
| Anthropic | Claude subscription | Claude CLI OAuth |
| Google | Gemini | Gemini CLI OAuth |

## Model Reference Format

All model refs use `provider/model` format:
```
anthropic/claude-sonnet-4-6
openai/gpt-5.4
google/gemini-2.5-pro
ollama/llama3.2
groq/llama-3.3-70b-versatile
```

## Privacy-Focused Options

| Provider | Privacy Benefit |
|----------|----------------|
| `ollama/*` | 100% local, no data leaves your machine |
| `vllm/*` | Self-hosted inference |
| `venice/*` | Privacy-first cloud provider |

---

## Practical Scenario: Which Model to Use When

This table maps common OpenClaw task types to recommended models, based on community-tested performance data (April 2026).

| Task Type | Recommended Model | Why |
|-----------|------------------|-----|
| Complex code refactoring, multi-file changes | `anthropic/claude-opus-4-6` | Best reasoning, handles interdependencies |
| Daily chat, writing, content generation | `anthropic/claude-sonnet-4-6` | Strong quality-to-cost ratio |
| Research with live web data | `perplexity/sonar-pro` | Web search built-in |
| High-volume background tasks (summarization, tagging) | `deepseek/deepseek-v3.2` | ~$0.53/M tokens, reliable quality |
| Speed-critical sub-agents (heartbeats, quick lookups) | `groq/llama-3.3-70b-versatile` or `google/gemini-2.5-flash-lite` | Sub-second latency |
| Large document processing (>100k tokens) | `google/gemini-2.5-pro` | 1M context window, cheaper than Opus |
| Privacy-sensitive tasks | `ollama/llama3.2` | 100% local, no API calls |
| Agentic coding with tool use | `openai/gpt-5.4` or `anthropic/claude-sonnet-4-6` | Both excel at tool-calling chains |
| Multilingual / non-English tasks | `google/gemini-2.5-pro` | Broadest language support |
| GDPR / EU data residency required | `mistral/mistral-large-latest` | European infrastructure |

---

## Latency Benchmarks (Real-World Agent Tasks)

Measured across typical agent scenarios (2026 community benchmarks). These are average end-to-end latencies including API round-trip, not just time-to-first-token.

| Model | Avg. Response Latency | TTFT (typical) | Notes |
|-------|-----------------------|----------------|-------|
| `groq/llama-3.3-70b-versatile` | ~0.6s | <200ms | LPU inference; fastest available |
| `google/gemini-2.5-flash` | ~0.9s | ~400ms | Flash class; good for frequent polling |
| `google/gemini-2.5-flash-lite` | ~0.7s | ~300ms | Ultra-budget; near Groq speed |
| `anthropic/claude-sonnet-4-6` | ~2.1s | ~800ms | Best quality-per-latency tradeoff |
| `openai/gpt-5.4` | ~1.8s | ~600ms | Competitive with Sonnet |
| `anthropic/claude-opus-4-6` | ~3.8s | ~1.5s | High quality; slower; use for complex tasks |
| `deepseek/deepseek-r1` | ~4.5s | ~2s | Reasoning model; latency reflects CoT |
| `deepseek/deepseek-v3.2` | ~1.4s | ~600ms | Budget model with good speed |
| `ollama/llama3.2` (M2 Mac) | ~2–3s | ~1s | Local; no network latency |
| `ollama/llama3.2` (M4 Max) | ~0.8–1.5s | <500ms | Fast Apple Silicon inference |

**Note**: VPS location matters. If your server is in Frankfurt and your provider routes through us-east-1, expect +100–150ms added to every tool call.

---

## Two-Tier Routing Architecture

The most cost-effective OpenClaw pattern uses a two-tier model architecture:

**Tier 1 — Lightweight (always running)**:
Handles heartbeats, summaries, status checks, and simple lookups. Use `deepseek/deepseek-v3.2`, `google/gemini-2.5-flash-lite`, or a local Ollama model.

**Tier 2 — Premium (task-triggered)**:
Handles complex reasoning, code generation, multi-step agentic tasks. Use `anthropic/claude-sonnet-4-6` or `anthropic/claude-opus-4-6`.

Example config (see `model-routing.md` for full routing logic):
```json5
{
  agents: {
    list: [
      {
        id: "main",
        model: {
          primary: "anthropic/claude-sonnet-4-6",
          fallbacks: ["openai/gpt-5.4", "google/gemini-2.5-pro"],
        },
      },
      {
        id: "heartbeat-agent",
        model: {
          primary: "google/gemini-2.5-flash-lite",
          fallbacks: ["deepseek/deepseek-v3.2"],
        },
      },
    ],
  },
}
```

This pattern reduces cloud API costs by **60–80%** for users with frequent heartbeat or background-check workflows.

---

## OpenRouter Auto-Routing (March 2026)

OpenRouter introduced **Auto Exacto** routing in March 2026, which automatically optimizes provider ordering for tool-calling requests. When used via `openrouter/auto`:
- Reduces tool-call error rates by up to 88%
- Automatically selects lowest-latency provider for the requested model
- Useful as a top-level fallback when you want resilience without manual provider management

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openrouter/auto"],  // Auto-routes to best available model
      },
    },
  },
}
```

---

## Token Consumption Warning

OpenClaw consumes significantly more tokens than a simple chatbot. Each agentic task triggers 5–10 API calls (file reads, tool executions, reasoning, revisions), and every call re-sends the full conversation context. A single long session can consume 200K+ tokens. Budget accordingly, especially with Opus-class models.

---

## Related Topics
- [best-models-ranked.md](best-models-ranked.md) — Community rankings
- [multi-model-setups.md](multi-model-setups.md) — Failover configuration
- [local-vs-cloud.md](local-vs-cloud.md) — Local vs cloud decision guide
- [model-routing.md](model-routing.md) — Routing logic and flowcharts
- [../03-optimal-setups/cost-optimization.md](../03-optimal-setups/cost-optimization.md) — Full cost optimization guide
