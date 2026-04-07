# Vercel AI Gateway Provider

**Last Updated**: 2026-04-07 (Session 46 — corrected auth-choice flag name)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/vercel-ai-gateway.md (2026-04-07)

---

## Overview

Vercel AI Gateway aggregates hundreds of AI models behind a single endpoint with Anthropic Messages API compatibility. OpenClaw normalizes shorthand model references to full provider paths at runtime.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `vercel-ai-gateway` |
| Auth env var | `AI_GATEWAY_API_KEY` |
| API style | Anthropic Messages compatible |
| Model discovery | Automatic (queries `/v1/models`) |

---

## CLI Setup

Interactive:

```bash
openclaw onboard --auth-choice ai-gateway-api-key
```

Non-interactive:

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice ai-gateway-api-key \
  --ai-gateway-api-key "$AI_GATEWAY_API_KEY"
```

---

## Config Snippet

```json5
{
  env: { AI_GATEWAY_API_KEY: "your-key" },
  agents: {
    defaults: {
      model: { primary: "vercel-ai-gateway/anthropic/claude-opus-4.6" },
    },
  },
}
```

---

## Model Reference Format

OpenClaw normalizes shorthand at runtime:

| Shorthand | Resolves to |
|-----------|-------------|
| `vercel-ai-gateway/claude-opus-4.6` | `vercel-ai-gateway/anthropic/claude-opus-4.6` |
| `vercel-ai-gateway/gpt-5.4` | `vercel-ai-gateway/openai/gpt-5.4` |
| `vercel-ai-gateway/gemini-2.0-flash` | `vercel-ai-gateway/google/gemini-2.0-flash` |

Use the full path with provider prefix for explicit control; shorthand works for common models.

---

## Notes

- Model discovery is automatic — available models are fetched from the gateway's `/v1/models` endpoint.
- For daemon deployments, set `AI_GATEWAY_API_KEY` in `~/.openclaw/.env`.
- The gateway is suitable as a centralized proxy when using Vercel's AI platform.

---

## See Also

- [Cloudflare AI Gateway Provider](provider-cloudflare.md)
- [LiteLLM Provider](provider-litellm.md)
- [Providers Reference](providers-reference.md)
