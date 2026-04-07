# Brave Search

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/brave-search.md

## Overview

OpenClaw supports Brave Search API as a `web_search` provider with structured results, country/language filters, and an optional LLM Context mode.

---

## Get an API Key

1. Create a Brave Search API account at https://brave.com/search/api/
2. In the dashboard, choose the **Search** plan and generate an API key
3. Store the key in config or set `BRAVE_API_KEY` in the Gateway environment

---

## Configuration

```json
{
  "plugins": {
    "entries": {
      "brave": {
        "config": {
          "webSearch": {
            "apiKey": "BRAVE_API_KEY_HERE",
            "mode": "web"
          }
        }
      }
    }
  },
  "tools": {
    "web": {
      "search": {
        "provider": "brave",
        "maxResults": 5,
        "timeoutSeconds": 30
      }
    }
  }
}
```

Provider-specific Brave search settings live under `plugins.entries.brave.config.webSearch.*`. Legacy `tools.web.search.apiKey` still loads through a compatibility shim but is no longer the canonical path.

### Search Modes

`webSearch.mode` controls the Brave transport:

| Mode | Description |
|------|-------------|
| `web` (default) | Normal Brave web search with titles, URLs, and snippets |
| `llm-context` | Brave LLM Context API with pre-extracted text chunks and sources for grounding |

---

## Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search query (required) |
| `count` | Number of results to return (1-10, default: 5) |
| `country` | 2-letter ISO country code (e.g., `US`, `DE`) |
| `language` | ISO 639-1 language code for search results (e.g., `en`, `de`, `fr`) |
| `search_lang` | Brave search-language code (e.g., `en`, `en-gb`, `zh-hans`) |
| `ui_lang` | ISO language code for UI elements (must include region subtag like `en-US`) |
| `freshness` | Time filter: `day` (24h), `week`, `month`, or `year` |
| `date_after` | Only results published after this date (YYYY-MM-DD) |
| `date_before` | Only results published before this date (YYYY-MM-DD) |

---

## Examples

```javascript
// Country and language-specific search
await web_search({ query: "renewable energy", country: "DE", language: "de" });

// Recent results (past week)
await web_search({ query: "AI news", freshness: "week" });

// Date range search
await web_search({ query: "AI developments", date_after: "2024-01-01", date_before: "2024-06-30" });
```

---

## Notes

- Each Brave plan includes **$5/month in free credit** (renewing). The Search plan costs $5 per 1,000 requests, covering 1,000 queries/month. Set a usage limit in the Brave dashboard to avoid unexpected charges.
- The Search plan includes the LLM Context endpoint and AI inference rights. Storing results to train or tune models requires a plan with explicit storage rights.
- `llm-context` mode returns grounded source entries instead of the normal web-search snippet shape.
- `llm-context` mode does not support `ui_lang`, `freshness`, `date_after`, or `date_before`.
- Results are cached for 15 minutes by default (configurable via `cacheTtlMinutes`).

---

## Related Docs

- [Web Search Guide](web-search-guide.md) — all providers and auto-detection
- [Search Providers Reference](search-providers-reference.md) — comparison of all search providers
- [Exa Search](search-exa.md) — neural search with content extraction
- [Perplexity Search](web-search-guide.md#perplexity) — structured results with domain filtering
