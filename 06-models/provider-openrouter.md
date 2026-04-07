# OpenRouter Provider

**Last Updated**: 2026-04-07 (Session 21)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/openrouter.md (2026-04-07)

---

## Overview

**OpenRouter** is a unified API gateway that routes requests to 100+ models from many providers through a single OpenAI-compatible endpoint. Using OpenRouter with OpenClaw lets you access any supported model without managing individual API keys.

---

## Authentication

```bash
# Interactive
openclaw onboard --auth-choice openrouter-api-key

# Manual
export OPENROUTER_API_KEY="sk-or-..."
```

### Manual Config

```json5
{
  env: { OPENROUTER_API_KEY: "sk-or-..." },
  agents: {
    defaults: {
      model: { primary: "openrouter/auto" },
    },
  },
}
```

---

## Model References

All OpenRouter models follow the pattern `openrouter/<provider>/<model>`:

```bash
# Use auto-routing (OpenRouter selects best model)
openclaw models set openrouter/auto

# Use a specific model
openclaw models set openrouter/anthropic/claude-opus-4-6
openclaw models set openrouter/openai/gpt-5
openclaw models set openrouter/google/gemini-3.1-pro-preview
```

The default onboarding preset uses `openrouter/auto` which lets OpenRouter choose the most capable available model.

---

## OpenClaw-Specific Features

### Header Attribution
Requests to OpenRouter include automatic headers:
- `HTTP-Referer: https://openclaw.ai`
- OpenRouter category headers for analytics

### Anthropic Cache Preservation
On verified OpenRouter routes to Anthropic models, OpenClaw preserves **cache control markers** for prompt-cache reuse — improving cost efficiency on repeated system prompts.

### Thinking Model Support
OpenClaw maps `/think` levels to OpenRouter's reasoning payloads on supported non-auto routes. `openrouter/auto` and unsupported models skip reasoning injection.

### Gemini Integration
Gemini-backed refs via OpenRouter maintain thought-signature sanitation for clean responses.

### Provider Routing Parameters
Pass OpenRouter-specific routing metadata through model configuration for fine-grained control.

---

## Limitations

| Limitation | Detail |
|-----------|--------|
| OpenAI-native features | `store`, reasoning payloads, and prompt-caching hints are not forwarded through the proxy |
| Non-OpenRouter proxies | Don't receive OpenClaw's special headers or cache markers |
| `openrouter/auto` | Skips reasoning injection — use explicit model refs for thinking support |
| Attribution headers | Only applied on `openrouter/` prefixed routes |

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 | Verify `OPENROUTER_API_KEY` starts with `sk-or-`. Check at openrouter.ai. |
| Model unavailable | Some models require credits or specific plans on OpenRouter. |
| Reasoning not working | Use an explicit model ref (not `auto`) that supports reasoning. |
| Cache miss on Anthropic models | Ensure you're using a verified OpenRouter→Anthropic route, not a proxy chain. |
