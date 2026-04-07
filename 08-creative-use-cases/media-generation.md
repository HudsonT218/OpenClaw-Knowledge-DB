# Media Generation

**Last Updated**: 2026-04-07 (Session 7)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/media-overview

## Overview

OpenClaw generates images, videos, and music, understands inbound media, and speaks replies aloud with text-to-speech. All media capabilities are tool-driven: the agent decides when to use them based on context, and each tool only appears when at least one backing provider is configured.

---

## Capabilities at a Glance

| Capability | Tool | Providers | Notes |
|------------|------|-----------|-------|
| Image generation | `image_generate` | ComfyUI, fal, Google, MiniMax, OpenAI, Vydra | Creates or edits images from text prompts or references |
| Video generation | `video_generate` | Alibaba, BytePlus, ComfyUI, fal, Google, MiniMax, OpenAI, Qwen, Runway, Together, Vydra, xAI | Text/image/video-to-video |
| Music generation | `music_generate` | ComfyUI, Google, MiniMax | Creates music or audio tracks from text prompts |
| Text-to-speech (TTS) | `tts` | ElevenLabs, Microsoft, MiniMax, OpenAI | Converts outbound replies to spoken audio |
| Media understanding | (automatic) | Any vision/audio-capable model + CLI fallbacks | Summarizes inbound images, audio, and video |

---

## Provider Capability Matrix

| Provider | Image | Video | Music | TTS | STT/Transcription |
|----------|-------|-------|-------|-----|-------------------|
| Alibaba | ✓ | | | | |
| BytePlus | ✓ | | | | |
| ComfyUI | ✓ | ✓ | ✓ | | |
| Deepgram | ✓ | | | | |
| ElevenLabs | ✓ | | | ✓ | |
| fal | ✓ | ✓ | | | |
| Google | ✓ | ✓ | ✓ | ✓ | |
| Microsoft | ✓ | | | ✓ | |
| MiniMax | ✓ | ✓ | ✓ | ✓ | |
| OpenAI | ✓ | ✓ | ✓ | ✓ | ✓ |
| Qwen | ✓ | | | | |
| Runway | ✓ | | | | |
| Together | ✓ | | | | |
| Vydra | ✓ | ✓ | | | |
| xAI | ✓ | | | | |

Media understanding uses any vision/audio-capable model registered in your provider config. Most multimodal LLM providers (Anthropic, Google, OpenAI) also understand inbound media when configured as the active reply model.

---

## How Async Generation Works

Image generation and TTS are **synchronous** — they complete inline with the reply.

Video and music generation are **asynchronous** (tasks):
1. Agent calls `video_generate` or `music_generate`
2. OpenClaw submits request to provider and returns a task ID immediately
3. Job is tracked in the background task ledger
4. Agent continues responding to other messages while the job runs
5. When provider finishes, OpenClaw wakes the agent to post the finished media to the original channel

---

## Image Generation

Providers: ComfyUI, fal, Google, MiniMax, OpenAI, Vydra

Supports text-to-image, image-to-image editing, and reference-based generation. Config lives under `tools.image` or per-agent.

---

## Video Generation

Providers: Alibaba, BytePlus, ComfyUI, fal, Google, MiniMax, OpenAI, Qwen, Runway, Together, Vydra, xAI

Supports:
- **Text-to-video**: generate video from a text prompt
- **Image-to-video**: animate a reference image
- **Video-to-video**: transform or extend existing video

Runs as a background task. Processing typically takes 30 seconds to several minutes depending on the provider and length.

---

## Music Generation

Providers: ComfyUI, Google, MiniMax

Generates music or audio tracks from text prompts (style, mood, instrumentation). Runs as a background task.

---

## Text-to-Speech (TTS)

Providers: ElevenLabs, Microsoft, MiniMax, OpenAI

Converts outbound agent replies to spoken audio. Delivered as audio to compatible channels (voice calls, mobile). Configure the voice, provider, and speed per agent.

---

## Media Understanding (Inbound)

No explicit tool call needed — the agent automatically understands attached media when:
- A vision-capable model is configured as the reply model (Anthropic Claude, Google Gemini, OpenAI GPT-4o)
- Audio/video transcription providers are configured (e.g., OpenAI Whisper for STT)

Supported inbound types: images, audio files, video clips.

---

## Practical Examples

### Image generation
```
"Generate a watercolor painting of a lobster on a beach at sunset"
→ Agent calls image_generate with the prompt
→ Image delivered inline in the reply
```

### Video generation (async)
```
"Make a 5-second video of waves crashing on the shore"
→ Agent calls video_generate, returns task ID
→ Continues responding to other messages
→ When done, posts the video to the original channel
```

### TTS in a voice-enabled channel
```
Configure ElevenLabs or OpenAI TTS provider
→ Agent speaks replies aloud in voice channels
→ Configure voice, speed, and model per agent
```

### Inbound image understanding
```
User sends a photo of a receipt
→ Agent automatically reads it (no special setup, if using a vision model)
→ "I see a restaurant receipt for $42.50 from Pizza Palace..."
```

---

## ComfyUI: Local Hosting

ComfyUI is the only provider that supports **Image + Video + Music** and runs locally. Useful for:
- Privacy (no cloud API calls for media)
- Custom workflows and model fine-tunes
- Bulk generation without API costs

Requires ComfyUI running as a local service and configured under your provider list.

---

## Related

- [Tools Reference](../03-optimal-setups/tools-reference.md) — full built-in tools list
- [Background Tasks](../03-optimal-setups/background-tasks-and-taskflow.md) — how async tasks are tracked
- [Providers Reference](../06-models/providers-reference.md) — all providers with config notes
