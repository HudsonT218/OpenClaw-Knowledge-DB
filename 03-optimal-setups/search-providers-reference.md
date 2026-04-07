# Web Search Providers: Detailed Reference

**Last Updated**: 2026-04-07 (Session 30 — added Perplexity provider)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/brave-search.md
- https://docs.openclaw.ai/tools/exa-search.md
- https://docs.openclaw.ai/tools/duckduckgo-search.md
- https://docs.openclaw.ai/tools/gemini-search.md
- https://docs.openclaw.ai/tools/grok-search.md
- https://docs.openclaw.ai/tools/perplexity-search.md
- https://docs.openclaw.ai/tools/kimi-search.md
- https://docs.openclaw.ai/tools/searxng-search.md
- https://docs.openclaw.ai/tools/ollama-search.md

## Overview

This page documents each `web_search` provider in detail: API key requirements, plugin-level config, tool parameters, and key behavior. For the high-level comparison and auto-detection order, see [web-search-guide.md](web-search-guide.md).

---

## Brave Search

### API Key Setup
1. Sign up at brave.com/search/api and select the Search plan
2. Generate an API key
3. Store as `BRAVE_API_KEY` in `~/.openclaw/.env` or set via `openclaw configure --section web`

### Configuration
```json5
{
  plugins: {
    entries: {
      brave: {
        config: {
          webSearch: {
            apiKey: "BSA...",       // optional if BRAVE_API_KEY env var set
            mode: "web",            // "web" (default) or "llm-context"
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: {
        provider: "brave",
      },
    },
  },
}
```

### Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search string (required) |
| `count` | Number of results, 1–10 (default: 5) |
| `country` | ISO country code for localization |
| `language` | ISO language code |
| `freshness` | Time filter: `day`, `week`, `month`, or `year` |
| `date_after` | Lower date bound (YYYY-MM-DD) |
| `date_before` | Upper date bound (YYYY-MM-DD) |

> **Note:** `llm-context` mode returns pre-extracted text chunks optimized for LLM grounding but does **not** support `freshness` or date filters.

### Pricing
Free plan includes ~$5/month credit (~1,000 queries at $5/1,000 requests). Model training requires explicit storage rights in your subscription tier.

---

## DuckDuckGo Search

### API Key Setup
No API key required. Works immediately after setting provider to `"duckduckgo"`.

### Configuration
```json5
{
  plugins: {
    entries: {
      duckduckgo: {
        config: {
          webSearch: {
            region: "us-en",            // optional, e.g. uk-en, de-de
            safeSearch: "moderate",     // strict | moderate | off
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: {
        provider: "duckduckgo",
      },
    },
  },
}
```

### Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search string (required) |
| `count` | Number of results, 1–10 (default: 5) |
| `region` | DuckDuckGo region code (overrides config per-request) |
| `safeSearch` | Filter level: strict, moderate, off (overrides config) |

### Key Notes
- **Experimental**: scrapes non-JS HTML pages; not an official API
- **Auto-detection priority**: order 100 (first key-free fallback)
- Default safe search: moderate

---

## Exa Search

### API Key Setup
1. Sign up at exa.ai and generate an API key
2. Store as `EXA_API_KEY` in `~/.openclaw/.env` or configure via `openclaw configure --section web`

### Configuration
```json5
{
  plugins: {
    entries: {
      exa: {
        config: {
          webSearch: {
            apiKey: "exa-...",
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: {
        provider: "exa",
      },
    },
  },
}
```

### Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search string (required) |
| `count` | Number of results, 1–100 |
| `type` | Search mode: `auto`, `neural`, `fast`, `deep`, `deep-reasoning`, `instant` |
| `freshness` | Time filter: `day`, `week`, `month`, `year` |
| `date_after` | Lower date bound (YYYY-MM-DD) |
| `date_before` | Upper date bound (YYYY-MM-DD) |
| `contents` | Content extraction options (see below) |

### Content Extraction (`contents`)

