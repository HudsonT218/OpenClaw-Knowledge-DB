# SearXNG Search

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/searxng-search.md

## Overview

OpenClaw supports [SearXNG](https://docs.searxng.org/) as a **self-hosted, key-free** `web_search` provider. SearXNG is an open-source meta-search engine that aggregates results from Google, Bing, DuckDuckGo, and other sources.

**Advantages:**
- **Free and unlimited** — no API key or commercial subscription required
- **Privacy / air-gap** — queries never leave your network
- **Works anywhere** — no region restrictions on commercial search APIs

---

## Setup

1. **Run a SearXNG instance**:
   ```bash
   docker run -d -p 8888:8080 searxng/searxng
   ```
   Or use any existing SearXNG deployment. See [SearXNG docs](https://docs.searxng.org/) for production setup.

2. **Configure**:
   ```bash
   openclaw configure --section web
   # Select "searxng" as the provider
   ```
   
   Or set the env var and let auto-detection find it:
   ```bash
   export SEARXNG_BASE_URL="http://localhost:8888"
   ```

---

## Configuration

```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "searxng"
      }
    }
  }
}
```

Plugin-level settings for the SearXNG instance:

```json
{
  "plugins": {
    "entries": {
      "searxng": {
        "config": {
          "webSearch": {
            "baseUrl": "http://localhost:8888",
            "categories": "general,news",
            "language": "en"
          }
        }
      }
    }
  }
}
```

The `baseUrl` field also accepts SecretRef objects.

---

## Environment Variable

```bash
export SEARXNG_BASE_URL="http://localhost:8888"
```

When `SEARXNG_BASE_URL` is set and no explicit provider is configured, auto-detection picks SearXNG automatically (at the lowest priority — any API-backed provider with a key wins first).

---

## Plugin Config Reference

| Field | Description |
|-------|-------------|
| `baseUrl` | Base URL of your SearXNG instance (required) |
| `categories` | Comma-separated categories: `general`, `news`, `science`, etc. |
| `language` | Language code for results: `en`, `de`, `fr`, etc. |

---

## Transport Rules

- `https://` works for public or private SearXNG hosts
- `http://` is only accepted for trusted private-network or loopback hosts
- Public SearXNG hosts must use `https://`

---

## Notes

- **JSON API** — uses SearXNG's native `format=json` endpoint, not HTML scraping
- **No API key** — works with any SearXNG instance out of the box
- **Auto-detection order** — SearXNG is checked last (order 200). API-backed providers with keys run first, then DuckDuckGo (order 100), then Ollama Web Search (order 110)
- **Self-hosted** — you control the instance, queries, and upstream search engines
- **Categories default to `general`** when not configured

> **Tip**: For SearXNG JSON API to work, make sure your SearXNG instance has the `json` format enabled in its `settings.yml` under `search.formats`.

---

## Related Docs

- [Web Search Guide](web-search-guide.md) — all providers and auto-detection
- [DuckDuckGo Search](search-duckduckgo.md) — another key-free fallback
- [Brave Search](search-brave.md) — structured results with free tier
