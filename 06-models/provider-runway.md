# Runway Provider (Video Generation)

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/runway.md (2026-04-07)

---

## Overview

Runway is a bundled video generation provider using the Gen-4 model family. Supports text-to-video, image-to-video, and video-to-video modes.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `runway` |
| Auth env vars | `RUNWAYML_API_SECRET`, `RUNWAY_API_KEY` |
| Default model | `runway/gen4.5` |
| Capability | Video generation |

---

## CLI Setup

```bash
export RUNWAYML_API_SECRET="your-api-key"
openclaw config set agents.defaults.videoGenerationModel.primary "runway/gen4.5"
```

Or via onboarding:

```bash
openclaw onboard --auth-choice runway-api-key
```

---

## Config Snippet

```json5
{
  env: { RUNWAYML_API_SECRET: "your-api-key" },
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "runway/gen4.5",
      },
    },
  },
}
```

---

## Available Models and Modes

| Model | Mode | Input |
|-------|------|-------|
| `runway/gen4.5` | Text-to-video | Text prompt only |
| `runway/gen4.5` | Image-to-video | Single image (local or remote) |
| `runway/gen4_aleph` | Video-to-video | Single video (local or remote) |

---

## Supported Formats and Parameters

- **Text-to-video:** 16:9 and 9:16 aspect ratios
- **Image-to-video:** Local images supported via data URIs
- **Video-to-video:** Local video references via data URIs

Other shared video generation parameters (duration, resolution, seed) follow the standard video generation tool spec.

---

## Notes

- Runway uses an asynchronous job model: the request returns a job ID, and OpenClaw polls for completion.
- Local files are submitted as base64-encoded data URIs.
- See the [Video Generation Guide](../08-creative-use-cases/video-generation-guide.md) for full async lifecycle details.

---

## See Also

- [Video Generation Guide](../08-creative-use-cases/video-generation-guide.md)
- [fal Provider](provider-fal.md)
- [Providers Reference](providers-reference.md)
