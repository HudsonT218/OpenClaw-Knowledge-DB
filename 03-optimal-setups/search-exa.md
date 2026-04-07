# Exa Search

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/exa-search.md

## Overview

OpenClaw supports [Exa AI](https://exa.ai/) as a `web_search` provider. Exa offers neural, keyword, and hybrid search modes with built-in content extraction (highlights, text, summaries).

---

## Get an API Key

1. Sign up at [exa.ai](https://exa.ai/) and generate an API key from your dashboard
2. Set `EXA_API_KEY` in the Gateway environment, or configure via `openclaw configure --section web`

---

## Configuration

```json
{
  "plugins": {
    "entries": {
      "exa": {
        "config": {
          "webSearch": {
            "apiKey": "exa-..."
          }
        }
      }
    }
  },
  "tools": {
    "web": {
      "search": {
        "provider": "exa"
      }
    }
  }
}
```

**Environment alternative**: Set `EXA_API_KEY` in the Gateway environment. For a gateway install, put it in `~/.openclaw/.env`.

---

## Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search query (required) |
| `count` | Results to return (1-100) |
| `type` | Search mode: `auto`, `neural`, `fast`, `deep`, `deep-reasoning`, or `instant` |
| `freshness` | Time filter: `day`, `week`, `month`, or `year` |
| `date_after` | Results after this date (YYYY-MM-DD) |
| `date_before` | Results before this date (YYYY-MM-DD) |
| `contents` | Content extraction options (see below) |

### Content Extraction

Exa can return extracted content alongside search results:

```javascript
await web_search({
  query: "transformer architecture explained",
  type: "neural",
  contents: {
    text: true,                          // full page text
    highlights: { numSentences: 3 },     // key sentences
    summary: true,                       // AI summary
  },
});
```

| Contents Option | Type | Description |
|-----------------|------|-------------|
| `text` | `boolean \| { maxCharacters }` | Extract full page text |
| `highlights` | `boolean \| { maxCharacters, query, numSentences, highlightsPerUrl }` | Extract key sentences |
| `summary` | `boolean \| { query }` | AI-generated summary |

### Search Modes

| Mode | Description |
|------|-------------|
| `auto` | Exa picks the best mode (default) |
| `neural` | Semantic/meaning-based search |
| `fast` | Quick keyword search |
| `deep` | Thorough deep search |
| `deep-reasoning` | Deep search with reasoning |
| `instant` | Fastest results |

---

## Notes

- If no `contents` option is provided, Exa defaults to `{ highlights: true }` so results include key sentence excerpts
- `freshness` and `date_after`/`date_before` cannot be combined — use one time-filter mode
- Up to 100 results can be returned per query (subject to Exa search-type limits)
- Results are cached for 15 minutes by default (configurable via `cacheTtlMinutes`)
- Exa is an official API integration with structured JSON responses

---

## Related Docs

- [Web Search Guide](web-search-guide.md) — all providers and auto-detection
- [Brave Search](search-brave.md) — structured results with country/language filters
- [Search Providers Reference](search-providers-reference.md) — comparison of all search providers
