# Groq Provider

**Last Updated**: 2026-04-07 (Session 48 — fixed audio config path to tools.media.audio.models)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/groq.md (2026-04-07)

---

## Overview

Groq is an inference provider offering ultra-fast processing of open-source language models through specialized LPU (Language Processing Unit) hardware. OpenClaw integrates with Groq via an OpenAI-compatible API.

**Recommended starting model:** `groq/llama-3.3-70b-versatile`

---

## Authentication

```bash
openclaw onboard --auth-choice groq-api-key
# or non-interactive
openclaw onboard --groq-api-key "$GROQ_API_KEY"
```

### Manual config

```json5
{
  env: { GROQ_API_KEY: "gsk_..." },
  agents: { defaults: { model: { primary: "groq/llama-3.3-70b-versatile" } } },
}
```

Obtain a Groq API key from [console.groq.com](https://console.groq.com).

---

## Available Models

Groq's catalog updates regularly. Check current availability with:

```bash
openclaw models list groq/
```

Common models include:

| Model | Notes |
|-------|-------|
| `groq/llama-3.3-70b-versatile` | Versatile general-purpose Llama 3.3 |
| `groq/llama-3.1-8b-instant` | Lightweight, ultra-fast inference |
| `groq/gemma2-9b-it` | Google Gemma 2 instruction-tuned |
| `groq/mixtral-8x7b-32768` | Mixtral MoE, 32k context |
| `groq/whisper-large-v3-turbo` | Audio transcription (not a chat model) |

> **Note:** Groq's model catalog changes frequently. Visit Groq's model documentation for the current list.

---

## Audio Transcription

Groq provides rapid Whisper-based transcription via the `whisper-large-v3-turbo` model. When configured as a media provider, it processes voice messages through OpenClaw's shared tools interface.

The audio transcription endpoint follows the OpenAI `/audio/transcriptions` standard path.

```json5
{
  tools: {
    media: {
      audio: {
        models: [{ provider: "groq" }],
      },
    },
  },
}
```

---

## Daemon / Background Setup

For daemon (background service) setups, ensure the Groq API key is accessible to background processes via an environment file:

```bash
# In your environment file (e.g., ~/.openclaw/.env)
GROQ_API_KEY=gsk_...
```

---

## Performance Notes

- Groq LPUs deliver some of the fastest inference speeds available for supported open-source models.
- Ideal for low-latency use cases: real-time chat responses, quick lookups, and tool-calling loops.
- Rate limits vary by plan; check [console.groq.com](https://console.groq.com) for your tier's limits.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 / authentication failed | Verify `GROQ_API_KEY` is set correctly. Run `openclaw models status` to check auth profile. |
| Model not found | Run `openclaw models list groq/` — Groq's catalog changes frequently. |
| Rate limit exceeded | Check your plan limits at console.groq.com. Consider adding a fallback model. |
| Audio transcription not working | Confirm `tools.media.audio.models` includes `{ provider: "groq" }`. Check that the whisper model is listed in `openclaw models list groq/`. |
