# Vydra

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/vydra.md (primary — scraped directly)

## Overview

The bundled Vydra plugin adds:

- **Image generation** via `vydra/grok-imagine`
- **Video generation** via `vydra/veo3` and `vydra/kling`
- **Speech synthesis** via Vydra's ElevenLabs-backed TTS route

OpenClaw uses the same `VYDRA_API_KEY` for all three capabilities.

---

## Important: Use the www Base URL

Use `https://www.vydra.ai/api/v1`.

Vydra's apex host (`https://vydra.ai/api/v1`) currently redirects to `www`. Some HTTP clients drop `Authorization` on that cross-host redirect, which turns a valid API key into a misleading auth failure. The bundled plugin uses the `www` base URL directly to avoid that.

---

## Setup

```bash
openclaw onboard --auth-choice vydra-api-key
```

Or set the env var directly:

```bash
export VYDRA_API_KEY="vydra_live_..."
```

---

## Image Generation

Default image model: `vydra/grok-imagine`

```json5
{
  agents: {
    defaults: {
      imageGenerationModel: {
        primary: "vydra/grok-imagine",
      },
    },
  },
}
```

Current bundled support is **text-to-image only**. Vydra's hosted edit routes expect remote image URLs, and OpenClaw does not add a Vydra-specific upload bridge in the bundled plugin yet.

---

## Video Generation

Registered video models:

| Model | Type |
|-------|------|
| `vydra/veo3` | Text-to-video |
| `vydra/kling` | Image-to-video |

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "vydra/veo3",
      },
    },
  },
}
```

**Notes:**
- `vydra/veo3` is bundled as text-to-video only
- `vydra/kling` currently requires a remote image URL reference. Local file uploads are rejected up front
- The bundled plugin stays conservative and does not forward undocumented style knobs such as aspect ratio, resolution, watermark, or generated audio

---

## Speech Synthesis

Set Vydra as the speech provider:

```json5
{
  messages: {
    tts: {
      provider: "vydra",
      providers: {
        vydra: {
          apiKey: "${VYDRA_API_KEY}",
          voiceId: "21m00Tcm4TlvDq8ikWAM",
        },
      },
    },
  },
}
```

**Defaults:**
- Model: `elevenlabs/tts`
- Voice ID: `21m00Tcm4TlvDq8ikWAM`

The bundled plugin currently exposes one known-good default voice and returns MP3 audio files.

---

## Related

- [providers-reference.md](providers-reference.md) — Provider directory
- [../08-creative-use-cases/image-generation-guide.md](../08-creative-use-cases/image-generation-guide.md) — Image generation
- [../08-creative-use-cases/video-generation-guide.md](../08-creative-use-cases/video-generation-guide.md) — Video generation
