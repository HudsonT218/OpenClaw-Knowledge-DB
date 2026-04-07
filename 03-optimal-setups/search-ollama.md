# Ollama Web Search

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/ollama-search.md

## Overview

OpenClaw supports **Ollama Web Search** as a bundled `web_search` provider. It uses Ollama's experimental web-search API and returns structured results with titles, URLs, and snippets.

Unlike the Ollama model provider, no API key is required by default. Prerequisites:
- An Ollama host reachable from OpenClaw
- `ollama signin`

---

## Setup

1. **Start Ollama** — Make sure Ollama is installed and running
2. **Sign in**:
   ```bash
   ollama signin
   ```
3. **Choose Ollama Web Search**:
   ```bash
   openclaw configure --section web
   # Select "Ollama Web Search" as the provider
   ```

If you already use Ollama for models, Ollama Web Search reuses the same configured host.

---

## Configuration

```json
{
  "tools": {
    "web": {
      "search": {
        "provider": "ollama"
      }
    }
  }
}
```

Optional Ollama host override:

```json
{
  "models": {
    "providers": {
      "ollama": {
        "baseUrl": "http://ollama-host:11434"
      }
    }
  }
}
```

If no explicit Ollama base URL is set, OpenClaw uses `http://127.0.0.1:11434`.

If your Ollama host expects bearer auth, OpenClaw reuses `models.providers.ollama.apiKey` for web-search requests too.

---

## Notes

- No web-search-specific API key field required
- If the Ollama host is auth-protected, OpenClaw reuses the normal Ollama provider API key when present
- OpenClaw warns during setup if Ollama is unreachable or not signed in, but does not block selection
- Runtime auto-detect can fall back to Ollama Web Search when no higher-priority credentialed provider is configured
- Uses Ollama's experimental `/api/experimental/web_search` endpoint

---

## Related Docs

- [Web Search Guide](web-search-guide.md) — all providers and auto-detection
- [Ollama Provider](../06-models/provider-ollama.md) — Ollama model setup and cloud/local modes
- [SearXNG Search](search-searxng.md) — self-hosted key-free alternative
