# MiniMax Provider

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/minimax.md (2026-04-07)

---

## Overview

MiniMax provides multimodal AI capabilities: text generation, image generation, speech synthesis (TTS), music generation, image understanding, and web search — all through one provider.

**Default model:** `minimax/MiniMax-M2.7` — a hosted reasoning model with a 204,800-token context window.

---

## Available Models

| Model | Type | Notes |
|-------|------|-------|
| `minimax/MiniMax-M2.7` | Chat/reasoning | Default; 204k context |
| `minimax/MiniMax-M2.7-highspeed` | Chat | Faster variant |
| `minimax/MiniMax-VL-01` | Vision/image understanding | Multimodal |
| `minimax/image-01` | Image generation | Text-to-image and image-to-image |
| `minimax/speech-02-hd` | TTS / speech synthesis | T2A v2 |
| `minimax/music-2.5+` | Music generation | Audio generation |

---

## Authentication Options

MiniMax supports three auth methods:

### Option A: API Key

```bash
openclaw onboard --auth-choice minimax-api-key --minimax-api-key "$MINIMAX_API_KEY"
```

Manual config:

```json5
{
  env: {
    MINIMAX_API_KEY: "eyJ...",
    MINIMAX_GROUP_ID: "your-group-id",  // required for some endpoints
  },
  agents: { defaults: { model: { primary: "minimax/MiniMax-M2.7" } } }
}
```

### Option B: OAuth (Coding Plan — Recommended for Quick Setup)

```bash
openclaw models auth login --provider minimax --method oauth
```

OAuth is recommended for quick setup without requiring manual API key management.

### Regional Endpoints

MiniMax uses separate endpoints for international and China users:

| Region | Base URL |
|--------|---------|
| International | `api.minimax.io` |
| China | `api.minimaxi.com` |

Configure the regional endpoint if needed:

```json5
{
  plugins: {
    entries: {
      minimax: {
        config: {
          region: "international",  // or "china"
        }
      }
    }
  }
}
```

---

## Image Generation

`image-01` supports:
- **Text-to-image**: Generate images from text prompts
- **Image-to-image**: Edit existing images

Supported aspect ratios: `1:1`, `16:9`, `4:3`, `3:4`, `9:16`, and others.

Up to 9 images per request.

Use with the image generation tool or `/imagine` command.

---

## Speech Synthesis (TTS)

MiniMax T2A v2 provides high-quality speech synthesis. Configure as a TTS provider:

```json5
{
  plugins: {
    entries: {
      minimax: {
        config: {
          ttsProvider: true,
        }
      }
    }
  }
}
```

---

## Music Generation

`music-2.5+` enables AI music generation. Integrated with OpenClaw's media generation tools.

---

## Web Search

MiniMax includes built-in web search capabilities. Enable with `/search on` in a session.

---

## Technical Notes

- OpenClaw injects `thinking: { type: "disabled" }` on Anthropic-compatible paths for MiniMax models, unless explicitly enabled.
- The `MINIMAX_GROUP_ID` environment variable is required for some MiniMax API endpoints. Check your MiniMax console for your Group ID.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 / auth failed | Verify `MINIMAX_API_KEY` and `MINIMAX_GROUP_ID` are correctly set |
| Wrong region error | Set `region: "china"` or `region: "international"` in plugin config based on your account |
| Image generation unavailable | Confirm your MiniMax plan includes image generation entitlements |
| TTS not working | Ensure `ttsProvider: true` is set and restart gateway |
