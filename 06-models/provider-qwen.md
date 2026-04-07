# Qwen Provider (Alibaba)

**Last Updated**: 2026-04-07 (Session 49 — added context windows for coder models; added plan types/endpoints table with global/intl endpoint)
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

### Plan Types and Endpoints

| Plan | Region | Auth choice | Endpoint |
|------|--------|-------------|----------|
| Standard (pay-as-you-go) | China | `qwen-standard-api-key-cn` | `dashscope.aliyuncs.com/compatible-mode/v1` |
| Standard (pay-as-you-go) | Global | `qwen-standard-api-key` | `dashscope-intl.aliyuncs.com/compatible-mode/v1` |
| Coding Plan (subscription) | China | `qwen-api-key-cn` | `coding.dashscope.aliyuncs.com/v1` |
| Coding Plan (subscription) | Global | `qwen-api-key` | `coding-intl.dashscope.aliyuncs.com/v1` |

The provider auto-selects the endpoint based on your auth choice. If you want `qwen3.6-plus`, prefer the **Standard (pay-as-you-go)** endpoint — Coding Plan support can lag behind the public catalog.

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
| `qwen/qwen3-coder-plus` | 1,000,000 | Coding-optimized |
| `qwen/qwen3-coder-next` | 262,144 | Next-gen coder |
| `qwen/glm-4.7` | 202,752 | Partner model via DashScope |
| `qwen/glm-5` | 202,752 | Partner model via DashScope |
| `qwen/kimi-k2.5` | 262,144 | Partner model via DashScope (text + image) |
| `qwen/MiniMax-M2.5` | 1,000,000 | Partner model via DashScope — reasoning enabled |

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

Available Wan video models:

| Model | Type |
|-------|------|
| `qwen/wan2.6-t2v` | Text-to-video (default) |
| `qwen/wan2.6-i2v` | Image-to-video |
| `qwen/wan2.6-r2v` | Reference video |
| `qwen/wan2.6-r2v-flash` | Reference video (fast) |
| `qwen/wan2.7-r2v` | Reference video v2.7 |

Video generation limits:
- Up to **1** output video per request
- Up to **1** input image; up to **4** input videos
- Max **10 seconds** duration
- Supports `size`, `aspectRatio`, `resolution`, `audio`, `watermark`
- Reference image/video mode requires **remote `http(s)` URLs** — local file paths are rejected

**Note:** Multimodal surfaces (video gen, video understanding via `qwen-vl-max-latest`) use **Standard DashScope endpoints**, not Coding Plan endpoints. OpenClaw auto-maps the configured Qwen region to the correct DashScope AIGC host for video submissions.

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
