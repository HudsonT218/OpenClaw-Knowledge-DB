# DuckDuckGo Search

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/duckduckgo-search.md

## Overview

OpenClaw supports DuckDuckGo as a **key-free** `web_search` provider. No API key or account required.

> **Warning**: DuckDuckGo is an **experimental, unofficial** integration that pulls results from DuckDuckGo's non-JavaScript search pages — not an official API. Expect occasional breakage from bot-challenge pages or HTML changes.

---

## Setup

No API key needed — just set DuckDuckGo as your provider:

```bash
openclaw configure --section web
# Select "duckduckgo" as the provider
```

---

## Configuration

```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "duckduckgo"
      }
    }
  }
}
```

Optional plugin-level settings for region and SafeSearch:

```json
{
  "plugins": {
    "entries": {
      "duckduckgo": {
        "config": {
          "webSearch": {
            "region": "us-en",
            "safeSearch": "moderate"
          }
        }
      }
    }
  }
}
```

---

## Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search query (required) |
| `count` | Results to return (1-10, default: 5) |
| `region` | DuckDuckGo region code (e.g. `us-en`, `uk-en`, `de-de`) |
| `safeSearch` | SafeSearch level: `strict`, `moderate` (default), or `off` |

Region and SafeSearch can also be set in plugin config — tool parameters override config values per-query.

---

## Notes

- **No API key** — works out of the box, zero configuration
- **Experimental** — gathers results from DuckDuckGo's non-JavaScript HTML search pages, not an official API
- **Bot-challenge risk** — DuckDuckGo may serve CAPTCHAs or block requests under heavy/automated use
- **HTML parsing** — results depend on page structure, which can change without notice
- **Auto-detection order** — DuckDuckGo is the first key-free fallback (order 100) in auto-detection. API-backed providers with configured keys run first, then Ollama Web Search (order 110), then SearXNG (order 200)
- **SafeSearch defaults to moderate** when not configured

For production use, consider [Brave Search](search-brave.md) (free tier available) or another API-backed provider.

---

## Related Docs

- [Web Search Guide](web-search-guide.md) — all providers and auto-detection
- [Brave Search](search-brave.md) — structured results with free tier
- [SearXNG Search](search-searxng.md) — self-hosted key-free alternative
