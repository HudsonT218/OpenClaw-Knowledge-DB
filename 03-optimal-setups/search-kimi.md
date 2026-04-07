# Kimi Search

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/kimi-search.md

## Overview

OpenClaw supports Kimi as a `web_search` provider, using Moonshot web search to produce AI-synthesized answers with citations.

---

## Get an API Key

1. Get an API key from [Moonshot AI](https://platform.moonshot.cn/)
2. Set `KIMI_API_KEY` or `MOONSHOT_API_KEY` in the Gateway environment, or configure via `openclaw configure --section web`

During setup, OpenClaw also prompts for:
- **Moonshot API region**: `https://api.moonshot.ai/v1` (international) or `https://api.moonshot.cn/v1` (China)
- **Default model**: defaults to `kimi-k2.5`

---

## Configuration

```json
{
  "plugins": {
    "entries": {
      "moonshot": {
        "config": {
          "webSearch": {
            "apiKey": "sk-...",
            "baseUrl": "https://api.moonshot.ai/v1",
            "model": "kimi-k2.5"
          }
        }
      }
    }
  },
  "tools": {
    "web": {
      "search": {
        "provider": "kimi"
      }
    }
  }
}
```

**China API host note**: If you use the China API host for chat (`models.providers.moonshot.baseUrl: https://api.moonshot.cn/v1`), OpenClaw reuses that same host for Kimi `web_search` when `tools.web.search.kimi.baseUrl` is omitted. This prevents keys from [platform.moonshot.cn](https://platform.moonshot.cn/) accidentally hitting the international endpoint (which often returns HTTP 401).

**Environment alternative**: Set `KIMI_API_KEY` or `MOONSHOT_API_KEY` in the Gateway environment. For a gateway install, put it in `~/.openclaw/.env`.

---

## Supported Parameters

| Parameter | Notes |
|-----------|-------|
| `query` | Required |
| `count` | Accepted for compatibility, but Kimi returns one synthesized answer with citations |

Provider-specific filters are not currently supported.

---

## Related Docs

- [Web Search Guide](web-search-guide.md) — all providers and auto-detection
- [Moonshot AI Provider](../06-models/provider-moonshot.md) — Moonshot model configuration
- [Gemini Search](search-gemini.md) — AI-synthesized answers via Google grounding
