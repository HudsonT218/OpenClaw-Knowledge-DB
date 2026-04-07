# Grok Search

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/grok-search.md

## Overview

OpenClaw supports Grok as a `web_search` provider, using xAI web-grounded responses to produce AI-synthesized answers backed by live search results with citations.

The same `XAI_API_KEY` also powers the built-in `x_search` tool for X (formerly Twitter) post search. If you store the key under `plugins.entries.xai.config.webSearch.apiKey`, OpenClaw reuses it as a fallback for the bundled xAI model provider too.

---

## Get an API Key

1. Get an API key from [xAI](https://console.x.ai/)
2. Set `XAI_API_KEY` in the Gateway environment, or configure via `openclaw configure --section web`

---

## Configuration

```json
{
  "plugins": {
    "entries": {
      "xai": {
        "config": {
          "webSearch": {
            "apiKey": "xai-..."
          }
        }
      }
    }
  },
  "tools": {
    "web": {
      "search": {
        "provider": "grok"
      }
    }
  }
}
```

**Environment alternative**: Set `XAI_API_KEY` in the Gateway environment. For a gateway install, put it in `~/.openclaw/.env`.

---

## x_search Integration

When you choose **Grok** during `openclaw onboard` or `openclaw configure --section web`, OpenClaw offers a follow-up step to enable `x_search` with the same `XAI_API_KEY`. That follow-up:

- Only appears after you choose Grok for `web_search`
- Is not a separate top-level web-search provider choice
- Can optionally set the `x_search` model during the same flow

For post-level X metrics (reposts, replies, bookmarks, views), prefer `x_search` with the exact post URL or status ID instead of a broad search query.

---

## Supported Parameters

| Parameter | Notes |
|-----------|-------|
| `query` | Required |
| `count` | Accepted for compatibility, but Grok returns one synthesized answer with citations |

Provider-specific filters are not currently supported.

---

## Related Docs

- [Web Search Guide](web-search-guide.md) — all providers and auto-detection
- [Gemini Search](search-gemini.md) — AI-synthesized answers via Google grounding
- [xAI Provider](../06-models/provider-xai.md) — xAI model provider configuration
