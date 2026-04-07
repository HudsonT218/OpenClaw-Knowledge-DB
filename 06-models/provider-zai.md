# Z.AI Provider (GLM Models)

**Last Updated**: 2026-04-07 (Session 21)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/zai.md (2026-04-07)
- https://docs.openclaw.ai/providers/glm.md (2026-04-07)

---

## Overview

**Z.AI** is the API platform for **GLM** models (from Zhipu AI). OpenClaw uses the provider identifier `zai` for all GLM model access. The GLM page in the docs redirects to Z.AI — these are the same provider.

---

## Authentication

Multiple onboarding paths are available for different regions and plan types:

```bash
# Auto-detect (recommended)
openclaw onboard --auth-choice zai-api-key

# Coding Plan — Global
openclaw onboard --auth-choice zai-coding-global

# Coding Plan — China
openclaw onboard --auth-choice zai-coding-cn

# General API — Global
openclaw onboard --auth-choice zai-global

# General API — China
openclaw onboard --auth-choice zai-cn
```

Uses Bearer token authentication. Obtain an API key from the Z.AI console.

### Manual Config

```json5
{
  env: { ZAI_API_KEY: "sk-..." },
  agents: {
    defaults: {
      model: { primary: "zai/glm-5" },
    },
  },
}
```

---

## Models

The bundled catalog includes 13 GLM variants:

| Model Ref | Series | Notes |
|-----------|--------|-------|
| `zai/glm-5.1` | GLM 5 | Latest, most capable |
| `zai/glm-5` | GLM 5 | Default model |
| `zai/glm-5-turbo` | GLM 5 | Faster variant |
| `zai/glm-5v-turbo` | GLM 5 | Vision turbo |
| `zai/glm-4.7` | GLM 4.7 | |
| `zai/glm-4.7-flash` | GLM 4.7 | Fast |
| `zai/glm-4.7-flashx` | GLM 4.7 | Even faster |
| `zai/glm-4.6` | GLM 4.6 | |
| `zai/glm-4.6v` | GLM 4.6 | Vision |
| `zai/glm-4.5` | GLM 4.5 | |
| `zai/glm-4.5-air` | GLM 4.5 | Lightweight |
| `zai/glm-4.5-flash` | GLM 4.5 | Fast |
| `zai/glm-4.5v` | GLM 4.5 | Vision |

**Unknown GLM-5 model IDs** forward-resolve using glm-4.7 metadata templates, enabling forward-compatibility with newly released models.

---

## Technical Notes

- `tool_stream: true` is enabled by default for Z.AI requests.
- API endpoint: `https://open.bigmodel.cn/api/paas/v4/` (global) or China regional endpoint.
- Regional endpoint selection is automatic based on `--auth-choice` used during onboarding.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 / auth failed | Check `ZAI_API_KEY` value. Verify you're using the right endpoint (global vs CN). |
| Model not found | Run `openclaw models list zai/` for available models. GLM catalog updates frequently. |
| China endpoint timeouts | Use the CN onboarding option: `--auth-choice zai-cn` or `zai-coding-cn`. |
