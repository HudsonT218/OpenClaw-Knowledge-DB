# Qianfan Provider (Baidu)

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/qianfan.md (2026-04-07)

---

## Overview

Qianfan is Baidu's MaaS (Model as a Service) platform, providing a unified API routing to multiple models behind a single endpoint. Uses OpenAI compatibility transport.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `qianfan` |
| Auth env var | `QIANFAN_API_KEY` (format: `bce-v3/ALTAK-...`) |
| Base URL | `https://qianfan.baidubce.com/v2` |
| API style | OpenAI-compatible (transport) |

---

## CLI Setup

```bash
openclaw onboard --auth-choice qianfan-api-key
```

Get your API key from the [Qianfan Console](https://console.bce.baidu.com/qianfan/ais/console/applicationConsole/application).

---

## Config Snippet

```json5
{
  env: { QIANFAN_API_KEY: "bce-v3/ALTAK-..." },
  models: {
    providers: {
      qianfan: {
        baseUrl: "https://qianfan.baidubce.com/v2",
        api: "openai-compatible",
      },
    },
  },
  agents: {
    defaults: {
      model: { primary: "qianfan/deepseek-v3.2" },
    },
  },
}
```

---

## Built-in Catalog

| Model ref | Context | Max output | Notes |
|-----------|---------|------------|-------|
| `qianfan/deepseek-v3.2` | 98,304 | 32,768 | DeepSeek V3.2 via Qianfan |
| `qianfan/ernie-5.0-thinking-preview` | 119,000 | 64,000 | ERNIE with reasoning; currently zero-cost |

Both models support reasoning capabilities.

---

## Notes

- API key format is `bce-v3/ALTAK-...` (not a standard `sk-` prefix).
- Uses OpenAI-compatible transport (not native OpenAI request formatting).
- Base URL can be customized if Baidu updates the endpoint.
- Current pricing is zero-cost for preview models (subject to change).

---

## See Also

- [Providers Reference](providers-reference.md)
- [DeepSeek Provider](provider-deepseek.md)
- [Model Routing](model-routing.md)
