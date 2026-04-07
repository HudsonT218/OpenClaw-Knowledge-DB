# Mistral Provider

**Last Updated**: 2026-04-07 (Session 21)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/mistral.md (2026-04-07)

---

## Overview

Mistral AI provides a range of models including general-purpose multimodal models, a code specialization model, a development-oriented model, and a reasoning model. The `mistral` provider also supports audio transcription (Voxtral) and memory embeddings.

---

## Authentication

```bash
# Interactive
openclaw onboard --auth-choice mistral-api-key

# Manual
export MISTRAL_API_KEY="..."
```

### Manual Config

```json5
{
  env: { MISTRAL_API_KEY: "..." },
  agents: {
    defaults: {
      model: { primary: "mistral/mistral-large-latest" },
    },
  },
}
```

---

## Models

### Text / Multimodal Models

| Model Ref | Context | Max Output | Notes |
|-----------|---------|------------|-------|
| `mistral/mistral-large-latest` | 262K | 16K | Default — multimodal |
| `mistral/mistral-medium-2508` | 262K | 8K | Mistral Medium 3.1 |
| `mistral/mistral-small-latest` | 128K | 16K | Compact multimodal |
| `mistral/pixtral-large-latest` | 128K | 32K | Image-focused |
| `mistral/magistral-small` | 128K | 40K | Reasoning-enabled |

### Code / Dev Models

| Model Ref | Context | Max Output | Notes |
|-----------|---------|------------|-------|
| `mistral/codestral-latest` | 256K | 4K | Code specialization |
| `mistral/devstral-medium-latest` | 262K | 32K | Development-oriented |

---

## Additional Capabilities

### Audio Transcription

Mistral provides audio transcription via **Voxtral**:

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

### Memory Embeddings

Mistral supports semantic search via the `mistral-embed` model:

```json5
{
  memory: {
    search: {
      provider: "mistral",
    },
  },
}
```

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 | Verify `MISTRAL_API_KEY` is set. Check `openclaw models status`. |
| Embedding errors | Confirm `mistral-embed` is available on your Mistral plan. |
| Audio transcription issues | Ensure `voxtral-mini-latest` is available; Voxtral may require specific plan access. |
| Daemon missing key | Add `MISTRAL_API_KEY` to `~/.openclaw/.env`. |
