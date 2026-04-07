# OpenCode Go Provider

**Last Updated**: 2026-04-07 (Session 28)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/opencode-go.md

---

## Overview

OpenCode Go is the **Go catalog** within the OpenCode ecosystem. It maintains separate runtime routing from the main Zen catalog while sharing the same API credentials. The explicit `opencode-go/` prefix ensures upstream per-model routing stays correct.

---

## Difference from Regular OpenCode

| Feature | OpenCode (Zen) | OpenCode Go |
|---------|---------------|-------------|
| Prefix | `opencode/` | `opencode-go/` |
| API Key | `OPENCODE_API_KEY` (shared) | `OPENCODE_API_KEY` (shared) |
| Models | Zen catalog (many) | Go catalog (Kimi/GLM/MiniMax) |
| Default model | `opencode/kimi-k2.5` | `opencode-go/kimi-k2.5` |

The distinction matters because both catalogs share onboarding infrastructure but use separate model namespaces to ensure requests route to the correct upstream.

---

## Models

| Model | Description |
|-------|-------------|
| `opencode-go/kimi-k2.5` | Kimi K2.5 via Go catalog (default) |
| `opencode-go/glm-5` | GLM-5 via Go catalog |
| `opencode-go/minimax-m2.5` | MiniMax M2.5 via Go catalog |

---

## Setup

```bash
# Interactive onboarding (shared key with Zen catalog)
openclaw onboard --auth-choice opencode-go

# Or set key directly
export OPENCODE_API_KEY="your-key"
```

---

## Configuration

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "opencode-go/kimi-k2.5"
      }
    }
  }
}
```

---

## Notes

- Both `opencode/` and `opencode-go/` use the **same** `OPENCODE_API_KEY`
- If you already have the Zen catalog configured, the Go catalog inherits those credentials automatically
- Use `opencode-go/` prefix explicitly to ensure routing to the Go catalog models

---

## Related Docs

- [provider-opencode.md](provider-opencode.md) — OpenCode Zen catalog (main catalog)
- [provider-glm.md](provider-glm.md) — GLM models via Z.AI
- [provider-kilocode.md](provider-kilocode.md) — Kilo unified gateway
- [providers-reference.md](providers-reference.md) — All providers
