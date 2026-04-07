# SGLang Provider

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/sglang.md (2026-04-07)

---

## Overview

SGLang is a high-performance LLM serving framework. OpenClaw connects to SGLang via the `openai-completions` protocol at its `/v1` endpoint. Model discovery is automatic when the API key is configured.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefix | `sglang` |
| Auth env var | `SGLANG_API_KEY` |
| API style | OpenAI-compatible (`/v1`) |
| Default port | `30000` |
| Discovery | Auto (queries `/v1/models`) |

---

## Quick Setup

### 1. Start SGLang

```bash
python -m sglang.launch_server \
  --model-path meta-llama/Meta-Llama-3.1-8B-Instruct \
  --port 30000
```

### 2. Configure OpenClaw

```bash
export SGLANG_API_KEY="any-value"  # Required even for unauthenticated servers
openclaw onboard --auth-choice sglang
```

Or set a model directly:

```bash
openclaw models set sglang/meta-llama/Meta-Llama-3.1-8B-Instruct
```

---

## Config Snippet

Auto-discovery (server on default port):

```json5
{
  env: { SGLANG_API_KEY: "local" },
  agents: {
    defaults: {
      model: { primary: "sglang/meta-llama/Meta-Llama-3.1-8B-Instruct" },
    },
  },
}
```

Manual configuration (custom port or host):

```json5
{
  env: { SGLANG_API_KEY: "local" },
  models: {
    providers: {
      sglang: {
        baseUrl: "http://192.168.1.100:30000/v1",
        apiKey: "local",
        models: [
          {
            id: "sglang/my-custom-model",
            contextWindow: 128000,
            maxTokens: 8192,
            inputCostPer1M: 0,
            outputCostPer1M: 0,
          },
        ],
      },
    },
  },
}
```

---

## Auto-Discovery vs Manual Config

Use **auto-discovery** when:
- SGLang runs at `http://127.0.0.1:30000/v1` (default)
- Model context window matches the default

Use **manual config** when:
- Server runs on non-default host or port
- Custom context window or token limits are needed
- Authentication credentials are required

---

## Limitations

SGLang is treated as a proxy-style OpenAI-compatible backend. These native OpenAI features are **not** forwarded:

- `service_tier` routing
- Response storage (`store: true`)
- Prompt cache functionality
- Responses API

---

## Troubleshooting

```bash
# Test server connectivity
curl http://127.0.0.1:30000/v1/models \
  -H "Authorization: Bearer $SGLANG_API_KEY"

# Check if OpenClaw sees the models
openclaw models list --provider sglang
```

---

## See Also

- [vLLM Provider](provider-vllm.md) — similar local inference provider
- [Ollama Provider](provider-ollama.md)
- [Providers Reference](providers-reference.md)
