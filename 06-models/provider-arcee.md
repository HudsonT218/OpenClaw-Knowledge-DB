# Arcee AI Provider

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/arcee.md (2026-04-07)

---

## Overview

Arcee AI provides Trinity mixture-of-experts (MoE) models. Access is available directly via the Arcee platform or through OpenRouter. All Trinity models are Apache 2.0 licensed.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `arcee` |
| Auth env vars | `ARCEEAI_API_KEY` (direct) or `OPENROUTER_API_KEY` (via OpenRouter) |
| API style | OpenAI-compatible |

---

## CLI Setup

```bash
# Direct Arcee access
openclaw onboard --auth-choice arcee-api-key

# Via OpenRouter (uses existing OpenRouter key)
openclaw models set arcee/trinity-large-thinking
```

---

## Config Snippet

```json5
{
  env: { ARCEEAI_API_KEY: "your-arcee-key" },
  agents: {
    defaults: {
      model: { primary: "arcee/trinity-large-thinking" },
    },
  },
}
```

---

## Built-in Catalog

| Model ref | Parameters | Context | Price (input/output per 1M tokens) | Notes |
|-----------|-----------|---------|-------------------------------------|-------|
| `arcee/trinity-large-thinking` | — | 256,000 | $0.25 / $0.90 | MoE with extended reasoning |
| `arcee/trinity-large-preview` | 400B | 128,000 | $0.25 / $1.00 | General-purpose preview |
| `arcee/trinity-mini-26b` | 26B | — | $0.045 / $0.15 | Lightweight, cost-efficient |

---

## Capabilities

| Feature | Supported |
|---------|-----------|
| Streaming | ✓ |
| Tool use / function calling | ✓ |
| Structured JSON output | ✓ |
| Extended thinking (reasoning) | ✓ (`trinity-large-thinking` only) |

---

## Notes

- Arcee Trinity models are Apache 2.0 licensed — no usage restrictions for commercial deployment.
- The `trinity-large-thinking` model supports `/think` directive for visible reasoning chains.
- For daemon environments, set `ARCEEAI_API_KEY` in `~/.openclaw/.env`.

---

## See Also

- [OpenRouter Provider](provider-openrouter.md)
- [Providers Reference](providers-reference.md)
- [Thinking Levels](../03-optimal-setups/thinking-levels.md)
