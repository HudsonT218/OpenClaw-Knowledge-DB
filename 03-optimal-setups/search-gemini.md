# Gemini Search

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/gemini-search.md

## Overview

OpenClaw supports Gemini models with built-in [Google Search grounding](https://ai.google.dev/gemini-api/docs/grounding), which returns AI-synthesized answers backed by live Google Search results with citations.

---

## Get an API Key

1. Go to [Google AI Studio](https://aistudio.google.com/apikey) and create an API key
2. Set `GEMINI_API_KEY` in the Gateway environment, or configure via `openclaw configure --section web`

---

## Configuration

```json
{
  "plugins": {
    "entries": {
      "google": {
        "config": {
          "webSearch": {
            "apiKey": "AIza...",
            "model": "gemini-2.5-flash"
          }
        }
      }
    }
  },
  "tools": {
    "web": {
      "search": {
        "provider": "gemini"
      }
    }
  }
}
```

**Environment alternative**: Set `GEMINI_API_KEY` in the Gateway environment. For a gateway install, put it in `~/.openclaw/.env`.

---

## How It Works

Unlike traditional search providers that return a list of links and snippets, Gemini uses Google Search grounding to produce **AI-synthesized answers with inline citations**. Results include both the synthesized answer and the source URLs.

- Citation URLs from Gemini grounding are automatically resolved from Google redirect URLs to direct URLs
- Redirect resolution uses strict SSRF guards — redirects to private/internal targets are blocked

---

## Supported Parameters

| Parameter | Notes |
|-----------|-------|
| `query` | Required |
| `count` | Accepted for compatibility, but Gemini returns one synthesized answer with citations rather than an N-result list |

Provider-specific filters like `country`, `language`, `freshness`, and `domain_filter` are **not** supported.

---

## Model Selection

The default model is `gemini-2.5-flash` (fast and cost-effective). Any Gemini model that supports grounding can be used via `plugins.entries.google.config.webSearch.model`.

---

## Related Docs

- [Web Search Guide](web-search-guide.md) — all providers and auto-detection
- [Grok Search](search-grok.md) — AI-synthesized answers via xAI grounding
- [Search Providers Reference](search-providers-reference.md) — comparison of all search providers
