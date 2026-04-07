# Providers Reference

**Last Updated**: 2026-04-07 (Session 45 — added Cerebras)
**Confidence**: Verified (from providers doc) + Community-reported
**Sources**:
- https://docs.openclaw.ai/providers
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/concepts/model-providers
- https://docs.openclaw.ai/concepts/model-failover
- https://github.com/openclaw/openclaw (README)

## Overview

OpenClaw supports 40+ model providers. Each provider is referenced in config using a `provider/model` format (e.g., `anthropic/claude-sonnet-4-6`). This page catalogs the key providers, their characteristics, and configuration notes.

---

## Provider Configuration Format

All providers follow the same pattern in config:

```json5
{
  providers: {
    anthropic: {
      apiKey: "sk-ant-...",      // or use credentials store
    },
    openai: {
      apiKey: "sk-...",
    },
    groq: {
      apiKey: "gsk_...",
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["openai/gpt-5.4", "groq/llama-3.3-70b-versatile"],
      },
    },
  },
}
```

---

## Cloud Provider Reference

### Anthropic

- **Config key**: `anthropic`
- **Auth types**: API key, OAuth (Claude Max subscription)
- **Special flags**: `context1m` — routes through 1M context beta (eligible credentials only)
- **Models**: `claude-opus-4-6`, `claude-sonnet-4-6`, `claude-haiku-4-6` (and others)
- **Strengths**: Most reliable for complex reasoning, best instruction following

```json5
{
  providers: {
    anthropic: { apiKey: "sk-ant-api03-..." },
  },
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: { context1m: false },  // disable 1M context if you see 429 errors
        },
      },
    },
  },
}
```

---

### OpenAI

- **Config key**: `openai`
- **Auth types**: API key, OAuth (Codex subscription via browser login)
- **Models**: `gpt-5.4`, `gpt-4o`, `o3`, `o4-mini`, `codex` (via OAuth)
- **Note**: `openai/codex` requires OAuth auth profile (browser-based login)

```json5
{
  providers: {
    openai: { apiKey: "sk-..." },
  },
}
```

For Codex (OAuth):
```bash
openclaw onboard --provider openai-codex  # initiates OAuth browser flow
```

---

### Google (Gemini)

- **Config key**: `google`
- **Auth types**: API key, OAuth
- **Models**: `gemini-2.5-pro`, `gemini-2.5-flash`, `gemini-2.0-pro`, etc.
- **Strengths**: Excellent long-context (up to 2M tokens), strong multimodal, good for PDF processing
- **Community recommendation**: Use Gemini 2.5 Pro as `pdfModel` — best PDF handling

```json5
{
  providers: {
    google: { apiKey: "AIza..." },
  },
  agents: {
    defaults: {
      pdfModel: { primary: "google/gemini-2.5-pro" },
    },
  },
}
```

---

### Groq

- **Config key**: `groq`
- **Auth types**: API key
- **Models**: `llama-3.3-70b-versatile`, `llama-3.1-70b-versatile`, `mixtral-8x7b-32768`, `gemma-7b-it`
- **Strengths**: **Fastest inference** — often sub-second responses; excellent for last-resort fallbacks and quick queries
- **Weaknesses**: Rate limits on free tier; context windows smaller than Anthropic/Google

```json5
{
  providers: {
    groq: { apiKey: "gsk_..." },
  },
}
```

Community recommendation: Put Groq's `llama-3.3-70b-versatile` as the last fallback in your chain — it's near-free, fast, and handles simple queries well when Anthropic/OpenAI are unavailable.

---

### Cerebras

- **Config key**: `cerebras`
- **Auth types**: API key (`CEREBRAS_API_KEY`)
- **API style**: OpenAI-compatible
- **Base URL**: `https://api.cerebras.ai/v1`
- **CLI setup**: `openclaw onboard --auth-choice cerebras-api-key`
- **Strengths**: High-speed inference via Cerebras Wafer-Scale Engine hardware; no dedicated docs page — configured via `models.providers`
- **Special note**: GLM models on Cerebras use provider-scoped IDs `zai-glm-4.7` and `zai-glm-4.6`

```json5
{
  models: {
    providers: {
      cerebras: {
        apiKey: "csk-...",
        baseUrl: "https://api.cerebras.ai/v1",
      },
    },
  },
}
```

---

### DeepSeek

- **Config key**: `deepseek`
- **Auth types**: API key
- **Models**: `deepseek-r2`, `deepseek-v3`, `deepseek-coder-v2`
- **Strengths**: Very cost-effective; strong coding capability; open-weight models available
- **Note**: Data processed in China — consider privacy implications for sensitive work

