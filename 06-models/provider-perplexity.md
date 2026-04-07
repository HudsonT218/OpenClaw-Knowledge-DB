# Perplexity Web Search Provider

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/perplexity-provider.md (2026-04-07)

---

## Overview

The Perplexity plugin enables web search via either the **Perplexity Search API** (native) or **Perplexity Sonar via OpenRouter**. The transport is auto-selected based on API key prefix.

> **Note:** This is the web search provider, not a chat-model provider. Perplexity Sonar models are accessed via OpenRouter for LLM inference.

---

## Provider Details

| Field | Value |
|-------|-------|
| Plugin ID | `perplexity` |
| Capability | Web search |
| Auth env var (native) | `PERPLEXITY_API_KEY` (`pplx-...` prefix) |
| Auth env var (OpenRouter) | `OPENROUTER_API_KEY` (`sk-or-...` prefix) |
| Config path | `plugins.entries.perplexity.config.webSearch.apiKey` |

---

## CLI Setup

```bash
# Interactive
openclaw configure --section web

# Direct set
openclaw config set \
  plugins.entries.perplexity.config.webSearch.apiKey "pplx-xxxxxxxxxxxx"
```

---

## Transport Auto-Selection

| API Key Prefix | Route | Features |
|----------------|-------|----------|
| `pplx-` | Native Perplexity Search API | Structured results, domain/language/date filters |
| `sk-or-` | OpenRouter (Sonar) | AI-synthesized answers with citations |

---

## Native API Filters

When using the native Perplexity API (`pplx-` key), the following filters are available:

| Filter | Options |
|--------|---------|
| Country | ISO country code |
| Language | ISO 639-1 language code |
| Date range | `day`, `week`, `month`, `year` |
| Domain allowlist | Up to 20 domains |
| Domain denylist | Up to 20 domains |
| Token budget | `max_tokens`, `max_tokens_per_page` |

---

## Config Snippet

```json5
{
  plugins: {
    entries: {
      perplexity: {
        config: {
          webSearch: {
            apiKey: "pplx-xxxxxxxxxxxx",
          },
        },
      },
    },
  },
}
```

---

## Daemon Environment

For gateway-as-daemon setups, expose the key via `~/.openclaw/.env`:

```bash
echo 'PERPLEXITY_API_KEY=pplx-...' >> ~/.openclaw/.env
```

---

## Notes

- Perplexity appears in the web search provider list alongside Brave, Exa, DuckDuckGo, Tavily, etc.
- The CLI onboarding wizard (`openclaw onboard`) lists Perplexity as a web search option.
- To use Perplexity Sonar as a chat model, configure it through the OpenRouter provider.

---

## See Also

- [Web Search Guide](../03-optimal-setups/web-search-guide.md)
- [OpenRouter Provider](provider-openrouter.md)
- [Providers Reference](providers-reference.md)
