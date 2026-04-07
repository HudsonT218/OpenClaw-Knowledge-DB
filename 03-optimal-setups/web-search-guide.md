# Web Search Guide

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/web.md
- https://docs.openclaw.ai/tools/web-fetch.md

## Overview

OpenClaw provides three web access tools:

- **`web_search`** — structured results from a configured search provider (13 providers)
- **`x_search`** — X (formerly Twitter) post search via xAI
- **`web_fetch`** — lightweight URL fetching with HTML-to-markdown extraction

`web_search` is a lightweight HTTP tool, **not** browser automation. For JS-heavy sites or logins, use the [browser tool](browser-tool.md). For fetching a specific URL directly, use `web_fetch`.

---

## Quick Start

```bash
# Interactive setup wizard
openclaw configure --section web
```

This stores the provider and any needed credentials. You can also set environment variables (e.g. `BRAVE_API_KEY`) and skip manual config.

Once configured, the agent can call:

```javascript
await web_search({ query: "OpenClaw plugin SDK" });
await x_search({ query: "dinner recipes" });
await web_fetch({ url: "https://example.com/article" });
```

---

## Search Providers

### Provider Comparison

| Provider | Result Style | Filters | API Key |
|----------|-------------|---------|---------|
| Brave | Structured snippets | Country, language, time, `llm-context` mode | `BRAVE_API_KEY` |
| DuckDuckGo | Structured snippets | — | None (key-free) |
| Exa | Structured + extracted | Neural/keyword, date, content extraction | `EXA_API_KEY` |
| Firecrawl | Structured snippets | Via `firecrawl_search` tool | `FIRECRAWL_API_KEY` |
| Gemini | AI-synthesized + citations | — | `GEMINI_API_KEY` |
| Grok | AI-synthesized + citations | — | `XAI_API_KEY` |
| Kimi | AI-synthesized + citations | — | `KIMI_API_KEY` / `MOONSHOT_API_KEY` |
| MiniMax Search | Structured snippets | Region (`global` / `cn`) | `MINIMAX_CODE_PLAN_KEY` / `MINIMAX_CODING_API_KEY` |
| Ollama Web Search | Structured snippets | — | None (key-free; requires `ollama signin`) |
| Perplexity | Structured snippets | Country, language, time, domains, content limits | `PERPLEXITY_API_KEY` / `OPENROUTER_API_KEY` |
| SearXNG | Structured snippets | Categories, language | None (self-hosted) |
| Tavily | Structured snippets | Via `tavily_search` tool | `TAVILY_API_KEY` |

### Provider Notes

- **Brave** — Free tier available. Supports `llm-context` mode for richer snippets.
- **DuckDuckGo** — Unofficial HTML integration; no account needed; good for no-key setups.
- **Exa** — Neural + keyword hybrid search with content extraction (highlights, text, summaries).
- **Firecrawl** — Best paired with its dedicated `firecrawl_search` and `firecrawl_scrape` tools for deep extraction.
- **Gemini / Grok / Kimi** — Return one AI-synthesized answer with citations. `count` is accepted for tool compatibility but doesn't change result shape.
- **MiniMax Search** — Has a `global` / `cn` region flag.
- **SearXNG** — Self-hosted meta-search aggregating Google, Bing, DuckDuckGo, and more.
- **Tavily** — Also has a dedicated `tavily_extract` tool for URL extraction.

---

## Auto-Detection Order

If no `provider` is set, OpenClaw picks the first ready provider:

**API-backed (priority order):**
1. Brave (order 10)
2. MiniMax Search (order 15)
3. Gemini (order 20)
4. Grok (order 30)
5. Kimi (order 40)
6. Perplexity (order 50)
7. Firecrawl (order 60)
8. Exa (order 65)
9. Tavily (order 70)

**Key-free fallbacks:**
10. DuckDuckGo (order 100)
11. Ollama Web Search (order 110; requires `ollama signin`)
12. SearXNG (order 200; requires `SEARXNG_BASE_URL`)

