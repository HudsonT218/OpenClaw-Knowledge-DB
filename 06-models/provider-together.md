# Together AI Provider

**Last Updated**: 2026-04-07 (Session 49 — corrected context windows to exact values for Llama 3.3 and DeepSeek V3.1)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/together.md (2026-04-07)

---

## Overview

**Together AI** provides an OpenAI-compatible inference API hosting a broad catalog of open-source models including Llama, Kimi, DeepSeek, GLM, and Wan video generation. The provider identifier is `together`.

---

## Authentication

```bash
# Interactive
openclaw onboard --auth-choice together-api-key

# Non-interactive
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice together-api-key \
  --together-api-key "$TOGETHER_API_KEY"

# Manual env var
export TOGETHER_API_KEY="..."
```

API base URL: `https://api.together.xyz/v1`

For daemon deployments, add `TOGETHER_API_KEY` to `~/.openclaw/.env`.

### Manual Config

```json5
{
  env: { TOGETHER_API_KEY: "..." },
  agents: {
    defaults: {
      model: { primary: "together/moonshotai/Kimi-K2.5" },
    },
  },
}
```

---

## Models

### Text / Multimodal Models

| Model Ref | Context | Input Types | Notes |
|-----------|---------|-------------|-------|
| `together/moonshotai/Kimi-K2.5` | 262,144 | text + image | Default — reasoning enabled |
| `together/deepseek-ai/DeepSeek-R1` | 131,072 | text | Reasoning model |
| `together/meta-llama/Llama-4-Scout-17B-16E-Instruct` | 10M | text + image | Ultra-high context |
| `together/meta-llama/Llama-4-Maverick-17B-128E-Instruct-FP8` | 20,000,000 | text + image | Largest context |
| `together/zai-org/GLM-4.7` | 202,752 | text | GLM 4.7 Fp8 |
| `together/moonshotai/Kimi-K2-Instruct-0905` | 262,144 | text | Secondary Kimi text model |
| `together/meta-llama/Llama-3.3-70B-Instruct-Turbo` | 131,072 | text | Llama 3.3 |
| `together/deepseek-ai/DeepSeek-V3.1` | 131,072 | text | DeepSeek V3.1 |

### Video Generation

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "together/Wan-AI/Wan2.2-T2V-A14B",
      },
    },
  },
}
```

Supports text-to-video and image-reference workflows.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 | Verify `TOGETHER_API_KEY`. Get key at api.together.ai. |
| Model not found | Some models may require approval on Together AI. Check the Together AI catalog. |
| Daemon missing key | Add key to `~/.openclaw/.env`. |
