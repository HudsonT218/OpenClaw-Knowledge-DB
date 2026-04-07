# Alibaba Provider (Wan Video)

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/alibaba.md (2026-04-07)

---

## Overview

The `alibaba` provider gives direct access to Alibaba's Wan video generation models via Model Studio (DashScope). It is distinct from the `qwen` provider — use `alibaba/` for Wan-only video generation, and `qwen/` for Qwen text + Wan via the unified DashScope endpoint.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `alibaba` |
| Auth env var | `MODELSTUDIO_API_KEY` (also: `DASHSCOPE_API_KEY`, `QWEN_API_KEY`) |
| Capability | Video generation only |

---

## CLI Setup

```bash
openclaw onboard --auth-choice qwen-standard-api-key
```

Then set the default video model:

```bash
openclaw config set agents.defaults.videoGenerationModel.primary "alibaba/wan2.6-t2v"
```

---

## Config Snippet

```json5
{
  env: { MODELSTUDIO_API_KEY: "sk-..." },
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "alibaba/wan2.6-t2v",
      },
    },
  },
}
```

---

## Available Models

| Model ref | Description |
|-----------|-------------|
| `alibaba/wan2.6-t2v` | Text-to-video |
| `alibaba/wan2.6-i2v` | Image-to-video |
| `alibaba/wan2.6-r2v` | Reference video-to-video |
| `alibaba/wan2.6-r2v-flash` | Fast reference video variant |
| `alibaba/wan2.7-r2v` | Updated reference video model |

---

## Constraints

| Parameter | Limit |
|-----------|-------|
| Videos per request | 1 |
| Image inputs | 1 maximum |
| Video inputs | Up to 4 |
| Max duration | 10 seconds |
| Reference content | Remote HTTP/HTTPS URLs only |

Supported params: `size`, `aspectRatio`, `resolution`, `audio`, `watermark`.

---

## Notes

- The `alibaba` and `qwen` providers share the same API key credentials.
- Reference images/videos must be accessible via HTTP/HTTPS URL (local paths not supported).
- For Qwen text model access alongside video generation, use the `qwen` provider instead.

---

## See Also

- [Qwen Provider](provider-qwen.md)
- [Video Generation Guide](../08-creative-use-cases/video-generation-guide.md)
- [Providers Reference](providers-reference.md)
