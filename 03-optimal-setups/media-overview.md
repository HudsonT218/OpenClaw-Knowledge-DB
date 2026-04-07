# Media Overview

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/media-overview.md

## Overview

OpenClaw generates images, videos, and music; understands inbound media (images, audio, video); and speaks replies aloud with text-to-speech. All media capabilities are tool-driven — the agent decides when to use them based on the conversation. Each tool only appears when at least one backing provider is configured.

---

## Capabilities at a Glance

| Capability | Tool | Providers | What It Does |
|------------|------|-----------|--------------|
| Image generation | `image_generate` | ComfyUI, fal, Google, MiniMax, OpenAI, Vydra | Creates or edits images from text prompts or references |
| Video generation | `video_generate` | Alibaba, BytePlus, ComfyUI, fal, Google, MiniMax, OpenAI, Qwen, Runway, Together, Vydra, xAI | Creates videos from text, images, or existing videos |
| Music generation | `music_generate` | ComfyUI, Google, MiniMax | Creates music or audio tracks from text prompts |
| Text-to-speech (TTS) | `tts` | ElevenLabs, Microsoft, MiniMax, OpenAI | Converts outbound replies to spoken audio |
| Media understanding | (automatic) | Any vision/audio-capable model provider, plus CLI fallbacks | Summarizes inbound images, audio, and video |

---

## Provider Capability Matrix

| Provider | Image | Video | Music | TTS | STT / Transcription | Media Understanding |
|----------|-------|-------|-------|-----|---------------------|---------------------|
| Alibaba | | Yes | | | | |
| BytePlus | | Yes | | | | |
| ComfyUI | Yes | Yes | Yes | | | |
| Deepgram | | | | | Yes | |
| ElevenLabs | | | | Yes | | |
| fal | Yes | Yes | | | | |
| Google | Yes | Yes | Yes | | | Yes |
| Microsoft | | | | Yes | | |
| MiniMax | Yes | Yes | Yes | Yes | | |
| OpenAI | Yes | Yes | | Yes | Yes | Yes |
| Qwen | | Yes | | | | |
| Runway | | Yes | | | | |
| Together | | Yes | | | | |
| Vydra | Yes | Yes | | | | |
| xAI | | Yes | | | | |

> **Note**: Media understanding uses any vision-capable or audio-capable model registered in your provider config. Most LLM providers with multimodal models (Anthropic, Google, OpenAI, etc.) can also understand inbound media when configured as the active reply model.

---

## How Async Generation Works

Video and music generation run as **background tasks** because provider processing typically takes 30 seconds to several minutes:

1. The agent calls `video_generate` or `music_generate`
2. OpenClaw submits the request to the provider
3. A task ID is returned immediately and tracked in the task ledger
4. The agent continues responding to other messages while the job runs
5. When the provider finishes, OpenClaw wakes the agent to post the finished media back into the original channel

**Image generation and TTS are synchronous** and complete inline with the reply.

---

## Configuration

Each media tool activates only when a compatible provider is configured. Add providers in `~/.openclaw/openclaw.json`:

```json
{
  "models": {
    "providers": {
      "openai": { "apiKey": "sk-..." },
      "fal": { "apiKey": "your-fal-key" },
      "runway": { "apiKey": "your-runway-key" }
    }
  }
}
```

---

## Related Docs

- [Image Generation Guide](../08-creative-use-cases/image-generation-guide.md) — generating and editing images
- [Video Generation Guide](../08-creative-use-cases/video-generation-guide.md) — text-to-video, image-to-video
- [Music Generation Guide](../08-creative-use-cases/music-generation-guide.md) — creating music tracks
- [TTS Guide](tts-guide.md) — text-to-speech configuration
- [Nodes Media Understanding](../01-getting-started/nodes-media-understanding.md) — understanding inbound media
