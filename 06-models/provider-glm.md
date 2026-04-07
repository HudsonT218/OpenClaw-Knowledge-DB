# GLM Models

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/glm.md (primary — scraped directly)

## Overview

GLM is a **model family** (not a company) available through the Z.AI platform. In OpenClaw, GLM models are accessed via the `zai` provider using model IDs like `zai/glm-5`.

---

## CLI Setup

```bash
# Generic API-key setup with endpoint auto-detection
openclaw onboard --auth-choice zai-api-key

# Coding Plan Global (recommended for Coding Plan users)
openclaw onboard --auth-choice zai-coding-global

# Coding Plan CN (China region)
openclaw onboard --auth-choice zai-coding-cn

# General API
openclaw onboard --auth-choice zai-global

# General API CN (China region)
openclaw onboard --auth-choice zai-cn
```

---

## Config Snippet

```json5
{
  env: { ZAI_API_KEY: "sk-..." },
  agents: { defaults: { model: { primary: "zai/glm-5" } } },
}
```

`zai-api-key` lets OpenClaw detect the matching Z.AI endpoint from the key and apply the correct base URL automatically. Use the explicit regional choices when you want to force a specific Coding Plan or general API surface.

---

## Current Bundled GLM Models

OpenClaw currently seeds the bundled `zai` provider with these GLM refs:

| Model ID | Notes |
|----------|-------|
| `glm-5.1` | Latest GLM 5 series |
| `glm-5` | |
| `glm-5-turbo` | Faster/cheaper variant |
| `glm-5v-turbo` | Vision variant |
| `glm-4.7` | GLM 4.7 series |
| `glm-4.7-flash` | |
| `glm-4.7-flashx` | |
| `glm-4.6` | GLM 4.6 series |
| `glm-4.6v` | Vision variant |
| `glm-4.5` | GLM 4.5 series |
| `glm-4.5-air` | |
| `glm-4.5-flash` | |
| `glm-4.5v` | Vision variant |

---

## Notes

- GLM versions and availability can change; check Z.AI's docs for the latest
- Default bundled model ref is `zai/glm-5`
- For provider details, see [provider-zai.md](provider-zai.md)

---

## Related

- [provider-zai.md](provider-zai.md) — Z.AI platform provider details
- [providers-reference.md](providers-reference.md) — All providers overview
