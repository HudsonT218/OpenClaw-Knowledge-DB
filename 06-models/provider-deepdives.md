# Provider Deep Dives

**Last Updated**: 2026-04-08 (Cycle 3)
**Confidence**: Verified (from live provider docs) + Community-reported (LM Studio details)
**Sources**:
- https://docs.openclaw.ai/providers/anthropic
- https://docs.openclaw.ai/providers/openai
- https://docs.openclaw.ai/providers/together
- https://docs.openclaw.ai/providers/fireworks
- https://docs.openclaw.ai/concepts/model-providers
- https://nwosunneoma.medium.com/how-to-setup-openclaw-with-lmstudio-1960a8046f6b
- https://zooclaw.ai/help/en/2026-03-20/lm-studio-openclaw-local-llm-integration/

## Overview

This document covers provider-specific configuration deep dives beyond the basic entries in [providers-reference.md](providers-reference.md). Focus: Anthropic advanced parameters, OpenAI/Codex distinctions, Together AI, Fireworks AI, LM Studio, and the custom provider framework.

---

## Anthropic — Advanced Configuration

**Config key**: `anthropic`
**Auth**: API key (`sk-ant-`) or Claude CLI backend

### Thinking Mode (Claude 4.6+)

Claude 4.6 models support adaptive thinking. The default mode is `"adaptive"`:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: {
            thinking: "adaptive",   // "adaptive" | "always" | "never"
          },
        },
      },
    },
  },
}
```

Toggle at runtime with `/think:<level>` in chat.

### Prompt Caching (`cacheRetention`)

Controls how long Anthropic caches prompt prefixes:

| Value | Duration | Notes |
|-------|----------|-------|
| `"none"` | No caching | Maximum freshness, maximum cost |
| `"short"` | 5 minutes | Default for API-key auth |
| `"long"` | 1 hour | For long, stable system prompts |

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-opus-4-6": {
          params: {
            cacheRetention: "long",
          },
        },
      },
    },
  },
}
```

Bedrock Claude models support pass-through caching.

### 1M Context Window (Beta)