```json5
{
  providers: {
    deepseek: { apiKey: "..." },
  },
}
```

---

### Mistral

- **Config key**: `mistral`
- **Auth types**: API key
- **Models**: `mistral-large`, `mistral-medium`, `codestral`, `mistral-small`, `pixtral`
- **Strengths**: Good European alternative; GDPR-compliant; Codestral for code specifically

---

### Perplexity

- **Config key**: `perplexity`
- **Auth types**: API key
- **Models**: `sonar-pro`, `sonar`, `sonar-reasoning`
- **Strengths**: Built-in web search on every call — returns answers with citations
- **Best for**: Research tasks, current events, factual queries that benefit from live data

```json5
{
  providers: {
    perplexity: { apiKey: "pplx-..." },
  },
}
```

---

### OpenRouter

- **Config key**: `openrouter`
- **Auth types**: API key
- **Purpose**: Meta-provider — routes to 100+ models through a single API
- **Strengths**: Access free models; single billing; easy model discovery
- **Special**: `openclaw models list --scan-openrouter-free` enumerates current free models

```json5
{
  providers: {
    openrouter: { apiKey: "sk-or-..." },
  },
  agents: {
    defaults: {
      model: {
        fallbacks: [
          "openrouter/google/gemini-2.5-flash",  // via openrouter
          "openrouter/meta-llama/llama-3.3-70b-instruct:free",  // free tier
        ],
      },
    },
  },
}
```

---

## Local Providers

### Ollama

- **Config key**: `ollama`
- **Setup**: Run `ollama serve` locally; OpenClaw connects to `http://localhost:11434`
- **Models**: Any model pulled via `ollama pull <model>` (llama3.2, mistral, qwen, gemma, etc.)
- **Strengths**: 100% private, no API costs, runs offline
- **Weaknesses**: Speed depends on hardware; quality limited by model size and hardware

```json5
{
  providers: {
    ollama: {
      baseUrl: "http://localhost:11434",  // default; change if running remotely
    },
  },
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

---

### vLLM

- **Config key**: `vllm`
- **Setup**: Run vLLM server locally or on a GPU server
- **Auth types**: API key (optional, for secured endpoints)
- **Strengths**: High-throughput local inference, OpenAI-compatible API
- **Best for**: Teams running their own GPU clusters

```json5
{
  providers: {
    vllm: {
      baseUrl: "http://your-vllm-server:8000",
      apiKey: "optional-key",
    },
  },
}
```

---

## Provider Comparison Table

| Provider | Speed | Cost | Privacy | Context | Best For |
|----------|-------|------|---------|---------|----------|
| Anthropic | Fast | Med-High | Cloud | 200k-1M | General, complex tasks |
| OpenAI | Fast | Med | Cloud | 128k | Code, general |
| Google | Fast | Low-Med | Cloud | 1M-2M | Long docs, PDFs, multimodal |
| Groq | Fastest | Very Low | Cloud | 32k-128k | Speed-critical fallbacks |
| DeepSeek | Fast | Very Low | China | 64k-128k | Cost-sensitive, coding |
| Mistral | Fast | Low | EU/Cloud | 32k-128k | European compliance |
| Perplexity | Medium | Med | Cloud | 128k | Web search, research |
| OpenRouter | Varies | Varies | Cloud | Varies | Model variety, free tiers |
| Ollama | Slow-Fast | Free | Local | Varies | Privacy, offline |
| vLLM | Fast | HW cost | Local | Varies | Team inference |

---

## Auth Profile Configuration Per Provider

```json5
{
  auth: {
    profiles: [
      // Anthropic API keys
      { provider: "anthropic", id: "work-key", type: "api_key", key: "sk-ant-..." },
      { provider: "anthropic", id: "personal-key", type: "api_key", key: "sk-ant-..." },
      
      // OpenAI OAuth (Codex)
      { provider: "openai", id: "codex-oauth", type: "oauth" },  // triggers browser flow
      
      // Groq API key
      { provider: "groq", id: "groq-main", type: "api_key", key: "gsk_..." },
    ],
    order: {
      anthropic: ["anthropic:work-key", "anthropic:personal-key"],
    },
  },
}
```

---

## Related Topics
- [best-models-ranked.md](best-models-ranked.md) — Ranking and recommendations
- [model-comparison.md](model-comparison.md) — Side-by-side comparison
- [multi-model-setups.md](multi-model-setups.md) — Failover and multi-model config
- [local-vs-cloud.md](local-vs-cloud.md) — Local vs cloud tradeoffs
