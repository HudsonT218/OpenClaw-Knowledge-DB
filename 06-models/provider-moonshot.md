# Moonshot AI (Kimi) Provider

**Last Updated**: 2026-04-07 (Session 48 — corrected Kimi web search config path; added config aliases)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/moonshot.md (2026-04-07)

---

## Overview

**Moonshot AI** develops the **Kimi** model family. OpenClaw includes two separate providers:

- `moonshot` — Kimi K2 models via the main Moonshot API
- `kimi` — Kimi Coding models via the Kimi Code API

**These are separate providers.** Keys are not interchangeable, endpoints differ, and model reference prefixes differ.

---

## Authentication

### Moonshot (Main API)

```bash
# International endpoint
openclaw onboard --auth-choice moonshot-api-key

# China endpoint
openclaw onboard --auth-choice moonshot-api-key-cn
```

### Kimi Coding

```bash
openclaw onboard --auth-choice kimi-code-api-key
```

---

## Models

### Moonshot (`moonshot/` prefix)

| Model Ref | Context | Input Types | Notes |
|-----------|---------|-------------|-------|
| `moonshot/kimi-k2.5` | 262,144 | text + image | Multimodal |
| `moonshot/kimi-k2-thinking` | 262,144 | text | Reasoning model |
| `moonshot/kimi-k2-thinking-turbo` | 262,144 | text | Faster reasoning |
| `moonshot/kimi-k2-turbo` | 256,000 | text | Standard (16K max output) |

### Kimi Coding (`kimi/` prefix)

Specialized for code generation tasks. Separate API key required.

```json5
{
  agents: {
    defaults: {
      model: { primary: "kimi/kimi-code" },
    },
  },
}
```

---

## Key Features

### Native Thinking Mode

Moonshot supports binary thinking settings (`enabled`/`disabled`) per model. The `/think` directive maps automatically — any non-off thinking level activates native reasoning.

```json5
{
  agents: {
    defaults: {
      thinkingLevel: "high",
    },
  },
}
```

### Web Search (Kimi)

Kimi web search uses the Moonshot plugin. Configure via wizard:

```bash
openclaw configure --section web
# Choose "Kimi" in the web-search section
```

Or set manually:

```json5
{
  plugins: {
    entries: {
      moonshot: {
        config: {
          webSearch: {
            apiKey: "sk-...",
            baseUrl: "https://api.moonshot.ai/v1",  // optional; defaults to configured model baseUrl
            model: "kimi-k2.5",                      // optional
          },
        },
      },
    },
  },
  tools: {
    web: {
      search: { provider: "kimi" },
    },
  },
}
```

**China API note:** If you use the China API host for chat, OpenClaw reuses that host for Kimi web search when `webSearch.baseUrl` is omitted. This prevents keys from `platform.moonshot.cn` from accidentally hitting the international endpoint (HTTP 401).

---

## Configuration Examples

```json5
// Main Moonshot API
{
  env: { MOONSHOT_API_KEY: "..." },
  agents: { defaults: { model: { primary: "moonshot/kimi-k2.5" } } },
}

// Kimi Coding
{
  env: { KIMI_API_KEY: "..." },
  agents: { defaults: { model: { primary: "kimi/kimi-code" } } },
}
```

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| 401 on moonshot/ model | Check `MOONSHOT_API_KEY`. International vs CN endpoint mismatch? |
| 401 on kimi/ model | Check `KIMI_API_KEY`. Kimi Code uses a different key. |
| China endpoint timeouts | Use `--auth-choice moonshot-api-key-cn` for China region. |
| Web search not working | Kimi web search requires a separate API key configuration. |