Enables the 1M context beta via `anthropic-beta: context-1m-2025-08-07`:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: {
            context1m: true,
          },
        },
      },
    },
  },
}
```

Requires Anthropic credential approval. If you see a 429 error with message about context window eligibility, your key is not approved. Disable with `context1m: false`.

### Fast Mode

```
/fast on   → service_tier: "auto"    (faster, may use lower-priority queue)
/fast off  → service_tier: "standard_only"
```

Only applies to direct API requests; proxied traffic is unaffected.

### Claude CLI Backend

Reuses existing Claude CLI authentication without a separate API key. Suitable for development:

```json5
{
  providers: {
    anthropic: {
      backend: "claude-cli",   // uses `claude -p` internally
    },
  },
}
```

### Per-Agent Cascade

Cache and model params cascade: baseline at `agents.defaults.models`, then override per-agent:

```json5
{
  agents: {
    defaults: {
      models: {
        "anthropic/claude-sonnet-4-6": {
          params: { cacheRetention: "short" },
        },
      },
    },
    list: [
      {
        id: "long-context-agent",
        models: {
          "anthropic/claude-sonnet-4-6": {
            params: {
              context1m: true,
              cacheRetention: "long",
            },
          },
        },
      },
    ],
  },
}
```

---

## OpenAI — Advanced Configuration

**Config key**: `openai` (API key route) and `openai-codex` (OAuth/subscription route)

### Two Distinct Routes

| Route | Auth | Models | Notes |
|-------|------|--------|-------|
| `openai/*` | API key | gpt-5.4, gpt-5.4-pro, gpt-4o, o3, o4-mini, gpt-image-1, sora-2 | Usage-based billing |
| `openai-codex/*` | OAuth | gpt-5.4, gpt-5.3-codex-spark | ChatGPT/Codex subscription |

Setup:
```bash
# API key route
openclaw onboard --auth-choice openai-api-key

# Codex OAuth (browser flow)
openclaw onboard --auth-choice openai-codex
```

### Context Windows

- `openai-codex/gpt-5.4`: native 1,050,000 token context; default runtime cap 272,000
- Override cap: `models.providers.openai-codex.models[].contextTokens`

### Transport Options

```json5
{
  agents: {
    defaults: {
      models: {
        "openai/gpt-5.4": {
          params: {
            transport: "auto",   // "auto" | "websocket" | "sse"
          },
        },
      },
    },
  },
}
```

`"auto"` tries WebSocket first, falls back to SSE. WebSocket warm-up is enabled by default for `openai/*` via `openaiWsWarmup`.

### Priority / Service Tier

```json5
{
  params: {
    serviceTier: "auto",       // "auto" | "default" | "flex" | "priority"
  },
}
```

Toggle at runtime with `/fast on|off`.

### Server-Side Compaction

Auto-enabled for direct OpenAI Responses models. Compresses context when it approaches the context window limit:

```json5
{
  params: {
    responsesServerCompaction: true,
    responsesCompactThreshold: 0.70,   // compact at 70% of context window
  },
}
```

### Personality Overlay

```json5
{
  plugins: {
    entries: {
      openai: {
        config: {
          personality: "friendly",   // "friendly" | "on" | "off"
        },
      },
    },
  },
}
```

Applies to both `openai/*` and `openai-codex/*`.

### Image and Video Generation

```json5
{
  agents: {
    defaults: {
      model: { primary: "openai/gpt-image-1" },   // up to 4 images per request
    },
  },
}
```

For video: `openai/sora-2` supports text-to-video, image-to-video, and edit flows.

### Azure OpenAI

Azure is treated as a native routing bucket. Supports server-side compaction without hidden attribution headers. Configure via `openai`-compatible provider entry with an Azure base URL.

---

## Together AI

**Config key**: `together`
**API base URL**: `https://api.together.xyz/v1`
**Auth**: `TOGETHER_API_KEY` env var or `openclaw onboard --auth-choice together-api-key`

### Setup

```json5
{
  providers: {
    together: {
      apiKey: "...",   // or via TOGETHER_API_KEY env var
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "together/moonshotai/Kimi-K2.5",
      },
    },
  },
}
```

### Key Models

| Model | Context | Modality | Notes |
|-------|---------|----------|-------|
| `together/moonshotai/Kimi-K2.5` | 262K | Text + Image | Default; reasoning enabled |
| `together/meta-llama/Llama-3.3-70B-Instruct-Turbo` | 131K | Text | Fast, cost-effective |
| `together/meta-llama/Llama-4-Scout` | 10M | Multimodal | Massive context window |
| `together/meta-llama/Llama-4-Maverick` | 20M | Multimodal | Largest context |
| `together/deepseek-ai/DeepSeek-V3.1` | 131K | Text | Strong coding |
| `together/deepseek-ai/DeepSeek-R1` | 131K | Text | Reasoning-focused |

### Video Generation via Together

Together AI supports video generation through the `video_generate` tool:

```
Default video model: together/Wan-AI/Wan2.2-T2V-A14B
Modes: text-to-video, image-reference
```

### Daemon Deployment Note

For systemd/launchd daemon deployments, ensure `TOGETHER_API_KEY` is accessible to the daemon process. Shell profile exports won't work — use `~/.openclaw/.env` or set the key in `openclaw.json` directly.

---

## Fireworks AI

**Config key**: `fireworks`
**API base URL**: `https://api.fireworks.ai/inference/v1` (OpenAI-compatible)
**Auth**: `FIREWORKS_API_KEY` env var or `openclaw onboard --auth-choice fireworks-api-key`

### Setup

```json5
{
  providers: {
    fireworks: {
      apiKey: "...",   // or via FIREWORKS_API_KEY env var
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "fireworks/accounts/fireworks/routers/kimi-k2p5-turbo",
      },
    },
  },
}
```

### Default Model

The bundled starter model is **Kimi K2.5 Turbo (Fire Pass)**:
- ID: `fireworks/accounts/fireworks/routers/kimi-k2p5-turbo`
- Context: 256,000 tokens
- Max output: 256,000 tokens
- Input modalities: text, image

### Dynamic Model IDs

Fireworks supports newly released models without requiring catalog updates. Prefix any Fireworks model ID with `fireworks/`:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "fireworks/accounts/fireworks/models/llama-v3p3-70b-instruct",
      },
    },
  },
}
```

### Daemon Note

Same as Together AI — `FIREWORKS_API_KEY` must be accessible to the daemon process, not just the interactive shell.

---

## LM Studio (Custom Provider)

LM Studio runs a local OpenAI-compatible server. OpenClaw connects via the `models.providers` custom provider framework.

**Config key**: `lmstudio` (user-defined; not a built-in provider key)
**Default base URL**: `http://127.0.0.1:1234/v1`
**API format**: `openai-completions`

### Setup

1. Start LM Studio and load a model
2. Enable the Local Server in LM Studio (usually port 1234)
3. Add the custom provider config:

```json5
{
  models: {
    providers: {
      lmstudio: {
        baseUrl: "http://127.0.0.1:1234/v1",
        apiKey: "lm-studio",       // any non-empty string; LM Studio ignores auth
        api: "openai-completions", // LM Studio uses completions, not responses API
        models: [
          {
            id: "qwen3-4b",        // must match exactly what LM Studio reports
            name: "Qwen3 4B (LM Studio)",
            contextWindow: 32768,
            maxTokens: 4096,
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
          },
        ],
      },
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "lmstudio/qwen3-4b",
        fallbacks: ["anthropic/claude-haiku-4-6"],  // cloud fallback if LM Studio is down
      },
    },
  },
}
```

### Model ID Format

Use `provider-name/model-id` — e.g., `lmstudio/qwen3-4b`. The model `id` field in the config must match exactly what LM Studio reports as the model name.

### Compatibility Notes

OpenClaw automatically enforces `compat.supportsDeveloperRole: false` for non-native OpenAI-compatible endpoints like LM Studio, preventing 400 errors. Proxy routes skip native OpenAI features like service tiers, prompt caching, and reasoning payload shaping.

---

## Custom Provider Framework (General)

Any OpenAI-compatible server can be added using the same pattern as LM Studio:

```json5
{
  models: {
    providers: {
      my-provider: {
        baseUrl: "http://my-server:8080/v1",
        apiKey: "optional-key",
        api: "openai-completions",  // or "openai-responses"
        models: [
          {
            id: "model-name",
            name: "My Model",
            contextWindow: 200000,  // default if omitted
            maxTokens: 8192,        // default if omitted
            reasoning: false,       // default if omitted
            input: ["text"],        // default if omitted
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
          },
        ],
      },
    },
  },
}
```

Works for: LM Studio, vLLM, LiteLLM, Ollama (alternative to built-in), LocalAI, Jan.ai, and any other OpenAI-compatible server.

---

## Related Topics

- [providers-reference.md](providers-reference.md) — All 40+ providers overview
- [model-comparison.md](model-comparison.md) — Side-by-side comparison
- [multi-model-setups.md](multi-model-setups.md) — Failover and multi-model config
- [local-vs-cloud.md](local-vs-cloud.md) — Local vs cloud tradeoffs
- [provider-authentication.md](provider-authentication.md) — Auth profile management
