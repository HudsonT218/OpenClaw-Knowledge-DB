# Inference CLI (`openclaw infer`)

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/infer
- https://github.com/openclaw/openclaw/releases (v2026.4.7 release notes)

## Overview

`openclaw infer` is the unified CLI surface for provider-backed inference tasks. Introduced in v2026.4.7, it provides "one consistent CLI for provider-backed inference tasks inside OpenClaw" — a scriptable, automation-friendly interface to all inference capabilities without entering an agent session.

**Primary use cases**:
- Shell scripts and automation pipelines
- Testing model/provider behavior outside of sessions
- Skill development — map user intents to infer subcommands
- CI/CD integration for AI-powered steps
- Audio/image/video batch processing

---

## Command Structure

```
openclaw infer <category> <subcommand> [flags]
```

### Top-Level Categories

| Category | Description |
|----------|-------------|
| `model` | Text inference — prompt a model, list available models |
| `image` | Image generation, editing, description |
| `audio` | Audio file transcription |
| `tts` | Text-to-speech synthesis |
| `video` | Video generation and analysis |
| `web` | Web search and page fetching |
| `embedding` | Vector embedding creation |
| `list` | List all capabilities |
| `inspect` | Inspect a specific capability |

---

## Common Flags

| Flag | Description |
|------|-------------|
| `--prompt <text>` | Text input for generation/analysis |
| `--file <path>` | Input file path |
| `--model <provider/model>` | Specify model, e.g. `anthropic/claude-3.7-sonnet` |
| `--provider <name>` | Select backend provider |
| `--json` | Structured JSON output (use in scripts) |
| `--output <path>` | Write output to file |
| `--query <text>` | Web search query |
| `--url <url>` | URL for web fetch |

---

## Subcommands by Category

### `openclaw infer model`

```bash
# Run a text prompt
openclaw infer model run --prompt "What is the capital of France?"

# Run with JSON output (for scripting)
openclaw infer model run --prompt "Reply with exactly: smoke-ok" --json

# Specify a model
openclaw infer model run \
  --prompt "Summarize this text" \
  --model anthropic/claude-3.7-sonnet \
  --json

# List available models
openclaw infer model list

# Inspect a specific model's capabilities
openclaw infer model inspect --model openai/gpt-4o

# List all providers
openclaw infer model providers
```

**Subcommands**: `run`, `list`, `inspect`, `providers`, `auth login`, `auth logout`, `auth status`

---

### `openclaw infer image`

```bash
# Generate an image
openclaw infer image generate \
  --prompt "friendly lobster illustration" \
  --json

# Generate and save to file
openclaw infer image generate \
  --prompt "photorealistic mountain landscape" \
  --output ./landscape.png

# Edit an existing image
openclaw infer image edit \
  --file ./photo.jpg \
  --prompt "Remove background" \
  --output ./photo-nobg.png

# Describe/caption an image
openclaw infer image describe --file ./screenshot.png --json

# Describe multiple images in batch
openclaw infer image describe-many \
  --file ./img1.png \
  --file ./img2.png \
  --json

# List image providers
openclaw infer image providers
```

**Subcommands**: `generate`, `edit`, `describe`, `describe-many`, `providers`

---

### `openclaw infer audio`

```bash
# Transcribe an audio file
openclaw infer audio transcribe --file ./meeting.m4a --json

# Transcribe with specific provider
openclaw infer audio transcribe \
  --file ./memo.mp3 \
  --provider openai \
  --json

# List transcription providers
openclaw infer audio providers
```

**Subcommands**: `transcribe`, `providers`

---

### `openclaw infer tts`

```bash
# Convert text to speech
openclaw infer tts convert \
  --text "Hello from OpenClaw" \
  --output ./hello.mp3

# Convert with JSON metadata output
openclaw infer tts convert \
  --text "Hello from OpenClaw" \
  --output ./hello.mp3 \
  --json

# List available voices
openclaw infer tts voices

# List TTS providers
openclaw infer tts providers

# Check TTS status
openclaw infer tts status

# Enable/disable TTS
openclaw infer tts enable
openclaw infer tts disable

# Set TTS provider
openclaw infer tts set-provider openai
```

**Subcommands**: `convert`, `voices`, `providers`, `status`, `enable`, `disable`, `set-provider`

---

### `openclaw infer video`

