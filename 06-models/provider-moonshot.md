# Moonshot AI (Kimi) Provider

**Last Updated**: 2026-04-07 (Session 21)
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
      model: { primary: "kimi/kimi-code-latest" },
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

Kimi web search requires separate configuration with its own API credentials:

```json5
{
  tools: {
    webSearch: {
      providers: {
        kimi: {
          apiKey: "your-kimi-search-key",
        },
      },
    },
  },
}
```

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
  agents: { defaults: { model: { primary: "kimi/kimi-code-latest" } } },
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
