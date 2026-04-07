# OpenAI Provider

**Last Updated**: 2026-04-07 (Session 47)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/openai.md

---

## Overview

OpenAI provides developer APIs for GPT models. OpenClaw supports two separate routes:
- `openai/*` — direct OpenAI Platform API (API key billing)
- `openai-codex/*` — ChatGPT/Codex subscription OAuth (subscription access)

**Current models (as of 2026-04):**
- `openai/gpt-5.4` — direct API
- `openai/gpt-5.4-pro` — direct API
- `openai-codex/gpt-5.4` — Codex OAuth
- `openai-codex/gpt-5.3-codex-spark` — Codex Spark (entitlement-dependent)

---

## Default Interaction Style

OpenClaw adds an OpenAI-specific prompt overlay by default for `openai/*` and `openai-codex/*` runs. The overlay keeps the assistant warm, collaborative, concise, and a little more emotionally expressive (including occasional emoji).

```json5
{
  plugins: {
    entries: {
      openai: {
        config: {
          personality: "friendly",  // "friendly" (default) | "on" | "off"
        }
      }
    }
  }
}
```

To disable:

```bash
openclaw config set plugins.entries.openai.config.personality off
```

---

## Option A: OpenAI API Key (Direct Platform)

**Best for:** direct API access and usage-based billing.

### CLI setup

```bash
openclaw onboard --auth-choice openai-api-key
# or non-interactive
openclaw onboard --openai-api-key "$OPENAI_API_KEY"
```

### Config snippet

```json5
{
  env: { OPENAI_API_KEY: "sk-..." },
  agents: { defaults: { model: { primary: "openai/gpt-5.4" } } },
}
```

**Note:** `openai-codex/gpt-5.3-codex-spark` is suppressed on the direct API path — OpenAI API rejects it in live traffic.

---

## Option B: OpenAI Codex Subscription (OAuth)

**Best for:** using ChatGPT/Codex subscription access instead of paying per-token.

Route: `openai-codex/gpt-5.4` = ChatGPT/Codex OAuth route

### CLI setup

```bash
# Run Codex OAuth in the wizard
openclaw onboard --auth-choice openai-codex

# Or run OAuth directly
openclaw models auth login --provider openai-codex
```

### Config snippet

```json5
{
  agents: { defaults: { model: { primary: "openai-codex/gpt-5.4" } } },
}
```

### Codex Context Window Cap

| Field | Value |
|-------|-------|
| Native `contextWindow` | 1,050,000 |
| Default runtime `contextTokens` cap | 272,000 |

The smaller runtime cap gives better latency and quality in practice. Override if needed:

```json5
{
  models: {
    providers: {
      "openai-codex": {
        models: [
          { id: "gpt-5.4", contextTokens: 160000 }
        ]
      }
    }
  }
}
```

---

## Image Generation

The bundled `openai` plugin registers image generation via the `image_generate` tool.

- Default image model: `openai/gpt-image-1`
- Up to 4 images per request; edit mode with up to 5 reference images
- **Current limitation:** `aspectRatio` and `resolution` overrides not forwarded to OpenAI Images API

```json5
{
  agents: {
    defaults: {
      imageGenerationModel: { primary: "openai/gpt-image-1" }
    }
  }
}
```

---

## Video Generation

The bundled `openai` plugin registers video generation via the `video_generate` tool.

- Default video model: `openai/sora-2`
- Modes: text-to-video, image-to-video, single-video reference/edit
- **Current limitation:** `aspectRatio`, `resolution`, `audio`, `watermark` not forwarded

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: { primary: "openai/sora-2" }
    }
  }
}
```

---

## Transport: WebSocket vs SSE

Default transport is `"auto"` (WebSocket-first, then SSE fallback).

Behavior in `"auto"` mode:
- Retries one early, retryable WebSocket failure before falling back to SSE
- After a WebSocket failure, marks path as degraded for ~60 seconds and uses SSE during cooldown
- Attaches stable session/turn identity to requests for consistent retries

```json5
{
  agents: {
    defaults: {
      models: {
        "openai-codex/gpt-5.4": {
          params: {
            transport: "auto",  // "sse" | "websocket" | "auto"
          }
        }
      }
    }
  }
}
```

### OpenAI WebSocket Warm-up

OpenClaw enables WebSocket warm-up by default for `openai/*` to reduce first-turn latency.

```json5
// Disable warm-up
{
  agents: {
    defaults: {
      models: {
        "openai/gpt-5.4": {
          params: { openaiWsWarmup: false }
        }
      }
    }
  }
}
```

---

## Fast Mode

OpenClaw's shared `/fast` toggle maps to OpenAI priority processing for both `openai/*` and `openai-codex/*`:

- `/fast on` → `service_tier: "priority"` for direct openai/* and openai-codex/*
- `/fast off` → restores `service_tier` to default

```json5
{
  agents: {
    defaults: {
      models: {
        "openai/gpt-5.4": {
          params: { fastMode: true },
        },
        "openai-codex/gpt-5.4": {
          params: { fastMode: true },
        },
      },
    },
  },
}
```

Fast mode does not rewrite `reasoning` or `text.verbosity`. Session overrides win over config; clearing the session override returns to the configured default.

**Limits:**
- Direct `openai/*` must target `api.openai.com`
- `openai-codex/*` must target `chatgpt.com/backend-api`
- Routing through a proxy leaves `service_tier` untouched

---

## Priority Processing

OpenAI's `service_tier=priority` can also be set directly (this is what `/fast on` sends under the hood):

```json5
{
  agents: {
    defaults: {
      models: {
        "openai/gpt-5.4": {
          params: { serviceTier: "priority" }  // auto | default | flex | priority
        },
        "openai-codex/gpt-5.4": {
          params: { serviceTier: "priority" }
        }
      }
    }
  }
}
```

---

## OpenAI Responses Server-Side Compaction

For direct OpenAI Responses models (`openai/*` using `api: "openai-responses"` with `baseUrl` on `api.openai.com`), OpenClaw auto-enables server-side compaction payload hints:

- Forces `store: true` (unless model compat sets `supportsStore: false`)
- Injects `context_management: [{ type: "compaction", compact_threshold: ... }]`
- Default `compact_threshold`: 70% of model `contextWindow` (or 80,000 when unavailable)

### Explicit enable (e.g. for Azure OpenAI Responses)

```json5
{
  agents: {
    defaults: {
      models: {
        "azure-openai-responses/gpt-5.4": {
          params: {
            responsesServerCompaction: true,
          },
        },
      },
    },
  },
}
```

### Custom threshold

```json5
{
  agents: {
    defaults: {
      models: {
        "openai/gpt-5.4": {
          params: {
            responsesServerCompaction: true,
            responsesCompactThreshold: 120000,
          },
        },
      },
    },
  },
}
```

### Disable

```json5
{
  agents: {
    defaults: {
      models: {
        "openai/gpt-5.4": {
          params: {
            responsesServerCompaction: false,
          },
        },
      },
    },
  },
}
```

Note: `responsesServerCompaction` only controls `context_management` injection. Direct OpenAI Responses models still force `store: true` unless compat sets `supportsStore: false`.
