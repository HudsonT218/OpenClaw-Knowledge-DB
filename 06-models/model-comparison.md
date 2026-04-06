# Model Provider Comparison

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers
- https://docs.openclaw.ai/concepts/model-providers

## Overview

OpenClaw supports 40+ model providers. This page compares the major ones.

## Major Provider Summary

| Provider | Key Prefix | Auth Method | Strength | Use Case |
|----------|-----------|-------------|---------|---------|
| Anthropic | `anthropic/` | API Key or Claude CLI | Best agentic reasoning, prompt injection resistance | Primary model for power users |
| OpenAI | `openai/` | API Key or OAuth (ChatGPT) | Strong all-around; best coding via Codex | Primary or fallback; coding |
| Google | `google/` | API Key or Gemini CLI OAuth | Long context, vision | Vision tasks, fallback |
| Groq | `groq/` | API Key | Extremely fast (LPU inference) | Speed-critical tasks, low latency |
| DeepSeek | `deepseek/` | API Key | Cost-effective, strong coding | Budget-conscious primary |
| Mistral | `mistral/` | API Key | Good European-based option | GDPR-sensitive use cases |
| Ollama | `ollama/` | Local (no key) | Private, local execution | Air-gapped, privacy setups |
| OpenRouter | `openrouter/` | API Key | Unified access to many models | Model diversity, free tier |
| Perplexity | `perplexity/` | API Key | Built-in web search | Research-heavy tasks |
| xAI | `xai/` | API Key | Grok models | Alternative to OpenAI |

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

## Related Topics
- [best-models-ranked.md](best-models-ranked.md) — Community rankings
- [multi-model-setups.md](multi-model-setups.md) — Failover configuration
- [local-vs-cloud.md](local-vs-cloud.md) — Local vs cloud decision guide
