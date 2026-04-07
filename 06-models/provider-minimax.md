# MiniMax Provider

**Last Updated**: 2026-04-07 (Session 47 — added video generation, updated auth choices, web search config, music detail)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/minimax.md (2026-04-07)

---

## Overview

MiniMax provides multimodal AI capabilities: text generation, image generation, video generation, speech synthesis (TTS), music generation, image understanding, and web search — all through one provider.

**Default text model:** `minimax/MiniMax-M2.7` — hosted reasoning model, 204,800-token context window.

Provider split:
- `minimax`: API-key text provider + bundled image gen, image understanding, speech, video, music, and web search
- `minimax-portal`: OAuth text provider + bundled image gen and image understanding

---

## Available Models

| Model | Type | Notes |
|-------|------|-------|
| `minimax/MiniMax-M2.7` | Chat/reasoning | Default; 204k context |
| `minimax/MiniMax-M2.7-highspeed` | Chat | Faster variant |
| `minimax/MiniMax-VL-01` | Vision/image understanding | Multimodal |
| `minimax/image-01` | Image generation | Text-to-image and image-to-image editing |
| `minimax/MiniMax-Hailuo-2.3` | Video generation | Default video model |
| `minimax/speech-02-hd` | TTS / speech synthesis | T2A v2 |
| `minimax/music-2.5+` | Music generation (default) | Audio generation |
| `minimax/music-2.5` | Music generation | Standard |
| `minimax/music-2.0` | Music generation | Legacy |

---

## Authentication Options

MiniMax supports API key and OAuth auth. Regional choices:

### Interactive onboarding

```bash
# International + OAuth (recommended)
openclaw onboard --auth-choice minimax-global-oauth
# China + OAuth
openclaw onboard --auth-choice minimax-cn-oauth
# International + API key
openclaw onboard --auth-choice minimax-global-api
# China + API key
openclaw onboard --auth-choice minimax-cn-api
```

### Manual config (API key, international)

```json5
{
  env: { MINIMAX_API_KEY: "sk-..." },
  agents: { defaults: { model: { primary: "minimax/MiniMax-M2.7" } } },
  models: {
    mode: "merge",
    providers: {
      minimax: {
        baseUrl: "https://api.minimax.io/anthropic",
        apiKey: "${MINIMAX_API_KEY}",
        api: "anthropic-messages",
        models: [
          {
            id: "MiniMax-M2.7",
            name: "MiniMax M2.7",
            reasoning: true,
            input: ["text", "image"],
            cost: { input: 0.3, output: 1.2, cacheRead: 0.06, cacheWrite: 0.375 },
            contextWindow: 204800,
            maxTokens: 131072,
          },
          {
            id: "MiniMax-M2.7-highspeed",
            name: "MiniMax M2.7 Highspeed",
            reasoning: true,
            input: ["text", "image"],
            cost: { input: 0.6, output: 2.4, cacheRead: 0.06, cacheWrite: 0.375 },
            contextWindow: 204800,
            maxTokens: 131072,
          },
        ],
      },
    },
  },
}
```

### Regional endpoints

| Region | Base URL |
|--------|---------|
| International | `api.minimax.io` |
| China | `api.minimaxi.com` |

---

## Fast Mode

`/fast on` or `params.fastMode: true` rewrites `MiniMax-M2.7` → `MiniMax-M2.7-highspeed` on the Anthropic-compatible stream path.

---

## Image Generation

`image-01` supports text-to-image generation and image-to-image editing.

- Up to **9 images** per request
- Up to **1 reference image** per edit request
- Supported aspect ratios: `1:1`, `16:9`, `4:3`, `3:2`, `2:3`, `3:4`, `9:16`, `21:9`

```json5
{
  agents: {
    defaults: {
      imageGenerationModel: { primary: "minimax/image-01" },
    },
  },
}
```

---

## Video Generation

The `minimax` plugin registers video generation through the shared `video_generate` tool.

- Default video model: `minimax/MiniMax-Hailuo-2.3`
- Modes: text-to-video and single-image reference flows
- Supports `aspectRatio` and `resolution`

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: { primary: "minimax/MiniMax-Hailuo-2.3" },
    },
  },
}
```

---

## Music Generation

The `minimax` plugin registers music generation through the shared `music_generate` tool.

- Default music model: `minimax/music-2.5+`
- Also supports `minimax/music-2.5` and `minimax/music-2.0`
- Prompt controls: `lyrics`, `instrumental`, `durationSeconds`
- Output format: `mp3`
- Session-backed runs detach through the shared task/status flow

```json5
{
  agents: {
    defaults: {
      musicGenerationModel: { primary: "minimax/music-2.5+" },
    },
  },
}
```

---

## Speech Synthesis (TTS)

MiniMax T2A v2 (`speech-02-hd`) provides high-quality speech synthesis. Configured as a TTS provider via the bundled plugin.

---

## Web Search

MiniMax also registers `web_search` through the MiniMax Coding Plan search API.

- Preferred env var: `MINIMAX_CODE_PLAN_KEY` (fallback: `MINIMAX_CODING_API_KEY`, `MINIMAX_API_KEY`)
- Config lives under `plugins.entries.minimax.config.webSearch.*`

```json5
{
  plugins: {
    entries: {
      minimax: {
        config: {
          webSearch: {
            apiKey: "sk-...",
            region: "international",  // or "china"
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: { provider: "minimax" },
    },
  },
}
```

---

## Image Understanding

The MiniMax plugin registers image understanding via `MiniMax-VL-01` separately from the text catalog. Both `minimax` and `minimax-portal` use this model for media routing.

---

## Technical Notes

- OpenClaw injects `thinking: { type: "disabled" }` on Anthropic-compatible paths for MiniMax, unless explicitly enabled. MiniMax's streaming endpoint emits `reasoning_content` in OpenAI-style delta chunks instead of native Anthropic thinking blocks.
- Onboarding and API-key setup write explicit model definitions with `input: ["text", "image"]` for both M2.7 variants.
- Model refs differ by auth path: API-key uses `minimax/<model>`, OAuth uses `minimax-portal/<model>`.
- MiniMax usage tracking inverts the raw `usage_percent` field (it's remaining quota, not consumed). Count-based fields win when present.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 / auth failed | Verify `MINIMAX_API_KEY` is set correctly for your region |
| "Unknown model: minimax/MiniMax-M2.7" | Upgrade to 2026.1.12+, or add explicit `models.providers.minimax` block |
| Wrong region error | Use `minimax-global-*` or `minimax-cn-*` auth choices matching your account region |
| Image generation unavailable | Confirm your MiniMax plan includes image generation entitlements |
| Video generation not working | Confirm `minimax/MiniMax-Hailuo-2.3` is available on your plan |