If no provider is detected, falls back to Brave (you'll get a missing-key error).

---

## Configuration

```json5
{
  tools: {
    web: {
      search: {
        enabled: true,       // default: true
        provider: "brave",   // or omit for auto-detection
        maxResults: 5,
        timeoutSeconds: 30,
        cacheTtlMinutes: 15,
      },
    },
  },
}
```

Provider-specific config (API keys, base URLs, modes) lives under `plugins.entries.<plugin>.config.webSearch.*`.

### Storing API Keys

**Via config file:**
```json5
{
  plugins: {
    entries: {
      brave: {
        config: {
          webSearch: {
            apiKey: "YOUR_KEY",
          },
        },
      },
    },
  },
}
```

**Via environment variable:**
```bash
export BRAVE_API_KEY="YOUR_KEY"
# For daemon installs, put it in ~/.openclaw/.env
```

All provider key fields support SecretRef objects.

---

## Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search query (required) |
| `count` | Results to return (1–10, default: 5) |
| `country` | 2-letter ISO country code (e.g. "US", "DE") |
| `language` | ISO 639-1 language code (e.g. "en", "de") |
| `search_lang` | Search-language code (Brave only) |
| `freshness` | Time filter: `day`, `week`, `month`, or `year` |
| `date_after` | Results after this date (YYYY-MM-DD) |
| `date_before` | Results before this date (YYYY-MM-DD) |
| `ui_lang` | UI language code (Brave only) |
| `domain_filter` | Domain allowlist/denylist array (Perplexity only) |
| `max_tokens` | Total content budget, default 25000 (Perplexity only) |
| `max_tokens_per_page` | Per-page token limit, default 2048 (Perplexity only) |

**Provider compatibility notes:**
- Brave `llm-context` mode rejects `ui_lang`, `freshness`, `date_after`, `date_before`
- Gemini, Grok, Kimi: `count` accepted for compatibility but doesn't change AI-synthesized answer
- SearXNG only accepts `http://` for trusted private-network/loopback hosts
- Firecrawl and Tavily only support `query` and `count` through `web_search`; use their dedicated tools for advanced options

---

## Examples

```javascript
// Basic search
await web_search({ query: "OpenClaw plugin SDK" });

// German-specific search
await web_search({ query: "TV online schauen", country: "DE", language: "de" });

// Recent results (past week)
await web_search({ query: "AI developments", freshness: "week" });

// Date range
await web_search({
  query: "climate research",
  date_after: "2024-01-01",
  date_before: "2024-06-30",
});

// Domain filtering (Perplexity only)
await web_search({
  query: "product reviews",
  domain_filter: ["-reddit.com", "-pinterest.com"],
});
```

---

## x_search (X / Twitter)

`x_search` queries X posts via xAI. Returns AI-synthesized answers with citations.

```json5
{
  plugins: {
    entries: {
      xai: {
        config: {
          xSearch: {
            enabled: true,
            model: "grok-4-1-fast-non-reasoning",
            inlineCitations: false,
            maxTurns: 2,
            timeoutSeconds: 30,
            cacheTtlMinutes: 15,
          },
        },
      },
    },
  },
}
```

### x_search Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search query (required) |
| `allowed_x_handles` | Restrict results to specific X handles |
| `excluded_x_handles` | Exclude specific X handles |
| `from_date` | Posts on or after this date (YYYY-MM-DD) |
| `to_date` | Posts on or before this date (YYYY-MM-DD) |
| `enable_image_understanding` | Let xAI inspect images in matching posts |
| `enable_video_understanding` | Let xAI inspect videos in matching posts |

**Tip:** For per-post stats (reposts, replies, views), use the exact status URL in the query — broad keyword searches may find the right post but return less complete metadata.

---

## Native Codex Web Search

Codex-capable models can use provider-native Responses `web_search` instead of OpenClaw's managed tool:

```json5
{
  tools: {
    web: {
      search: {
        openaiCodex: {
          enabled: true,
          mode: "cached",        // recommended
          allowedDomains: ["example.com"],
          contextSize: "high",
          userLocation: {
            country: "US",
            city: "New York",
            timezone: "America/New_York",
          },
        },
      },
    },
  },
}
```

- Only activates for Codex-capable models (`openai-codex/*`)
- Non-Codex models continue using managed `web_search`
- `tools.web.search.enabled: false` disables both managed and native search

---

## Tool Profiles

If using tool profiles or allowlists:

```json5
{
  tools: {
    allow: ["web_search", "x_search"],
    // or: allow: ["group:web"]  (includes web_search, x_search, and web_fetch)
  },
}
```

---

## web_fetch Tool

`web_fetch` does a plain HTTP GET and extracts readable content (HTML → markdown or text). Does **not** execute JavaScript.

### Basic Usage

```javascript
await web_fetch({ url: "https://example.com/article" });
```

Enabled by default — no configuration needed.

### Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `url` | string | URL to fetch (required, http/https only) |
| `extractMode` | string | `"markdown"` (default) or `"text"` |
| `maxChars` | number | Truncate output to this many chars |

### How It Works

1. **Fetch** — HTTP GET with Chrome-like User-Agent; blocks private/internal hostnames
2. **Extract** — Runs Readability (main-content extraction) on HTML
3. **Fallback (optional)** — If Readability fails and Firecrawl is configured, retries through Firecrawl API
4. **Cache** — Results cached 15 minutes (configurable)

### Full Config

```json5
{
  tools: {
    web: {
      fetch: {
        enabled: true,
        provider: "firecrawl",      // optional; omit for auto-detect
        maxChars: 50000,
        maxCharsCap: 50000,         // hard cap for maxChars param
        maxResponseBytes: 2000000,  // max download before truncation
        timeoutSeconds: 30,
        cacheTtlMinutes: 15,
        maxRedirects: 3,
        readability: true,
        userAgent: "Mozilla/5.0 ...",  // override User-Agent
      },
    },
  },
}
```

### Firecrawl Fallback

```json5
{
  plugins: {
    entries: {
      firecrawl: {
        enabled: true,
        config: {
          webFetch: {
            apiKey: "fc-...",
            baseUrl: "https://api.firecrawl.dev",
            onlyMainContent: true,
            maxAgeMs: 86400000,   // 1 day
            timeoutSeconds: 60,
          },
        },
      },
    },
  },
}
```

**Notes:**
- `baseUrl` overrides are locked to `https://` and the official Firecrawl host
- If Firecrawl SecretRef is unresolved with no env fallback, gateway startup fails fast
- Legacy `tools.web.fetch.firecrawl.*` is auto-migrated by `openclaw doctor --fix`

---

## Related Topics
- [browser-tool.md](browser-tool.md) — Full browser automation for JS-heavy sites
- [tools-reference.md](tools-reference.md) — All built-in tools
