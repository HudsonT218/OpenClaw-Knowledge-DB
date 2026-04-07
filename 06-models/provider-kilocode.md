# Kilo Gateway

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/kilocode.md (primary — scraped directly)

## Overview

Kilo Gateway provides a **unified API** that routes requests to many models behind a single endpoint and API key. It is OpenAI-compatible, so most OpenAI SDKs work by switching the base URL.

- **Website**: https://app.kilo.ai
- **Base URL**: `https://api.kilo.ai/api/gateway/`
- **Provider ID**: `kilocode`

---

## Getting an API Key

1. Go to [app.kilo.ai](https://app.kilo.ai)
2. Sign in or create an account
3. Navigate to API Keys and generate a new key

---

## CLI Setup

```bash
openclaw onboard --auth-choice kilocode-api-key
```

Or set the environment variable:

```bash
export KILOCODE_API_KEY="<your-kilocode-api-key>"
```

---

## Config Snippet

```json5
{
  env: { KILOCODE_API_KEY: "<your-kilocode-api-key>" },
  agents: {
    defaults: {
      model: { primary: "kilocode/kilo/auto" },
    },
  },
}
```

---

## Default Model

The default model is `kilocode/kilo/auto`, a provider-owned smart-routing model managed by Kilo Gateway. OpenClaw treats `kilocode/kilo/auto` as the stable default ref.

The bundled fallback catalog always includes `kilocode/kilo/auto` with:
- `input: ["text", "image"]`
- `reasoning: true`
- `contextWindow: 1000000`
- `maxTokens: 128000`

---

## Available Models

OpenClaw dynamically discovers available models from the Kilo Gateway at startup. Use `/models kilocode` to see the full list of models available with your account.

Any model available on the gateway can be used with the `kilocode/` prefix:

```
kilocode/kilo/auto              (default - smart routing)
kilocode/anthropic/claude-sonnet-4
kilocode/openai/gpt-5.4
kilocode/google/gemini-3-pro-preview
...and many more
```

At startup, OpenClaw tries `GET https://api.kilo.ai/api/gateway/models` and merges discovered models ahead of the static fallback catalog.

---

## Notes

- Model refs are `kilocode/<model-id>` (e.g., `kilocode/anthropic/claude-sonnet-4`)
- Kilo Gateway is documented in source as OpenRouter-compatible (stays on proxy-style OpenAI-compatible path)
- Gemini-backed Kilo refs stay on the proxy-Gemini path (no native Gemini replay validation)
- Kilo's shared stream wrapper adds the provider app header and normalizes proxy reasoning payloads
- `kilocode/kilo/auto` and other proxy-reasoning-unsupported hints skip reasoning injection
- Kilo Gateway uses a Bearer token with your API key under the hood

---

## Related

- [providers-reference.md](providers-reference.md) — All providers overview
- [model-routing.md](model-routing.md) — Model routing and failover
