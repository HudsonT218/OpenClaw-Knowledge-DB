# Qwen Provider (Alibaba)

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/qwen.md (2026-04-07)

---

## Overview

Qwen is Alibaba's first-class bundled provider (`qwen`) exposing the Qwen3 text and coding model family via DashScope endpoints. A separate `alibaba` provider covers Wan video generation.

> **Note:** Qwen OAuth (free-tier) has been removed. API key is required.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `qwen` |
| Auth env var | `QWEN_API_KEY` (also: `MODELSTUDIO_API_KEY`, `DASHSCOPE_API_KEY`) |
| API style | OpenAI-compatible |
| Base URL | `https://dashscope.aliyuncs.com/compatible-mode/v1` |

---

## CLI Setup

```bash
# Global (pay-as-you-go)
openclaw onboard --auth-choice qwen-standard-api-key

# China region
openclaw onboard --auth-choice qwen-standard-api-key-cn

# Coding Plan (global)
openclaw onboard --auth-choice qwen-api-key

# Coding Plan (China)
openclaw onboard --auth-choice qwen-api-key-cn
```

Or set directly:

```bash
export QWEN_API_KEY="sk-..."
openclaw models set qwen/qwen3.5-plus
```

---

## Config Snippet

```json5
{
  env: { QWEN_API_KEY: "sk-..." },
  agents: {
    defaults: {
      model: { primary: "qwen/qwen3.5-plus" },
    },
  },
}
```

---

## Built-in Catalog

| Model ref | Context | Notes |
|-----------|---------|-------|
| `qwen/qwen3.5-plus` | 1,000,000 | Default; global endpoint |
| `qwen/qwen3.6-plus` | 1,000,000 | Standard endpoints only |
| `qwen/qwen3-max-2026-01-23` | 262,144 | — |
| `qwen/qwen3-coder-plus` | — | Coding-optimized |
| `qwen/qwen3-coder-next` | — | Next-gen coder |
| `qwen/glm-5` | — | Partner model (via DashScope) |
| `qwen/kimi-k2.5` | — | Partner model (via DashScope) |
| `qwen/minimax-m2.5` | — | Partner model (via DashScope) |

---

## Video Generation

Qwen also supports Wan video generation via DashScope:

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "qwen/wan2.6-t2v",
      },
    },
  },
}
```

Available Wan models: `wan2.6-t2v`, `wan2.6-i2v`, `wan2.6-r2v`, and variants. Max 10 seconds, single output video per request.

---

## Notes

- `DASHSCOPE_API_KEY` and `MODELSTUDIO_API_KEY` are accepted as legacy aliases for `QWEN_API_KEY`.
- Use the `alibaba/` provider prefix for Wan-only access without Qwen text models.
- The Coding Plan variants use a separate endpoint for cost-optimized coding workflows.

---

## See Also

- [Alibaba Provider](provider-alibaba.md)
- [Providers Reference](providers-reference.md)
- [Video Generation Guide](../08-creative-use-cases/video-generation-guide.md)
