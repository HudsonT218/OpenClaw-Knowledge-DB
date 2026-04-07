# Media Understanding

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/nodes/media-understanding.md

---

## Overview

Media understanding automatically processes inbound image, audio, and video attachments before generating replies. The system auto-detects available models or CLI tools and can summarize/transcribe media, making the content available to the agent as structured blocks.

Media understanding operates as **best-effort** — failures don't block reply workflows.

---

## How It Works

1. Collects inbound attachments across supported media types
2. Selects attachments based on configured policies (default: first attachment)
3. Identifies the first eligible model, checking size and capability constraints
4. Falls back to next model if one fails or media exceeds size limits
5. Transforms successful outputs into structured blocks while preserving original media delivery
6. Makes results available via template variables and inline blocks

---

## Configuration Architecture

The `tools.media` section supports a shared model list plus per-capability overrides:

```json5
{
  tools: {
    media: {
      models: [
        { provider: "openai", model: "gpt-4o-mini" }
      ],
      image: {
        // image-specific overrides
        maxBytes: 10485760,  // 10 MB
        maxChars: 500
      },
      audio: {
        // audio-specific overrides
        maxBytes: 20971520,  // 20 MB
        maxChars: null       // full transcript by default
      },
      video: {
        // video-specific overrides
        maxBytes: 52428800,  // 50 MB
        maxChars: 500
      }
    }
  }
}
```

**Shared models** apply to all media types unless overridden per capability.

---

## Model Entry Types

### Provider-Based

```json5
{
  provider: "openai",
  model: "gpt-4o-mini",
  maxChars: 500,
  prompt: "Describe this image briefly."
}
```

### CLI-Based

```json5
{
  type: "cli",
  command: "gemini",
  args: ["--file", "{{MediaPath}}", "--prompt", "Describe this."],
  maxChars: 500
}
```

Template variables available in CLI args:
- `{{MediaPath}}` — local path to the media file
- `{{OutputDir}}` — output directory for generated files
- `{{MaxChars}}` — configured character limit

---

## Auto-Detection Hierarchy

When capabilities aren't explicitly configured, OpenClaw detects in this order:

1. Active reply model's native capabilities
2. Designated image model references
3. Installed local CLIs (audio: sherpa-onnx, whisper-cli, whisper)
4. CLI-based Gemini access (`gemini` CLI)
5. Provider authentication fallback hierarchy by vendor

---

## Provider Support Matrix

| Media Type | Supported Providers |
|-----------|-------------------|
| Image | OpenAI, OpenRouter, Anthropic, Google, MiniMax, Moonshot, Qwen, Z.AI |
| Audio | OpenAI, Groq, Deepgram, Google, Mistral |
| Video | Google, Qwen, Moonshot |

---

## Attachment Processing

By default, only the **first** matching attachment is processed. Configure multi-attachment processing:

```json5
{
  tools: {
    media: {
      image: {
        attachments: {
          mode: "all",    // "first" | "all"
          maxAttachments: 5
        }
      }
    }
  }
}
```

---

## Scope Gating

Restrict media understanding to specific chat types or senders:

```json5
{
  tools: {
    media: {
      image: {
        scope: {
          default: "deny",
          rules: [
            { action: "allow", match: { chatType: "direct" } }
          ]
        }
      }
    }
  }
}
```

---

## Default Limits

| Media Type | Size Cap | Output Cap |
|-----------|----------|------------|
| Image | 10 MB | 500 chars |
| Audio | 20 MB | Full transcript |
| Video | 50 MB | 500 chars |

---

## Status Output

After processing, the system provides per-capability status showing:
- Success/failure
- Selected provider and model
- Reason for fallbacks (if any)

---

## Related

- [Audio Transcription and Voice Notes](audio-voice-notes.md)
- [Nodes Guide](nodes-guide.md)
- [Creative Use Cases: Media Generation](../08-creative-use-cases/media-generation.md)
