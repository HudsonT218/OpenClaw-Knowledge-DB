# Image Generation Guide

**Last Updated**: 2026-04-07 (Session 8 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/image-generation
- https://docs.openclaw.ai/tools/media-overview

## Overview

The `image_generate` tool lets agents create and edit images using configured providers. Generated images are delivered as media attachments in the agent's reply.

The tool only appears when at least one image generation provider is available. If you don't see it, configure `agents.defaults.imageGenerationModel` or set up a provider API key.

---

## Quick Start

1. Set an API key for any provider (`OPENAI_API_KEY`, `GEMINI_API_KEY`, `FAL_KEY`, etc.)
2. Optionally pin a model:

```json5
{
  agents: {
    defaults: {
      imageGenerationModel: {
        primary: "openai/gpt-image-1",
      },
    },
  },
}
```

3. Ask the agent: _"Generate an image of a friendly lobster mascot."_

The agent calls `image_generate` automatically — no tool allow-listing needed when a provider is available.

Inspect available providers at runtime:
```bash
/tool image_generate action=list
```

---

## Supported Providers

| Provider | Default model | Edit support | API key |
|----------|--------------|--------------|---------|
| OpenAI | `gpt-image-1` | Yes (up to 5 images) | `OPENAI_API_KEY` |
| Google | `gemini-3.1-flash-image-preview` | Yes | `GEMINI_API_KEY` or `GOOGLE_API_KEY` |
| fal | `fal-ai/flux/dev` | Yes | `FAL_KEY` |
| MiniMax | `image-01` | Yes (subject reference) | `MINIMAX_API_KEY` or MiniMax OAuth (`minimax-portal`) |
| ComfyUI | `workflow` | Yes (1 image, workflow-configured) | `COMFY_API_KEY` or `COMFY_CLOUD_API_KEY` |
| Vydra | `grok-imagine` | No | `VYDRA_API_KEY` |

---

## Tool Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `prompt` | string | Image generation prompt (required for `action: "generate"`) |
| `action` | string | `"generate"` (default) or `"list"` to inspect providers |
| `model` | string | Provider/model override, e.g. `openai/gpt-image-1` |
| `image` | string | Single reference image path or URL (for editing) |
| `images` | string[] | Multiple reference images (up to 5, for editing) |
| `size` | string | Size hint: `1024x1024`, `1536x1024`, `1024x1536`, `1024x1792`, `1792x1024` |
| `aspectRatio` | string | `1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9` |
| `resolution` | string | `1K`, `2K`, or `4K` |
| `count` | number | Number of images to generate (1–4) |
| `filename` | string | Output filename hint |

**Geometry normalization**: When a fallback provider supports a nearby geometry option, OpenClaw remaps to the closest supported size/aspect/resolution. The returned `details.normalization` captures the requested-to-applied translation.

---

## Provider Capabilities

| Capability | OpenAI | Google | fal | MiniMax | ComfyUI | Vydra |
|-----------|--------|--------|-----|---------|---------|-------|
| Generate | Yes (up to 4) | Yes (up to 4) | Yes (up to 4) | Yes (up to 9) | Yes (workflow-defined) | Yes (1) |
| Edit/reference | Yes (up to 5 images) | Yes (up to 5 images) | Yes (1 image) | Yes (1 image, subject ref) | Yes (1 image, workflow-configured) | No |
| Size control | Yes | Yes | Yes | No | No | No |
| Aspect ratio | No | Yes | Yes (generate only) | Yes | No | No |
| Resolution (1K/2K/4K) | No | Yes | Yes | No | No | No |

---

## Model Selection and Fallback

When generating an image, OpenClaw tries providers in this order:

1. **`model` parameter** from the tool call (if specified by the agent)
2. **`imageGenerationModel.primary`** from config
3. **`imageGenerationModel.fallbacks`** in order
4. **Auto-detection** — auth-backed provider defaults:
   - Current default provider first
   - Remaining registered image-generation providers in provider-id order

```json5
{
  agents: {
    defaults: {
      imageGenerationModel: {
        primary: "openai/gpt-image-1",
        fallbacks: ["google/gemini-3.1-flash-image-preview", "fal/fal-ai/flux/dev"],
      },
    },
  },
}
```

If a provider fails (auth error, rate limit, etc.), the next candidate is tried automatically.

**Disable auto-detection:**
```json5
{
  agents: {
    defaults: {
      mediaGenerationAutoProviderFallback: false
    }
  }
}
```

---

## Image Editing

OpenAI, Google, fal, MiniMax, and ComfyUI support editing reference images:

```
"Generate a watercolor version of this photo" + image: "/path/to/photo.jpg"
```

- OpenAI and Google: up to 5 reference images via the `images` parameter
- fal, MiniMax, ComfyUI: 1 reference image only
- MiniMax is available via both auth paths: `minimax/image-01` (API key) and `minimax-portal/image-01` (OAuth)

---

## Example Prompts

```
Generate a pixel art lobster mascot on a dark background.

Generate a photorealistic portrait of a scientist in a neon-lit lab.

Edit this product photo to add a soft bokeh background.
```

---

## Related Topics
- [media-generation.md](media-generation.md) — Overview of all media generation capabilities
- [video-generation-guide.md](video-generation-guide.md) — Video generation
- [music-generation-guide.md](music-generation-guide.md) — Music generation
- [../03-optimal-setups/tools-reference.md](../03-optimal-setups/tools-reference.md) — All built-in tools