| Option | Description |
|--------|-------------|
| `text: true` | Extract full page text |
| `highlights: { numSentences, maxCharacters, highlightsPerUrl }` | Key sentence excerpts |
| `summary: true` | AI-generated page summary |

Default (when `contents` omitted): `{ highlights: true }` — returns key sentence excerpts.

Results are cached for 15 minutes.

---

## Gemini Search

### API Key Setup
1. Create key at [Google AI Studio](https://aistudio.google.com/apikey)
2. Store as `GEMINI_API_KEY` in `~/.openclaw/.env` or configure via `openclaw configure --section web`

### Configuration
```json5
{
  plugins: {
    entries: {
      google: {
        config: {
          webSearch: {
            apiKey: "AIza...",            // optional if env var set
            model: "gemini-2.5-flash",   // default
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: {
        provider: "gemini",
      },
    },
  },
}
```

### Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search string (required) |
| `count` | Accepted for compatibility (does not change result shape) |

> **Note:** Gemini returns one AI-synthesized answer with citations (backed by live Google Search), not a list of N results. Country, language, freshness, and domain filters are not supported.

### Model Selection
Any Gemini model supporting grounding can be used via `plugins.entries.google.config.webSearch.model`. Default is `gemini-2.5-flash`.

### Behavior
- Automatic redirect resolution: Google redirect URLs are resolved to direct URLs
- SSRF guard blocks private/internal redirect targets

---

## Grok Search

### API Key Setup
1. Generate credentials at [xAI console](https://console.x.ai/)
2. Store as `XAI_API_KEY` in `~/.openclaw/.env` or configure via `openclaw configure --section web`

### Configuration
```json5
{
  plugins: {
    entries: {
      xai: {
        config: {
          webSearch: {
            apiKey: "xai-...",   // optional if XAI_API_KEY env var set
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: {
        provider: "grok",
      },
    },
  },
}
```

### Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search string (required) |
| `count` | Accepted for compatibility (returns one synthesized answer) |

> **Note:** Grok returns a single AI-synthesized answer regardless of `count`. Provider-specific filters are not currently supported.

### X Post Search
The same `XAI_API_KEY` also enables the `x_search` tool for searching X (formerly Twitter) posts, including post metrics (reposts, replies, bookmarks, views). Configure during onboarding or add via `openclaw configure --section web`.

---

## Kimi Search

### API Key Setup
1. Obtain key from [Moonshot AI platform](https://platform.moonshot.cn/)
2. Store as `KIMI_API_KEY` or `MOONSHOT_API_KEY` in `~/.openclaw/.env`

### Configuration
```json5
{
  plugins: {
    entries: {
      moonshot: {
        config: {
          webSearch: {
            apiKey: "sk-...",                          // optional if env var set
            baseUrl: "https://api.moonshot.ai/v1",    // or .cn for China
            model: "kimi-k2.5",                       // default
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: {
        provider: "kimi",
      },
    },
  },
}
```

### Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search string (required) |
| `count` | Accepted for compatibility (returns one synthesized answer) |

> **Note:** Kimi returns one AI-synthesized answer with inline citations. Uses Moonshot web search grounding, similar to Gemini and Grok.

### Host Reuse
If you already use the Moonshot China endpoint for chat models, OpenClaw automatically reuses that host for Kimi search unless you explicitly override via `tools.web.search.kimi.baseUrl`.

---

## SearXNG Search

### API Key Setup
No API key required. You must provide a self-hosted (or known) SearXNG instance URL.

### Quick Start (Docker)
```bash
docker run -d -p 8888:8080 searxng/searxng
```
Then set `SEARXNG_BASE_URL=http://localhost:8888`.

### Configuration
```json5
{
  plugins: {
    entries: {
      searxng: {
        config: {
          webSearch: {
            baseUrl: "http://localhost:8888",   // required
            categories: "general,news",          // optional
            language: "en",                      // optional
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: {
        provider: "searxng",
      },
    },
  },
}
```

The `baseUrl` also accepts a `SecretRef` object for managed credentials.

### Tool Parameters

| Parameter | Description |
|-----------|-------------|
| `query` | Search string (required) |
| `count` | Number of results |
| `categories` | Search categories (e.g., general, news, science) |
| `language` | Result language code (e.g., en, de, fr) |

### Requirements
- SearXNG instance must have JSON format enabled in `settings.yml` (`format: json`)
- Transport rules: use `https://` for public hosts; `http://` only for private/loopback
- **Auto-detection priority**: order 200 (after DuckDuckGo and Ollama)

### Behavior
Uses SearXNG's native JSON API (`format=json`). Aggregates results from Google, Bing, DuckDuckGo, and other sources configured in your SearXNG instance.

---

## Ollama Web Search

### API Key Setup
No separate API key. Requires a running Ollama instance and `ollama signin` authentication.

```bash
ollama signin
```

### Configuration
```json5
{
  tools: {
    web: {
      search: {
        provider: "ollama",
      },
    },
  },
}
```

### Host Override
```json5
{
  models: {
    providers: {
      ollama: {
        baseUrl: "http://ollama-host:11434",
      },
    },
  },
}
```

### Key Details

| Item | Value |
|------|-------|
| Default host | `http://127.0.0.1:11434` |
| API endpoint | Ollama's experimental `/api/experimental/web_search` |
| Auth | Reuses `models.providers.ollama.apiKey` if bearer auth is configured |
| Result format | Structured output with titles, URLs, snippets |
| Auto-detection priority | Order 110 (after DuckDuckGo, before SearXNG) |

### Requirements
- Reachable Ollama instance from OpenClaw
- User authenticated via `ollama signin`
- Setup warning issued if host is unreachable or unauthenticated

---

## Perplexity

OpenClaw integrates Perplexity as a `web_search` provider with two operational modes: the native Perplexity Search API and a legacy OpenRouter/Sonar compatibility mode.

### API Key Setup

1. Create a Perplexity account at perplexity.ai
2. Generate an API key from the dashboard
3. Store as `PERPLEXITY_API_KEY` in `~/.openclaw/.env` or via `openclaw configure --section web`

### Configuration

```json5
{
  plugins: {
    entries: {
      perplexity: {
        enabled: true,
        config: {
          webSearch: {
            apiKey: "pplx-...",
          }
        }
      }
    }
  }
}
```

### Operational Modes

**Native Search API** (default with `pplx-...` key): Returns structured result sets with defined parameters.

**OpenRouter/Sonar Compatibility**: Activates when using OpenRouter credentials or an explicit `baseUrl`/`model` override. Produces "one synthesized answer with citations, not structured result rows."

### Tool Parameters (Native API)

| Parameter | Description |
|-----------|-------------|
| `query` | Search query string |
| `country` | Country code filter (e.g., `"us"`, `"gb"`) |
| `language` | Language filter |
| `freshness` | Date range filter (e.g., `"past_week"`) |
| `domains` | Domain allowlist (max 20 entries) |
| `exclude_domains` | Domain denylist |
| `max_tokens` | Token budget for response |

### Key Constraints

- Domain filter maximum: **20 entries**
- Cannot combine `domains` (allowlist) and `exclude_domains` (denylist) simultaneously
- Results are cached for 15 minutes by default

### Auto-Detection Order

Perplexity participates in the standard API-backed provider priority (after Brave, MiniMax, Gemini, Grok, Kimi, but before Firecrawl, Exa, Tavily). Configure `tools.web.search.provider: "perplexity"` to use it explicitly.

---

## Related Topics
- [web-search-guide.md](web-search-guide.md) — Overview, auto-detection order, quick start
- [tool-tavily.md](tool-tavily.md) — Tavily plugin (dedicated `tavily_search` + `tavily_extract` tools)
- [tool-firecrawl.md](tool-firecrawl.md) — Firecrawl plugin (dedicated `firecrawl_search` + `firecrawl_scrape` tools)
- [web-fetch-tool.md](web-fetch-tool.md) — `web_fetch` for fetching specific URLs
