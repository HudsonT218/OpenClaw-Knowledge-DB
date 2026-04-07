# Chutes AI Provider

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/chutes.md (2026-04-07)

---

## Overview

Chutes exposes open-source model catalogs through an OpenAI-compatible API. It offers OAuth and API key auth, with a bundled catalog of TEE (Trusted Execution Environment) model variants.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `chutes` |
| Auth env var | `CHUTES_API_KEY` (or via OAuth) |
| Base URL | `https://llm.chutes.ai/v1` |
| API style | OpenAI-compatible |

---

## CLI Setup

```bash
# OAuth
openclaw onboard --auth-choice chutes

# API key
openclaw onboard --auth-choice chutes-api-key
```

Get API keys from chutes.ai/settings/api-keys.

---

## Config Snippet

```json5
{
  env: { CHUTES_API_KEY: "cpk-..." },
  agents: {
    defaults: {
      model: { primary: "chutes/chutes-pro" },
    },
  },
}
```

---

## Model Aliases

| Alias | Resolves To |
|-------|-------------|
| `chutes/chutes-fast` | `GLM-4.7-FP8` |
| `chutes/chutes-pro` | `DeepSeek-V3.2-TEE` |
| `chutes/chutes-vision` | `Mistral-Small-3.2-24B-Instruct-2506` |

---

## Built-in Catalog

| Model ref | Notes |
|-----------|-------|
| `chutes/GLM-4.7-TEE` | GLM in TEE |
| `chutes/GLM-4.7-FP8` | FP8 quantized |
| `chutes/DeepSeek-V3.2-TEE` | DeepSeek in TEE |
| `chutes/Kimi-K2.5-TEE` | Kimi in TEE |
| `chutes/Qwen3-Coder-Next-TEE` | Coding model in TEE |
| `chutes/gpt-oss-120b-TEE` | 120B OSS model |

---

## Notes

- TEE variants run inside Trusted Execution Environments for additional privacy guarantees.
- Both OAuth and API key auth use the same `chutes` provider ID.
- When discovery fails, the bundled fallback catalog is used.

---

## See Also

- [Providers Reference](providers-reference.md)
- [vLLM Provider](provider-vllm.md) — self-hosted alternative
- [Provider Authentication](provider-authentication.md)
