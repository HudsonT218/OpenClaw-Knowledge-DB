# Volcengine Provider (Doubao / ByteDance)

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/volcengine.md (2026-04-07)

---

## Overview

Volcengine is ByteDance's cloud platform, providing Doubao and third-party models through two separate endpoints: `volcengine` (general) and `volcengine-plan` (coding-optimized). Both are provisioned with a single API key.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefixes | `volcengine`, `volcengine-plan` |
| Auth env var | `VOLCANO_ENGINE_API_KEY` |
| General base URL | `https://ark.cn-beijing.volces.com/api/v3` |
| Coding base URL | `https://ark.cn-beijing.volces.com/api/coding/v3` |

---

## CLI Setup

```bash
openclaw onboard --auth-choice volcengine-api-key
```

Non-interactive:

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice volcengine-api-key \
  --volcengine-api-key "$VOLCANO_ENGINE_API_KEY"
```

---

## Config Snippet

```json5
{
  env: { VOLCANO_ENGINE_API_KEY: "..." },
  agents: {
    defaults: {
      model: { primary: "volcengine-plan/ark-code-latest" },
    },
  },
}
```

---

## Built-in Catalog

### General Provider (`volcengine/`)

| Model ref | Context | Notes |
|-----------|---------|-------|
| `volcengine/doubao-seed-1.8` | 256,000 | Doubao flagship |
| `volcengine/kimi-k2.5` | 128,000 | Via Volcengine |
| `volcengine/glm-4.7` | 128,000 | GLM via Volcengine |
| `volcengine/deepseek-v3.2` | 131,000 | — |
| `volcengine/doubao-seed-code-1.5` | 256,000 | Code-optimized |

### Coding Provider (`volcengine-plan/`)

| Model ref | Context | Notes |
|-----------|---------|-------|
| `volcengine-plan/ark-code-latest` | 128,000 | Default coding model |
| `volcengine-plan/doubao-seed-code-1.5` | 256,000 | — |
| `volcengine-plan/doubao-seed-code-1.5-thinking` | 256,000 | With reasoning |
| `volcengine-plan/kimi-k2.5` | 128,000 | Coding plan variant |
| `volcengine-plan/kimi-k2.5-thinking` | 128,000 | With reasoning |
| `volcengine-plan/deepseek-v3.2` | 131,000 | Coding plan variant |

---

## Notes

- A single API key registration provisions both `volcengine` and `volcengine-plan` simultaneously.
- The coding endpoint (`/api/coding/v3`) is rate-limited separately from the general endpoint.
- For daemon deployments: ensure `VOLCANO_ENGINE_API_KEY` is accessible via `~/.openclaw/.env` or systemd environment.

---

## See Also

- [Providers Reference](providers-reference.md)
- [Model Routing](model-routing.md)
- [Provider Authentication](provider-authentication.md)
