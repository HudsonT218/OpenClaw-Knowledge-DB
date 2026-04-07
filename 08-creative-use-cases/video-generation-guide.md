# Video Generation Guide

**Last Updated**: 2026-04-07 (Session 8 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/video-generation
- https://docs.openclaw.ai/tools/media-overview

## Overview

OpenClaw agents can generate videos from text prompts, reference images, or existing videos. Twelve provider backends are supported. The agent picks the right provider automatically based on configuration and available API keys.

The `video_generate` tool only appears when at least one video-generation provider is available.

**Three runtime modes:**

| Mode | Triggered when |
|------|---------------|
| `generate` | Text-to-video with no reference media |
| `imageToVideo` | Request includes one or more reference images |
| `videoToVideo` | Request includes one or more reference videos |

---

## Quick Start

1. Set an API key:
```bash
export GEMINI_API_KEY="your-key"
```

2. Optionally pin a default model:
```bash
openclaw config set agents.defaults.videoGenerationModel.primary "google/veo-3.1-fast-generate-preview"
```

3. Ask the agent: _"Generate a 5-second cinematic video of a friendly lobster surfing at sunset."_

---

## How Async Generation Works

Video generation is **asynchronous**:

1. OpenClaw submits the request and immediately returns a task ID.
2. The provider processes in the background (typically 30 seconds to 5 minutes).
3. When the video is ready, OpenClaw wakes the same session with an internal completion event.
4. The agent posts the finished video back into the original conversation.

**Duplicate prevention**: While a job is in flight, duplicate `video_generate` calls in the same session return the current task status instead of starting another generation.

### Task lifecycle states

| State | Description |
|-------|-------------|
| `queued` | Task created, waiting for provider to accept |
| `running` | Provider is processing (30 seconds to 5 minutes) |
| `succeeded` | Video ready; agent wakes and posts to conversation |
| `failed` | Provider error or timeout; agent wakes with error details |

Track status from CLI:
```bash
openclaw tasks list
openclaw tasks show <taskId>
openclaw tasks cancel <taskId>
```

Use `action: "status"` to check without triggering a new generation:
```json5
{ "action": "status" }
```

---

## Supported Providers

| Provider | Default model | Text | Image ref | Video ref | API key |
|----------|-------------|------|-----------|-----------|---------|
| Alibaba | `wan2.6-t2v` | Yes | Yes (remote URL) | Yes (remote URL) | `MODELSTUDIO_API_KEY` |
| BytePlus | `seedance-1-0-lite-t2v-250428` | Yes | 1 image | No | `BYTEPLUS_API_KEY` |
| ComfyUI | `workflow` | Yes | 1 image | No | `COMFY_API_KEY` or `COMFY_CLOUD_API_KEY` |
| fal | `fal-ai/minimax/video-01-live` | Yes | 1 image | No | `FAL_KEY` |
| Google | `veo-3.1-fast-generate-preview` | Yes | 1 image | 1 video | `GEMINI_API_KEY` |
| MiniMax | `MiniMax-Hailuo-2.3` | Yes | 1 image | No | `MINIMAX_API_KEY` |
| OpenAI | `sora-2` | Yes | 1 image | 1 video | `OPENAI_API_KEY` |
| Qwen | `wan2.6-t2v` | Yes | Yes (remote URL) | Yes (remote URL) | `QWEN_API_KEY` |
| Runway | `gen4.5` | Yes | 1 image | 1 video | `RUNWAYML_API_SECRET` |
| Together | `Wan-AI/Wan2.2-T2V-A14B` | Yes | 1 image | No | `TOGETHER_API_KEY` |
| Vydra | `veo3` | Yes | 1 image (kling) | No | `VYDRA_API_KEY` |
| xAI | `grok-imagine-video` | Yes | 1 image | 1 video | `XAI_API_KEY` |

---

## Tool Parameters

### Required

| Parameter | Type | Description |
|-----------|------|-------------|
| `prompt` | string | Text description of the video |

### Content inputs

| Parameter | Type | Description |
|-----------|------|-------------|
| `image` | string | Single reference image (path or URL) |
| `images` | string[] | Multiple reference images (up to 5) |
| `video` | string | Single reference video (path or URL) |
| `videos` | string[] | Multiple reference videos (up to 4) |

### Style controls

| Parameter | Type | Description |
|-----------|------|-------------|
| `aspectRatio` | string | `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9` |
| `resolution` | string | `480P`, `720P`, `768P`, or `1080P` |
| `durationSeconds` | number | Target duration (rounded to nearest provider-supported value) |
| `size` | string | Size hint when the provider supports it |
| `audio` | boolean | Enable generated audio when supported |
| `watermark` | boolean | Toggle provider watermarking when supported |

### Advanced

| Parameter | Type | Description |
|-----------|------|-------------|
| `action` | string | `"generate"` (default), `"status"`, or `"list"` |
| `model` | string | Provider/model override (e.g. `runway/gen4.5`) |
| `filename` | string | Output filename hint |

**Mode selection based on inputs:**
- No reference media → `generate`
- Any image reference → `imageToVideo`
- Any video reference → `videoToVideo`

Mixed image + video references are not a stable shared capability — prefer one reference type per request.

---

## Capability Matrix

| Provider | generate | imageToVideo | videoToVideo |
|----------|----------|-------------|--------------|
| Alibaba | Yes | Yes | Yes (remote URLs only) |
| BytePlus | Yes | Yes | No |
| ComfyUI | Yes | Yes | No |
| fal | Yes | Yes | No |
| Google | Yes | Yes | Yes |
| MiniMax | Yes | Yes | No |
| OpenAI | Yes | Yes | Yes |
| Qwen | Yes | Yes | Yes (remote URLs only) |
| Runway | Yes | Yes | Yes (gen4_aleph only) |
| Together | Yes | Yes | No |
| Vydra | Yes | Yes (kling, remote URL) | No |
| xAI | Yes | Yes | Yes (remote MP4 URL) |

---

## Model Selection and Fallback

Provider resolution order:
1. **`model` tool parameter** — if the agent specifies one
2. **`videoGenerationModel.primary`** — from config
3. **`videoGenerationModel.fallbacks`** — tried in order
4. **Auto-detection** — providers with valid auth, starting with current default

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "google/veo-3.1-fast-generate-preview",
        fallbacks: ["runway/gen4.5", "qwen/wan2.6-t2v"],
      },
    },
  },
}
```

Set `mediaGenerationAutoProviderFallback: false` to restrict to explicit entries only.

---

## Provider Notes

| Provider | Key notes |
|----------|-----------|
| Alibaba | DashScope/Model Studio async. Reference inputs must be remote http(s) URLs. |
| BytePlus | Single image reference only. |
| ComfyUI | Workflow-driven local or cloud execution. |
| fal | Queue-backed flow for long jobs. Single image reference. |
| Google | Gemini/Veo. 1 image or 1 video reference. |
| MiniMax | Single image reference only. |
| OpenAI | Only `size` override forwarded; other style overrides ignored with warning. |
| Qwen | Same DashScope backend as Alibaba. Local files rejected upfront. |
| Runway | Supports local files via data URIs. `videoToVideo` requires `gen4_aleph`. |
| Together | Single image reference only. |
| Vydra | Uses vydra.ai API directly. `veo3` is text-only; `kling` requires remote image URL. |
| xAI | Supports text, image-to-video, and remote video edit/extend. |

---

## Configuration

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "qwen/wan2.6-t2v",
        fallbacks: ["qwen/wan2.6-r2v-flash"],
      },
    },
  },
}
```

Or via CLI:
```bash
openclaw config set agents.defaults.videoGenerationModel.primary "qwen/wan2.6-t2v"
```

---

## Related Topics
- [media-generation.md](media-generation.md) — Media generation overview and provider matrix
- [image-generation-guide.md](image-generation-guide.md) — Image generation
- [music-generation-guide.md](music-generation-guide.md) — Music generation
- [../03-optimal-setups/background-tasks-and-taskflow.md](../03-optimal-setups/background-tasks-and-taskflow.md) — Task tracking for async video generation
