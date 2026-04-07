# Mistral Provider

**Last Updated**: 2026-04-07 (Session 48 — added adjustable reasoning for mistral-small-latest; added non-interactive setup example)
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

# Non-interactive
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice mistral-api-key \
  --mistral-api-key "$MISTRAL_API_KEY"

# Manual env var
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

## Adjustable Reasoning (`mistral-small-latest`)

`mistral/mistral-small-latest` maps to **Mistral Small 4** and supports adjustable reasoning via the `reasoning_effort` parameter (`none` minimizes extra thinking in the output; `high` surfaces full thinking traces before the final answer).

OpenClaw maps the session **thinking level** to Mistral's API:

| Thinking level | `reasoning_effort` sent |
|---------------|------------------------|
| `off` / `minimal` | `none` |
| `low` / `medium` / `high` / `xhigh` / `adaptive` | `high` |

Other bundled Mistral catalog models do not use this parameter. Use `magistral-*` models when you want Mistral's native reasoning-first behavior.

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
