# Tavily Search Tool

**Last Updated**: 2026-04-07 (Session 27 — new doc from official /tools/tavily)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/tavily

---

## Overview

OpenClaw integrates Tavily in two distinct ways:

| Mode | How to Use | Best For |
|------|-----------|---------|
| **`web_search` provider** | Set `tools.web.search.provider: "tavily"` | Standard web search via the unified `web_search` tool |
| **Plugin tools** | Enable the Tavily plugin; access `tavily_search` and `tavily_extract` | Fine-grained control, URL extraction |

Tavily is a search API designed for AI applications — results are structured and optimized for LLM consumption rather than raw HTML.

---

## Setup

1. Create an account at [tavily.com](https://tavily.com)
2. Generate an API key in the dashboard
3. Configure via config file or environment variable:

```bash
export TAVILY_API_KEY="tvly-..."
```

---

## Configuration

### As `web_search` Provider

```json5
{
  tools: {
    web: {
      search: {
        provider: "tavily",
      },
    },
  },
  plugins: {
    entries: {
      tavily: {
        enabled: true,
        config: {
          webSearch: {
            apiKey: "tvly-...",
            baseUrl: "https://api.tavily.com",
          },
        },
      },
    },
  },
}
```

### Plugin Tools Only (without replacing `web_search`)

```json5
{
  plugins: {
    entries: {
      tavily: {
        enabled: true,
        config: {
          webSearch: {
            apiKey: "tvly-...",
          },
        },
      },
    },
  },
}
```

When the plugin is enabled, the `tavily_search` and `tavily_extract` tools become available alongside whatever `web_search` provider is configured.

---

## Plugin Tools

### `tavily_search`

Performs a Tavily web search with full parameter control.

| Parameter | Type | Description |
|-----------|------|-------------|
| `query` | string | Search query |
| `search_depth` | `"basic"` \| `"advanced"` | See depth table below |
| `topic` | string | Topic filter |
| `max_results` | number | Maximum results to return |
| `include_answer` | boolean | Include AI-synthesized answer |
| `time_range` | string | Recency filter |
| `include_domains` | string[] | Restrict to these domains |
| `exclude_domains` | string[] | Exclude these domains |

**Search Depth:**

| Value | Speed | Quality |
|-------|-------|---------|
| `basic` | Faster | High relevance |
| `advanced` | Slower | Highest relevance |

### `tavily_extract`

Extracts full content from one or more URLs.

| Parameter | Type | Description |
|-----------|------|-------------|
| `urls` | string[] | URLs to extract content from |
| `query` | string | Context query to guide extraction |
| `extract_depth` | `"basic"` \| `"advanced"` | See depth table below |
| `chunks_per_source` | number | Content chunks returned per URL |
| `include_images` | boolean | Include images from extracted pages |

**Extract Depth:**

| Value | Use Case |
|-------|---------|
| `basic` | Simple static pages |
| `advanced` | JavaScript-rendered or complex pages |

---

## Choosing the Right Tool

| Scenario | Recommended Tool |
|----------|-----------------|
| General web search | `web_search` (any provider) |
| Searches needing time range, domain filters, or synthesized answer | `tavily_search` |
| Retrieve and parse content from known URLs | `tavily_extract` |

---

## Related Topics

- [web-search-guide.md](web-search-guide.md) — All search providers, auto-detection order, configuration
- [tool-firecrawl.md](tool-firecrawl.md) — Firecrawl: alternative with bot-protected site support
- [browser-tool.md](browser-tool.md) — Full browser automation for JS-heavy sites requiring login
