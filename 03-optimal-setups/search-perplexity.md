# Perplexity Search

**Last Updated**: 2026-04-07 (Session 39)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/perplexity-search.md
- https://docs.openclaw.ai/providers/perplexity-provider.md

---

## Overview

OpenClaw supports Perplexity as a `web_search` provider via two paths:

1. **Native Perplexity Search API** (`pplx-` key) — returns structured results with `title`, `url`, and `snippet` fields, with rich filtering options.
2. **Perplexity Sonar via OpenRouter** (`sk-or-` key or explicit baseUrl/model) — returns AI-synthesized answers with citations via chat-completions.

The transport is **auto-selected** based on API key prefix or explicit compatibility config.

---

## Getting an API Key

1. Create a Perplexity account at https://www.perplexity.ai/settings/api
2. Generate an API key in the dashboard
3. Store the key in config or set `PERPLEXITY_API_KEY` in the Gateway environment

---

## Transport Auto-Selection

| API Key Prefix | Transport | Features |
|----------------|-----------|----------|
| `pplx-` | Native Perplexity Search API | Structured results, domain/language/date filters |
| `sk-or-` | OpenRouter (Sonar) | AI-synthesized answers with citations |

If `OPENROUTER_API_KEY` is set, or `plugins.entries.perplexity.config.webSearch.baseUrl` / `model` is configured, the provider switches to the chat-completions (Sonar) path.

---

## Configuration

### Native Perplexity Search API

```json5
{
  plugins: {
    entries: {
      perplexity: {
        config: {
          webSearch: {
            apiKey: "pplx-...",
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: {
        provider: "perplexity",
      },
    },
  },
}
```

### OpenRouter / Sonar Compatibility

```json5
{
  plugins: {
    entries: {
      perplexity: {
        config: {
          webSearch: {
            apiKey: "<openrouter-api-key>",
            baseUrl: "https://openrouter.ai/api/v1",
            model: "perplexity/sonar-pro",
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: {
        provider: "perplexity",
      },
    },
  },
}
```

---

## Setting the API Key

**Via interactive wizard:**

```bash
openclaw configure --section web
```

This stores the key in `~/.openclaw/openclaw.json` under `plugins.entries.perplexity.config.webSearch.apiKey`. That field also accepts SecretRef objects.

**Via CLI directly:**

```bash
openclaw config set plugins.entries.perplexity.config.webSearch.apiKey "pplx-xxxxxxxxxxxx"
```

**Via environment variable:**

Set `PERPLEXITY_API_KEY` or `OPENROUTER_API_KEY` in the Gateway process environment. For a daemon install (launchd/systemd), add it to `~/.openclaw/.env` or your service environment.

---

## Tool Parameters

These parameters apply to the **native Perplexity Search API** path (`pplx-` key):

| Parameter | Description |
|-----------|-------------|
| `query` | Search query (required) |
| `count` | Number of results to return (1–10, default: 5) |
| `country` | 2-letter ISO country code (e.g., `"US"`, `"DE"`) |
| `language` | ISO 639-1 language code (e.g., `"en"`, `"de"`, `"fr"`) |
| `freshness` | Time filter: `day` (24h), `week`, `month`, or `year` |
| `date_after` | Only results published after this date (`YYYY-MM-DD`) |
| `date_before` | Only results published before this date (`YYYY-MM-DD`) |
| `domain_filter` | Domain allowlist/denylist array (max 20 entries) |
| `max_tokens` | Total content budget (default: 25000, max: 1000000) |
| `max_tokens_per_page` | Per-page token limit (default: 2048) |

For the **legacy Sonar/OpenRouter** path:
- `query`, `count`, and `freshness` are accepted
- `count` is compatibility-only — the response is one synthesized answer with citations
- Search API–only filters (`country`, `language`, `date_after`, `date_before`, `domain_filter`, `max_tokens`, `max_tokens_per_page`) return explicit errors

---

## Usage Examples

```javascript
// Country and language-specific search
await web_search({
  query: "renewable energy",
  country: "DE",
  language: "de",
});

// Recent results (past week)
await web_search({
  query: "AI news",
  freshness: "week",
});

// Date range search
await web_search({
  query: "AI developments",
  date_after: "2024-01-01",
  date_before: "2024-06-30",
});

// Domain filtering (allowlist)
await web_search({
  query: "climate research",
  domain_filter: ["nature.com", "science.org", ".edu"],
});

// Domain filtering (denylist — prefix with -)
await web_search({
  query: "product reviews",
  domain_filter: ["-reddit.com", "-pinterest.com"],
});

// Larger content extraction
await web_search({
  query: "detailed AI research",
  max_tokens: 50000,
  max_tokens_per_page: 4096,
});
```

### Domain Filter Rules

- Maximum 20 domains per filter
- Cannot mix allowlist and denylist in the same request
- Use `-` prefix for denylist entries (e.g., `["-reddit.com"]`)

---

## Notes

- If `provider: "perplexity"` is configured and the Perplexity key SecretRef is unresolved with no env fallback, startup/reload **fails fast**
- Results are cached for 15 minutes by default (configurable via `cacheTtlMinutes`)
- The native Perplexity Search API returns structured rows (`title`, `url`, `snippet`); the OpenRouter Sonar path returns one synthesized answer with citations

---

## Related

- [Web Search Guide](web-search-guide.md) — all providers and auto-detection order
- [Perplexity Provider](../06-models/provider-perplexity.md) — provider setup details
- [Brave Search](search-brave.md) — structured results with similar filtering options
- [Exa Search](search-exa.md) — neural search with content extraction
