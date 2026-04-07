# Deepgram (Audio Transcription)

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/deepgram.md (primary — scraped directly)

## Overview

Deepgram is a speech-to-text API. In OpenClaw it is used for **inbound audio/voice note transcription** via `tools.media.audio`.

When enabled, OpenClaw uploads the audio file to Deepgram and injects the transcript into the reply pipeline (`{{Transcript}}` + `[Audio]` block). This is **not streaming** — it uses the pre-recorded transcription endpoint.

- **Website**: https://deepgram.com
- **Docs**: https://developers.deepgram.com

---

## Quick Start

1. Set your API key:

```bash
export DEEPGRAM_API_KEY=dg_...
```

2. Enable the provider:

```json5
{
  tools: {
    media: {
      audio: {
        enabled: true,
        models: [{ provider: "deepgram", model: "nova-3" }],
      },
    },
  },
}
```

---

## Options

| Option | Description |
|--------|-------------|
| `model` | Deepgram model ID (default: `nova-3`) |
| `language` | Language hint (optional) |
| `providerOptions.deepgram.detect_language` | Enable language detection |
| `providerOptions.deepgram.punctuate` | Enable punctuation |
| `providerOptions.deepgram.smart_format` | Enable smart formatting |

### Example with Language

```json5
{
  tools: {
    media: {
      audio: {
        enabled: true,
        models: [{ provider: "deepgram", model: "nova-3", language: "en" }],
      },
    },
  },
}
```

### Example with Deepgram Options

```json5
{
  tools: {
    media: {
      audio: {
        enabled: true,
        providerOptions: {
          deepgram: {
            detect_language: true,
            punctuate: true,
            smart_format: true,
          },
        },
        models: [{ provider: "deepgram", model: "nova-3" }],
      },
    },
  },
}
```

---

## Notes

- Authentication follows the standard provider auth order; `DEEPGRAM_API_KEY` is the simplest path
- Override endpoints or headers with `tools.media.audio.baseUrl` and `tools.media.audio.headers` when using a proxy
- Output follows the same audio rules as other providers (size caps, timeouts, transcript injection)

---

## Related

- [audio-voice-notes.md](../01-getting-started/audio-voice-notes.md) — Audio transcription overview and provider matrix
- [nodes-media-understanding.md](../01-getting-started/nodes-media-understanding.md) — Media understanding auto-detection hierarchy
