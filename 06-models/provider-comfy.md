# ComfyUI

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/comfy.md (primary — scraped directly)

## Overview

OpenClaw ships a bundled `comfy` plugin for workflow-driven ComfyUI runs.

- **Provider**: `comfy`
- **Models**: `comfy/workflow`
- **Shared surfaces**: `image_generate`, `video_generate`, `music_generate`
- **Auth**: none for local ComfyUI; `COMFY_API_KEY` or `COMFY_CLOUD_API_KEY` for Comfy Cloud
- **API**: ComfyUI `/prompt` / `/history` / `/view` and Comfy Cloud `/api/*`

---

## What It Supports

- Image generation from a workflow JSON
- Image editing with 1 uploaded reference image
- Video generation from a workflow JSON
- Video generation with 1 uploaded reference image
- Music or audio generation through the shared `music_generate` tool
- Output download from a configured node or all matching output nodes

The bundled plugin is **workflow-driven**, so OpenClaw does not try to map generic `size`, `aspectRatio`, `resolution`, `durationSeconds`, or TTS-style controls onto your graph.

---

## Config Layout

Comfy supports shared top-level connection settings plus per-capability workflow sections:

```json5
{
  models: {
    providers: {
      comfy: {
        mode: "local",
        baseUrl: "http://127.0.0.1:8188",
        image: {
          workflowPath: "./workflows/flux-api.json",
          promptNodeId: "6",
          outputNodeId: "9",
        },
        video: {
          workflowPath: "./workflows/video-api.json",
          promptNodeId: "12",
          outputNodeId: "21",
        },
        music: {
          workflowPath: "./workflows/music-api.json",
          promptNodeId: "3",
          outputNodeId: "18",
        },
      },
    },
  },
}
```

**Shared keys:**

| Key | Description |
|-----|-------------|
| `mode` | `local` or `cloud` |
| `baseUrl` | Defaults to `http://127.0.0.1:8188` for local or `https://cloud.comfy.org` for cloud |
| `apiKey` | Optional inline key alternative to env vars |
| `allowPrivateNetwork` | Allow a private/LAN `baseUrl` in cloud mode |

**Per-capability keys under `image`, `video`, or `music`:**

| Key | Description |
|-----|-------------|
| `workflow` or `workflowPath` | Required |
| `promptNodeId` | Required |
| `promptInputName` | Defaults to `text` |
| `outputNodeId` | Optional |
| `pollIntervalMs` | Optional |
| `timeoutMs` | Optional |

Image and video sections also support:
- `inputImageNodeId`: required when you pass a reference image
- `inputImageInputName`: defaults to `image`

---

## Backward Compatibility

Existing top-level image config still works:

```json5
{
  models: {
    providers: {
      comfy: {
        workflowPath: "./workflows/flux-api.json",
        promptNodeId: "6",
        outputNodeId: "9",
      },
    },
  },
}
```

OpenClaw treats that legacy shape as the image workflow config.

---

## Image Workflows

```json5
{
  agents: {
    defaults: {
      imageGenerationModel: {
        primary: "comfy/workflow",
      },
    },
  },
}
```

Reference-image editing example:

```json5
{
  models: {
    providers: {
      comfy: {
        image: {
          workflowPath: "./workflows/edit-api.json",
          promptNodeId: "6",
          inputImageNodeId: "7",
          inputImageInputName: "image",
          outputNodeId: "9",
        },
      },
    },
  },
}
```

---

## Video Workflows

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "comfy/workflow",
      },
    },
  },
}
```

Comfy video workflows support text-to-video and image-to-video through the configured graph. OpenClaw does not pass input videos into Comfy workflows.

---

## Music Workflows

The bundled plugin registers a music-generation provider for workflow-defined audio or music outputs, surfaced through the shared `music_generate` tool:

```
/tool music_generate prompt="Warm ambient synth loop with soft tape texture"
```

Use the `music` config section to point at your audio workflow JSON and output node.

---

## Comfy Cloud

Use `mode: "cloud"` plus one of:
- `COMFY_API_KEY`
- `COMFY_CLOUD_API_KEY`
- `models.providers.comfy.apiKey`

Cloud mode still uses the same `image`, `video`, and `music` workflow sections.

---

## Related

- [../08-creative-use-cases/image-generation-guide.md](../08-creative-use-cases/image-generation-guide.md) — Image generation
- [../08-creative-use-cases/video-generation-guide.md](../08-creative-use-cases/video-generation-guide.md) — Video generation
- [../08-creative-use-cases/music-generation-guide.md](../08-creative-use-cases/music-generation-guide.md) — Music generation
- [providers-reference.md](providers-reference.md) — Provider directory
