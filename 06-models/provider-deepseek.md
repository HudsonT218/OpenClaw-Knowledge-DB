# DeepSeek Provider

**Last Updated**: 2026-04-07 (Session 48 — added non-interactive setup; updated model descriptions to V3.2)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/deepseek.md (2026-04-07)

---

## Overview

DeepSeek provides powerful AI models with an OpenAI-compatible API. The `deepseek` provider includes both a standard chat model and a reasoning model with chain-of-thought capabilities.

---

## Authentication

```bash
# Interactive
openclaw onboard --auth-choice deepseek-api-key

# Non-interactive
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice deepseek-api-key \
  --deepseek-api-key "$DEEPSEEK_API_KEY" \
  --skip-health \
  --accept-risk

# Manual env var
export DEEPSEEK_API_KEY="sk-..."
```

API base URL: `https://api.deepseek.com`  
Obtain API key from: `platform.deepseek.com`

### Manual Config

```json5
{
  env: { DEEPSEEK_API_KEY: "sk-..." },
  agents: {
    defaults: {
      model: { primary: "deepseek/deepseek-chat" },
    },
  },
}
```

For daemon deployments, ensure `DEEPSEEK_API_KEY` is in `~/.openclaw/.env`.

---

## Models

| Model Ref | Context | Max Output | Notes |
|-----------|---------|------------|-------|
| `deepseek/deepseek-chat` | 131,072 tokens | 8,192 tokens | Default — DeepSeek V3.2 non-thinking surface |
| `deepseek/deepseek-reasoner` | 131,072 tokens | 65,536 tokens | Reasoning-enabled V3.2 surface (chain-of-thought) |

Both models:
- Support streaming
- Accept text input
- Are OpenAI-API-compatible

### Reasoning Model Notes

`deepseek-reasoner` is a chain-of-thought model that uses significantly more output tokens for internal reasoning steps. The 65,536-token max output budget accommodates deep reasoning chains. Map `/think` directives to enable it.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 | Verify `DEEPSEEK_API_KEY` via `openclaw models status`. |
| High latency on reasoner | Expected — DeepSeek Reasoner runs long chain-of-thought passes. Use `deepseek-chat` for interactive tasks. |
| Daemon missing key | Add `DEEPSEEK_API_KEY` to `~/.openclaw/.env`. |
