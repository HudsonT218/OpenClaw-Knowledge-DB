# Web Fetch Tool

**Last Updated**: 2026-04-07 (Session 28)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/web-fetch.md

---

## Overview

The `web_fetch` tool performs HTTP GET requests and converts HTML to readable content **without executing JavaScript**. It is enabled by default and requires no configuration to use.

> "The `web_fetch` tool does a plain HTTP GET and extracts readable content (HTML to markdown or text). It does **not** execute JavaScript."

For JavaScript-heavy or login-protected sites, use the [browser tool](browser-tool.md) instead.

---

## Tool Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `url` | string | required | Target HTTP/HTTPS address |
| `extractMode` | string | `"markdown"` | Output format: `"markdown"` or `"text"` |
| `maxChars` | number | 50,000 | Character limit for truncation |

---

## Processing Pipeline

1. **Fetch** — Sends HTTP GET with Chrome-like headers; blocks private hostnames, validates redirects
2. **Extract** — Applies Readability for main-content isolation from HTML
3. **Fallback** — If Readability fails and Firecrawl is configured, retries with bot-circumvention
4. **Cache** — Results cached for 15 minutes (configurable)

---

## Configuration Options

```json5
{
  tools: {
    webFetch: {
      maxChars: 50000,
      maxResponseBytes: 2000000,
      timeoutSeconds: 30,
      cacheTtlMinutes: 15,
      maxRedirects: 3,
      readability: true,
      provider: "firecrawl"   // optional: use Firecrawl as primary extractor
    }
  }
}
```

| Key | Default | Description |
|-----|---------|-------------|
| `maxChars` | 50,000 | Max output characters |
| `maxResponseBytes` | 2,000,000 | Max response body size |
| `timeoutSeconds` | 30 | Request timeout |
| `cacheTtlMinutes` | 15 | Cache lifetime |
| `maxRedirects` | 3 | Max redirect chain length |
| `readability` | `true` | Enable Readability extraction |
| `provider` | — | Optional: `"firecrawl"` for enhanced extraction |

---

## Safety Constraints

- Private/internal hostnames are blocked
- Response body capped at `maxResponseBytes`
- Redirect chains limited to `maxRedirects`
- Character output clamped to `maxChars`

---

## Firecrawl Integration

When Readability extraction fails, `web_fetch` can automatically fall back to Firecrawl's API for enhanced extraction and bot-circumvention if Firecrawl credentials are configured. See [tool-firecrawl.md](tool-firecrawl.md) for setup.

---

## Web Fetch vs. Browser Tool

| Feature | `web_fetch` | Browser Tool |
|---------|-------------|--------------|
| JavaScript execution | No | Yes |
| Login-protected sites | No | Yes |
| Speed | Fast | Slower |
| Configuration required | None | Headless browser |
| Bot protection bypass | Via Firecrawl fallback | Built-in |
| Best for | Static content, APIs | Dynamic SPAs, auth-gated |

---

## Related Docs

- [tool-firecrawl.md](tool-firecrawl.md) — Firecrawl enhanced scraping
- [browser-tool.md](browser-tool.md) — Full headless browser
- [web-search-guide.md](web-search-guide.md) — Web search providers
