# Audio Transcription and Voice Notes

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes/audio.md

---

## Overview

OpenClaw can transcribe audio attachments and voice notes sent via any supported channel. When a voice note arrives, OpenClaw transcribes it and processes the transcript as the message body — meaning slash commands and agent instructions in voice notes work just like typed text.

---

## How It Works

1. OpenClaw locates the first audio attachment (local path or URL) and downloads it if needed
2. Enforces `maxBytes` before sending to each model entry
3. Runs the first eligible model entry in order (provider or CLI)
4. If one entry fails or skips (size/timeout), it tries the next
5. On success, replaces `Body` with an `[Audio]` block and sets `{{Transcript}}`
6. `CommandBody`/`RawBody` are set to the transcript so slash commands work in voice notes

---

## Auto-Detection (Default)

If you don't configure models and `tools.media.audio.enabled` is not `false`, OpenClaw auto-detects in this order:

1. **Active reply model** — if its provider supports audio understanding
2. **Local CLIs** (if installed):
   - `sherpa-onnx-offline` (requires `SHERPA_ONNX_MODEL_DIR` with encoder/decoder/joiner/tokens)
   - `whisper-cli` (from `whisper-cpp`; uses `WHISPER_CPP_MODEL` or bundled tiny model)
   - `whisper` (Python CLI; downloads models automatically)
3. **Gemini CLI** (`gemini`) using `read_many_files`
4. **Provider auth fallback order**: OpenAI → Groq → Deepgram → Google → Mistral

To disable auto-detection: `tools.media.audio.enabled: false`

---

## Configuration Examples

### Provider + CLI fallback (OpenAI + Whisper CLI)

```json5
{
  tools: {
    media: {
      audio: {
        enabled: true,
        maxBytes: 20971520,  // 20MB
        models: [
          { provider: "openai", model: "gpt-4o-mini-transcribe" },
          {
            type: "cli",
            command: "whisper",
            args: ["--model", "base", "{{MediaPath}}"],
            timeoutSeconds: 45,
          },
        ],
      },
    },
  },
}
```

### Deepgram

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

Deepgram picks up `DEEPGRAM_API_KEY` automatically.

### Mistral Voxtral

```json5
{
  tools: {
    media: {
      audio: {
        enabled: true,
        models: [{ provider: "mistral", model: "voxtral-mini-latest" }],
      },
    },
  },
}
```

### With scope gating (deny groups)

```json5
{
  tools: {
    media: {
      audio: {
        enabled: true,
        scope: {
          default: "allow",
          rules: [{ action: "deny", match: { chatType: "group" } }],
        },
        models: [{ provider: "openai", model: "gpt-4o-mini-transcribe" }],
      },
    },
  },
}
```

### Echo transcript back to chat

```json5
{
  tools: {
    media: {
      audio: {
        enabled: true,
        echoTranscript: true,             // default is false
        echoFormat: '📝 "{transcript}"',  // supports {transcript} placeholder
        models: [{ provider: "openai", model: "gpt-4o-mini-transcribe" }],
      },
    },
  },
}
```

---

## Key Config Options

| Config | Default | Description |
|--------|---------|-------------|
| `tools.media.audio.enabled` | auto | Enable/disable audio transcription |
| `tools.media.audio.maxBytes` | 20MB | Max audio file size; oversize audio is skipped to next model |
| `tools.media.audio.maxChars` | unset (full) | Trim transcript to N characters |
| `tools.media.audio.echoTranscript` | false | Send transcript confirmation before agent processing |
| `tools.media.audio.echoFormat` | — | Custom echo text with `{transcript}` placeholder |
| `tools.media.audio.attachments.mode` | first | Process `"all"` attachments or just `"first"` |
| `tools.media.audio.attachments.maxAttachments` | — | Max attachments to process when mode is `"all"` |

---

## Mention Detection in Voice Notes (Groups)

In group chats with `requireMention: true`, OpenClaw performs a **preflight transcription** before checking for mentions:

1. Transcribes audio even if no text body exists
2. Checks transcript for mention patterns (`@BotName`, emoji triggers)
3. If a mention is found, proceeds with the full reply pipeline

This allows voice notes containing `"Hey @Claude, what's the weather?"` to trigger the agent in mention-gated groups.

**To opt out per Telegram group:**
```json5
channels.telegram.groups.<chatId>.disableAudioPreflight: true
```

---

## Limits & Gotchas

- Audio files below **1024 bytes** are skipped (too tiny/empty)
- CLI stdout is capped at **5MB** — keep CLI output concise
- Default timeout: **60 seconds** per model entry
- OpenAI default model: `gpt-4o-mini-transcribe` (use `gpt-4o-transcribe` for higher accuracy)
- Scope rules use first-match wins; `chatType` normalizes to `direct`, `group`, or `room`
- Binary detection is best-effort — ensure CLI is on `PATH` or use full command path
- `{{Transcript}}` template variable is available in custom workflows

### Proxy Support

Provider-based transcription honors standard outbound proxy env vars:
- `HTTPS_PROXY` / `HTTP_PROXY`
- `https_proxy` / `http_proxy`

---

## Related

- [Talk Mode](talk-mode.md) — continuous voice conversation
- [Voice Wake](voice-wake.md) — wake word detection
- [TTS Guide](../03-optimal-setups/tts-guide.md) — text-to-speech configuration
- [Nodes Guide](nodes-guide.md) — node capabilities overview
