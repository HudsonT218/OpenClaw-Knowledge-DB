# OpenCode

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/opencode.md (primary — scraped directly)
- https://docs.openclaw.ai/providers/opencode-go.md

## Overview

OpenCode exposes two hosted catalogs in OpenClaw:

- `opencode/...` for the **Zen** catalog
- `opencode-go/...` for the **Go** catalog

Both catalogs use the same OpenCode API key. OpenClaw keeps the runtime provider IDs split so upstream per-model routing stays correct, but onboarding and docs treat them as one OpenCode setup.

---

## CLI Setup

### Zen Catalog

```bash
openclaw onboard --auth-choice opencode-zen
openclaw onboard --opencode-zen-api-key "$OPENCODE_API_KEY"
```

### Go Catalog

```bash
openclaw onboard --auth-choice opencode-go
openclaw onboard --opencode-go-api-key "$OPENCODE_API_KEY"
```

---

## Config Snippet

```json5
{
  env: { OPENCODE_API_KEY: "sk-..." },
  agents: { defaults: { model: { primary: "opencode/claude-opus-4-6" } } },
}
```

---

## Catalogs

### Zen Catalog (`opencode/`)

- **Runtime provider**: `opencode`
- **Example models**: `opencode/claude-opus-4-6`, `opencode/gpt-5.4`, `opencode/gemini-3-pro`
- **Best for**: Curated OpenCode multi-model proxy

### Go Catalog (`opencode-go/`)

- **Runtime provider**: `opencode-go`
- **Example models**: `opencode-go/kimi-k2.5`, `opencode-go/glm-5`, `opencode-go/minimax-m2.5`
- **Best for**: OpenCode-hosted Kimi/GLM/MiniMax lineup

---

## Notes

- `OPENCODE_ZEN_API_KEY` is also supported as an alternative env var
- Entering one OpenCode key during setup stores credentials for both runtime providers
- You sign in to OpenCode, add billing details, and copy your API key
- Billing and catalog availability are managed from the OpenCode dashboard
- Gemini-backed OpenCode refs stay on the proxy-Gemini path (no native Gemini replay validation or bootstrap rewrites)
- Non-Gemini OpenCode refs keep the minimal OpenAI-compatible replay policy

---

## Related

- [providers-reference.md](providers-reference.md) — All providers overview
- [model-comparison.md](model-comparison.md) — Model capability comparison
