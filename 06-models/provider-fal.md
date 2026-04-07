# fal Provider

**Last Updated**: 2026-04-07 (Session 21)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/fal.md (2026-04-07)

---

## Overview

**fal** (fal.ai) is a media generation platform specializing in image and video generation. It provides fast, high-quality generation via hosted models with a queue-based architecture for video jobs.

---

## Authentication

```bash
# Interactive
openclaw onboard --auth-choice fal-api-key

# Manual
export FAL_KEY="fal_..."
# Fallback
export FAL_API_KEY="fal_..."
```

---

## Default Models

| Type | Default Model |
|------|--------------|
| Image generation | `fal/fal-ai/flux/dev` |
| Video generation | `fal/fal-ai/minimax/video-01-live` |

---

## Configuration

```json5
{
  env: { FAL_KEY: "fal_..." },
  agents: {
    defaults: {
      imageGenerationModel: { primary: "fal/fal-ai/flux/dev" },
      videoGenerationModel: { primary: "fal/fal-ai/minimax/video-01-live" },
    },
  },
}
```

---

## Image Generation

- Up to **4 images per request**
- Editing enabled for a **single reference image**
- Supports `size`, `aspectRatio`, and `resolution` parameters

**Important limitation**: The fal image edit endpoint **does not support `aspectRatio` overrides**. Use `size` or `resolution` for edit requests.

---

## Video Generation

fal uses a **queue-based system** for video generation (submit → status poll → result):

1. Submit generation request
2. OpenClaw polls the job status
3. Returns video when complete

Supports two input workflows:
- **Text-to-video**: Prompt only
- **Image reference**: Provide a reference image alongside the prompt

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 | Verify `FAL_KEY` is set. Check at fal.ai dashboard. |
| Video job timeout | fal video jobs can take 30–120 seconds. Check status manually at fal.ai if needed. |
| Image aspect ratio error on edit | Remove `aspectRatio` from edit requests; use `size` instead. |
| Model not found | Check fal.ai model catalog — model IDs change with new releases. |
