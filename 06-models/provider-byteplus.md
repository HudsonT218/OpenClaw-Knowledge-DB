# BytePlus Provider (International)

**Last Updated**: 2026-04-07 (Session 49 — added Seedance video generation model details)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/model-providers (2026-04-07)

---

## Overview

**BytePlus ARK** is the international version of Volcano Engine ARK (ByteDance's model inference platform). It provides access to the same models as Volcengine for users outside China.

- Chinese domestic endpoint: [`volcengine`](provider-volcengine.md)
- International endpoint: `byteplus` (this page)

Both use separate API keys and endpoints. The model catalog overlaps but the auth and base URL differ.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefixes | `byteplus`, `byteplus-plan` |
| Auth env var | `BYTEPLUS_API_KEY` |
| Auth choice | `byteplus-api-key` |
| Region | International (non-China) |

---

## Quick Start

```bash
openclaw onboard --auth-choice byteplus-api-key
```

Onboarding defaults to the `byteplus-plan` (coding) surface but registers the full `byteplus/*` general catalog at the same time.

Non-interactive:

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice byteplus-api-key \
  --byteplus-api-key "$BYTEPLUS_API_KEY" \
  --gateway-port 18789 \
  --gateway-bind loopback
```

---

## Config Example

```json5
{
  agents: {
    defaults: {
      model: { primary: "byteplus-plan/ark-code-latest" },
    },
  },
}
```

---

## Model Catalog

### General Models (`byteplus/` prefix)

| Model Ref | Name | Notes |
|-----------|------|-------|
| `byteplus/seed-1-8-251228` | Seed 1.8 | General-purpose |
| `byteplus/kimi-k2-5-260127` | Kimi K2.5 | Multimodal |
| `byteplus/glm-4-7-251222` | GLM 4.7 | General-purpose |

### Coding Models (`byteplus-plan/` prefix)

| Model Ref | Name | Notes |
|-----------|------|-------|
| `byteplus-plan/ark-code-latest` | ARK Code Latest | Default coding model |
| `byteplus-plan/doubao-seed-code` | Doubao Seed Code | Code-optimized |
| `byteplus-plan/kimi-k2.5` | Kimi K2.5 | Via coding plan |
| `byteplus-plan/kimi-k2-thinking` | Kimi K2 Thinking | Reasoning via coding plan |
| `byteplus-plan/glm-4.7` | GLM 4.7 | Via coding plan |

---

## Video Generation

BytePlus provides Seedance video generation via the shared `video_generate` tool.

- Default video model: `byteplus/seedance-1-0-lite-t2v-250428`
- Modes: text-to-video and image-to-video (single image reference)
- Video-to-video is **not** supported

```json5
{
  agents: {
    defaults: {
      videoGenerationModel: {
        primary: "byteplus/seedance-1-0-lite-t2v-250428",
      },
    },
  },
}
```

---

## Notes

- In onboarding/configure model pickers, the BytePlus auth choice prefers both `byteplus/*` and `byteplus-plan/*` rows. If those models are not yet loaded, OpenClaw falls back to the unfiltered catalog instead of showing an empty picker.
- The `byteplus` plugin is bundled with OpenClaw — no separate install needed.

---

## See Also

- [Volcengine provider](provider-volcengine.md) — same models, China domestic endpoint
- [Providers reference](providers-reference.md)
- [Model routing](model-routing.md)
