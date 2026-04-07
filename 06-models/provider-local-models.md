# Local Models

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/local-models.md (primary — scraped directly)

## Overview

Local models are doable, but OpenClaw expects **large context + strong defenses against prompt injection**. Small cards truncate context and leak safety.

**Hardware recommendation:** Aim high — **≥2 maxed-out Mac Studios or equivalent GPU rig (~$30k+)**. A single 24 GB GPU works only for lighter prompts with higher latency. Use the **largest / full-size model variant you can run**; aggressively quantized or "small" checkpoints raise prompt-injection risk.

If you want the lowest-friction local setup, start with [Ollama](provider-ollama.md) and `openclaw onboard`. This document covers higher-end local stacks and custom OpenAI-compatible local servers.

---

## Recommended: LM Studio + Large Local Model (Responses API)

Best current local stack. Load a large model in LM Studio, enable the local server (default `http://127.0.0.1:1234`), and use Responses API to keep reasoning separate from final text.

```json5
{
  agents: {
    defaults: {
      model: { primary: "lmstudio/my-local-model" },
      models: {
        "anthropic/claude-opus-4-6": { alias: "Opus" },
        "lmstudio/my-local-model": { alias: "Local" },
      },
    },
  },
  models: {
    mode: "merge",
    providers: {
      lmstudio: {
        baseUrl: "http://127.0.0.1:1234/v1",
        apiKey: "lmstudio",
        api: "openai-responses",
        models: [
          {
            id: "my-local-model",
            name: "Local Model",
            reasoning: false,
            input: ["text"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 196608,
            maxTokens: 8192,
          },
        ],
      },
    },
  },
}
```

**Setup checklist:**
- Install LM Studio: https://lmstudio.ai
- Download the **largest model build available** (avoid "small"/heavily quantized variants)
- Start the LM Studio server; confirm `http://127.0.0.1:1234/v1/models` lists it
- Replace `my-local-model` with the actual model ID shown in LM Studio
- Keep the model loaded; cold-load adds startup latency
- Adjust `contextWindow`/`maxTokens` if your LM Studio build differs
- For WhatsApp, stick to Responses API so only final text is sent
- Keep hosted models configured even when running local; use `models.mode: "merge"` so fallbacks stay available

---

## Hybrid Config: Hosted Primary, Local Fallback

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["lmstudio/my-local-model", "anthropic/claude-opus-4-6"],
      },
    },
  },
  models: {
    mode: "merge",
    providers: {
      lmstudio: {
        baseUrl: "http://127.0.0.1:1234/v1",
        apiKey: "lmstudio",
        api: "openai-responses",
        models: [
          {
            id: "my-local-model",
            name: "Local Model",
            reasoning: false,
            input: ["text"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 196608,
            maxTokens: 8192,
          },
        ],
      },
    },
  },
}
```

---

## Other OpenAI-Compatible Local Proxies

vLLM, LiteLLM, OAI-proxy, or custom gateways work if they expose an OpenAI-style `/v1` endpoint:

```json5
{
  models: {
    mode: "merge",
    providers: {
      local: {
        baseUrl: "http://127.0.0.1:8000/v1",
        apiKey: "sk-local",
        api: "openai-responses",
        models: [
          {
            id: "my-local-model",
            name: "Local Model",
            reasoning: false,
            input: ["text"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 120000,
            maxTokens: 8192,
          },
        ],
      },
    },
  },
}
```

Keep `models.mode: "merge"` so hosted models stay available as fallbacks.

**Behavior note for local/proxied `/v1` backends:**
- OpenClaw treats these as proxy-style OpenAI-compatible routes, not native OpenAI endpoints
- No native OpenAI-only request shaping: no `service_tier`, no Responses `store`, no prompt-cache hints
- Hidden OpenClaw attribution headers are not injected on custom proxy URLs

---

## Regional Hosting / Data Routing

- Hosted MiniMax/Kimi/GLM variants also exist on OpenRouter with region-pinned endpoints
- Use the regional variant there to keep traffic in your chosen jurisdiction while still using `models.mode: "merge"` for Anthropic/OpenAI fallbacks
- Local-only remains the strongest privacy path; hosted regional routing is the middle ground

---

## Troubleshooting

**Gateway can't reach proxy?** `curl http://127.0.0.1:1234/v1/models`

**LM Studio model unloaded?** Reload; cold start is a common "hanging" cause.

**Context errors?** Lower `contextWindow` or raise your server limit.

**Safety note:** Local models skip provider-side filters; keep agents narrow and compaction on to limit prompt injection blast radius.

---

## Related

- [provider-ollama.md](provider-ollama.md) — Simplest local model setup
- [provider-vllm.md](provider-vllm.md) — vLLM inference server
- [provider-sglang.md](provider-sglang.md) — SGLang inference proxy
- [provider-litellm.md](provider-litellm.md) — LiteLLM unified proxy
- [local-vs-cloud.md](local-vs-cloud.md) — Local vs cloud model comparison
