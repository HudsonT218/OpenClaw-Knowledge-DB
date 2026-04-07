# Firecrawl Tool

**Last Updated**: 2026-04-07 (Session 27 — new doc from official /tools/firecrawl)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/firecrawl

---

## Overview

Firecrawl is a hosted extraction and search service that excels at:
- **Bot-protected sites** — automatic stealth proxy retries bypass common bot defenses
- **JavaScript-heavy pages** — full rendering before extraction
- **Cached results** — reduces cost and latency for repeated fetches

OpenClaw integrates Firecrawl in three ways:

| Mode | Description |
|------|-------------|
| **`web_search` provider** | Use Firecrawl as the engine behind the standard `web_search` tool |
| **Plugin tools** | `firecrawl_search` and `firecrawl_scrape` with full parameter control |
| **`web_fetch` fallback** | Firecrawl used automatically when local Readability extraction fails |

---

## Setup

1. Create a Firecrawl account at [firecrawl.dev](https://firecrawl.dev)
2. Generate an API key
3. Set it via environment variable or config:

```bash
export FIRECRAWL_API_KEY="fc-..."
```

---

## Configuration

### As `web_search` Provider

```json5
{
  tools: {
    web: {
      search: {
        provider: "firecrawl",
      },
    },
  },
  plugins: {
    entries: {
      firecrawl: {
        enabled: true,
        config: {
          webSearch: {
            apiKey: "fc-...",
            baseUrl: "https://api.firecrawl.dev",
          },
        },
      },
    },
  },
}
```

### As `web_fetch` Fallback

```json5
{
  plugins: {
    entries: {
      firecrawl: {
        enabled: true,
        config: {
          webFetch: {
            apiKey: "fc-...",
            onlyMainContent: true,
            maxAgeMs: 172800000,   // 2 days (default)
            timeoutSeconds: 30,
          },
        },
      },
    },
  },
}
```

**Auto-migration:** Run `openclaw doctor --fix` to automatically migrate older Firecrawl config shapes to the current format.

---

## `web_fetch` Extraction Order

When fetching a URL, OpenClaw tries extraction methods in this sequence:

1. **Readability** (local, no API call) — fast, works on most simple pages
2. **Firecrawl** (if configured + API key present) — for complex or bot-protected pages
3. **Basic HTML cleanup** — last-resort fallback

Firecrawl activates in step 2 only when needed, minimizing credit usage.

---

## Plugin Tools

### `firecrawl_search`

Firecrawl-specific search with additional result options.

| Parameter | Description |
|-----------|-------------|
| `query` | Search query |
| `sources` | Source categories (news, academic, etc.) |
| `categories` | Filter by content category |
| `scrape_results` | Whether to scrape the full content of result pages |

### `firecrawl_scrape`

Targets difficult pages that standard extraction cannot handle.

| Parameter | Description |
|-----------|-------------|
| `url` | Target URL to scrape |
| `extraction_mode` | Content extraction mode |
| `max_chars` | Character limit for returned content |
| `cache` | Whether to use cached results |
| `timeout_seconds` | Request timeout |
| `proxy` | Proxy mode: `"none"` / `"basic"` / `"auto"` |

---

## Bot Protection Strategy

When `proxy: "auto"` is set:

1. Firecrawl first attempts a basic request (no proxy)
2. If the site returns a bot-detection response, it automatically retries with **stealth proxies**
3. Stealth proxy retries consume additional credits

Use `"auto"` for sites known to have bot protection. Use `"basic"` for standard sites to avoid unnecessary credit spending.

```json5
// In a firecrawl_scrape call or plugin config:
{
  proxy: "auto",
  cache: true,   // avoid re-spending credits on repeated fetches
}
```

---

## Related Topics

- [web-search-guide.md](web-search-guide.md) — All search providers, auto-detection order
- [tool-tavily.md](tool-tavily.md) — Tavily: structured search + URL extraction
- [browser-tool.md](browser-tool.md) — Full browser automation (login-gated sites, interactive JS)
