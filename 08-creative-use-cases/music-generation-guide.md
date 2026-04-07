# Music Generation Guide

**Last Updated**: 2026-04-07 (Session 8 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/music-generation
- https://docs.openclaw.ai/tools/media-overview

## Overview

The `music_generate` tool lets agents create music or audio through configured providers. Like video generation, music generation is **asynchronous** — OpenClaw starts a background task, tracks it in the task ledger, and wakes the agent when the track is ready.

The built-in shared tool only appears when at least one music-generation provider is available. If you don't see `music_generate`, configure `agents.defaults.musicGenerationModel` or set up a provider API key.

---

## Quick Start

1. Set an API key:
```bash
export GEMINI_API_KEY="your-key"  # or MINIMAX_API_KEY
```

2. Optionally pin a default model:
```json5
{
  agents: {
    defaults: {
      musicGenerationModel: {
        primary: "google/lyria-3-clip-preview",
      },
    },
  },
}
```

3. Ask the agent: _"Generate an upbeat synthpop track about a night drive through a neon city."_

Example prompts:
```
Generate a cinematic piano track with soft strings and no vocals.
Generate an energetic chiptune loop about launching a rocket at sunrise.
Generate a dreamy lo-fi hip hop track with vinyl texture and gentle rain.
```

---

## Supported Providers

| Provider | Default model | Reference inputs | Supported controls | API key |
|----------|-------------|------------------|--------------------|---------|
| Google | `lyria-3-clip-preview` | Up to 10 images | lyrics, instrumental, format | `GEMINI_API_KEY`, `GOOGLE_API_KEY` |
| MiniMax | `music-2.5+` | None | lyrics, instrumental, durationSeconds, format=mp3 | `MINIMAX_API_KEY` |
| ComfyUI | `workflow` | Up to 1 image | Workflow-defined | `COMFY_API_KEY`, `COMFY_CLOUD_API_KEY` |

---

## Capability Matrix

| Provider | generate | edit | Edit limit |
|----------|----------|------|-----------|
| Google | Yes | Yes | 10 images |
| MiniMax | Yes | No | None |
| ComfyUI | Yes | Yes | 1 image |

- `generate` — prompt-only generation
- `edit` — when the request includes one or more reference images

---

## Async Behavior

For session-backed agent runs:

1. `music_generate` creates a background task and returns immediately
2. Provider processes (typically 30 seconds to 3 minutes)
3. OpenClaw injects a completion event back into the same session
4. Agent posts the finished track to the conversation

**Duplicate prevention**: While a background task is `queued` or `running`, later `music_generate` calls in the same session return task status instead of starting a new one.

### Task lifecycle states

| State | Description |
|-------|-------------|
| `queued` | Task created, waiting for provider |
| `running` | Provider is processing |
| `succeeded` | Track ready; agent wakes and posts to conversation |
| `failed` | Provider error; agent wakes with error details |

Track status from CLI:
```bash
openclaw tasks list
openclaw tasks show <taskId>
openclaw tasks cancel <taskId>
```

Use `action: "status"` to check without triggering a new generation.

---

## Tool Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `prompt` | string | Music generation prompt (required for `action: "generate"`) |
| `action` | string | `"generate"` (default), `"status"`, or `"list"` |
| `model` | string | Provider/model override, e.g. `google/lyria-3-pro-preview` |
| `lyrics` | string | Optional lyrics when the provider supports it |
| `instrumental` | boolean | Request instrumental-only output |
| `image` | string | Single reference image (path or URL) |
| `images` | string[] | Multiple reference images (up to 10) |
| `durationSeconds` | number | Target duration when the provider supports it |
| `format` | string | Output format hint: `mp3` or `wav` |
| `filename` | string | Output filename hint |

**Duration clamping**: When a provider supports duration but has a shorter maximum, OpenClaw automatically clamps to the closest supported value. The returned `details.normalization.durationSeconds` shows the requested-to-applied mapping.

---

## Model Selection and Fallback

Provider resolution order:
1. `model` tool parameter from the tool call
2. `musicGenerationModel.primary` from config
3. `musicGenerationModel.fallbacks` in order
4. Auto-detection using auth-backed provider defaults

```json5
{
  agents: {
    defaults: {
      musicGenerationModel: {
        primary: "google/lyria-3-clip-preview",
        fallbacks: ["minimax/music-2.5+"],
      },
    },
  },
}
```

Set `mediaGenerationAutoProviderFallback: false` to restrict to explicit entries only.

---

## Provider Notes

**Google (Lyria 3):**
- Batch generation
- Supports prompt, optional lyrics text, and optional reference images (up to 10)
- Both `generate` and `edit` modes

**MiniMax:**
- Batch `music_generation` endpoint
- Supports prompt, optional lyrics, instrumental mode, duration steering, and mp3 output
- `generate` mode only (no image reference)

**ComfyUI:**
- Workflow-driven — depends on configured graph + node mapping for prompt/output fields
- Plugs into the shared `music_generate` tool through the music-generation provider registry
- Configure `models.providers.comfy.music` with workflow JSON and prompt/output nodes

---

## ComfyUI Workflow Setup

For workflow-driven Comfy generation:

1. Configure the music workflow:
```json5
{
  models: {
    providers: {
      comfy: {
        music: {
          workflow: "...",  // workflow JSON
          promptNode: "...",
          outputNode: "..."
        }
      }
    }
  }
}
```

2. Set API key if using Comfy Cloud: `COMFY_API_KEY` or `COMFY_CLOUD_API_KEY`

3. Trigger directly:
```bash
/tool music_generate prompt="Warm ambient synth loop with soft tape texture"
```

---

## Choosing the Right Path

| Use case | Recommendation |
|----------|---------------|
| Quick music with known providers | Shared provider-backed path (Google/MiniMax) |
| Custom workflow graph | ComfyUI plugin path |
| Provider not in shared list | Build a plugin |
| Debug shared provider behavior | Start with Google or MiniMax |
| Debug ComfyUI behavior | See ComfyUI provider docs |

---

## Related Topics
- [media-generation.md](media-generation.md) — Media generation overview and full provider matrix
- [image-generation-guide.md](image-generation-guide.md) — Image generation
- [video-generation-guide.md](video-generation-guide.md) — Video generation
- [../03-optimal-setups/background-tasks-and-taskflow.md](../03-optimal-setups/background-tasks-and-taskflow.md) — Task tracking for async music generation