```bash
# Generate a video
openclaw infer video generate \
  --prompt "timelapse of clouds" \
  --output ./clouds.mp4 \
  --json

# Describe/analyze video content
openclaw infer video describe --file ./recording.mp4 --json

# List video providers
openclaw infer video providers
```

**Subcommands**: `generate`, `describe`, `providers`

---

### `openclaw infer web`

```bash
# Web search
openclaw infer web search \
  --query "OpenClaw latest release" \
  --json

# Fetch and extract content from a URL
openclaw infer web fetch \
  --url "https://docs.openclaw.ai" \
  --json

# List web providers
openclaw infer web providers
```

**Subcommands**: `search`, `fetch`, `providers`

---

### `openclaw infer embedding`

```bash
# Create a vector embedding
openclaw infer embedding create \
  --text "friendly lobster" \
  --json

# Batch embeddings from file (one line = one embedding)
openclaw infer embedding create \
  --file ./texts.txt \
  --json

# List embedding providers
openclaw infer embedding providers
```

**Subcommands**: `create`, `providers`

---

## JSON Output Format

All `--json` outputs use a normalized envelope:

```json
{
  "ok": true,
  "capability": "model",
  "transport": "http",
  "provider": "anthropic",
  "model": "claude-3.7-sonnet",
  "attempts": 1,
  "outputs": [
    {
      "type": "text",
      "text": "Paris"
    }
  ],
  "error": null
}
```

| Field | Description |
|-------|-------------|
| `ok` | Boolean — true if succeeded |
| `capability` | What was invoked (model, image, tts, etc.) |
| `transport` | Protocol used (http, stream, websocket) |
| `provider` | Which provider responded |
| `model` | Model identifier used |
| `attempts` | Number of attempts (includes failover) |
| `outputs` | Array of output objects |
| `error` | Null on success; error object on failure |

**Use `--json` when the output will be consumed by another command or script.**

---

## Integration Patterns

### Shell Script Pipeline

```bash
#!/bin/bash
# Transcribe a voice memo and summarize it

TRANSCRIPT=$(openclaw infer audio transcribe \
  --file "$1" \
  --json | jq -r '.outputs[0].text')

SUMMARY=$(openclaw infer model run \
  --prompt "Summarize this in 3 bullet points: $TRANSCRIPT" \
  --json | jq -r '.outputs[0].text')

echo "$SUMMARY"
```

### Health Check Smoke Test

```bash
# Verify inference is working (CI/CD use)
RESULT=$(openclaw infer model run \
  --prompt "Reply with exactly: smoke-ok" \
  --json)

if echo "$RESULT" | jq -e '.ok == true' > /dev/null; then
  echo "Inference OK"
else
  echo "Inference FAILED"
  exit 1
fi
```

### Batch Image Description

```bash
#!/bin/bash
# Describe all screenshots in a directory

for img in ./screenshots/*.png; do
  echo "=== $img ==="
  openclaw infer image describe --file "$img" --json \
    | jq -r '.outputs[0].text'
done
```

### Skill Integration

Skills should map user intents to infer subcommands rather than duplicating capability documentation:

```markdown
---
name: transcribe
description: Transcribes audio files to text
---

When the user wants to transcribe audio, use:
`openclaw infer audio transcribe --file <path> --json`

Return the transcript from `.outputs[0].text`.
```

---

## Provider Selection

Specify providers or let OpenClaw choose automatically:

```bash
# Automatic provider selection (default)
openclaw infer image generate --prompt "mountain"

# Specific provider
openclaw infer image generate \
  --prompt "mountain" \
  --provider openai

# Specific provider + model
openclaw infer model run \
  --prompt "Hello" \
  --model anthropic/claude-3.7-sonnet
```

Model format for `--model`: `provider/model-id`

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| `Error: no provider for capability` | No provider configured for that capability | `openclaw infer <category> providers` to see what's available |
| `ok: false` in JSON | Provider error or missing API key | Check `openclaw infer model auth status` |
| Output file empty | Write permission issue | Check output path permissions |
| Slow response | Provider latency or large model | Add `--provider groq` for fastest responses |
| TTS not working | TTS disabled | `openclaw infer tts status` and `openclaw infer tts enable` |

---

## Related Topics

- [03-optimal-setups/cli-reference.md](cli-reference.md) — Full CLI reference
- [06-models/providers-reference.md](../06-models/providers-reference.md) — All providers
- [07-skills/custom-skill-creation.md](../07-skills/custom-skill-creation.md) — Building skills with infer
- [08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Using infer in automation
