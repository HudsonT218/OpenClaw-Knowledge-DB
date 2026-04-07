# vLLM Provider

**Last Updated**: 2026-04-07 (Session 21)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/vllm.md (2026-04-07)

---

## Overview

**vLLM** is a high-performance local LLM inference engine that exposes an OpenAI-compatible HTTP API. OpenClaw connects to it using the `openai-completions` API with the `vllm` provider identifier. Supports both auto-discovery and manual model configuration.

---

## Authentication

```bash
# Any value works if your server doesn't enforce auth
export VLLM_API_KEY="vllm-local"
```

If your vLLM server requires authentication, set the real key here.

### Manual Config

```json5
{
  env: { VLLM_API_KEY: "vllm-local" },
  agents: {
    defaults: {
      model: { primary: "vllm/your-model-id" },
    },
  },
}
```

---

## Setup

1. **Launch vLLM** with OpenAI-compatible endpoints (typically `http://127.0.0.1:8000/v1`):

```bash
python -m vllm.entrypoints.openai.api_server \
  --model meta-llama/Llama-3-8B-Instruct \
  --port 8000
```

2. **Set the API key** environment variable (any value for unauthenticated servers).

3. **Reference the model** using the `vllm/<model-id>` format.

---

## Auto-Discovery

When `VLLM_API_KEY` is set without an explicit `models.providers.vllm` entry, OpenClaw automatically queries `/v1/models` and converts returned model IDs into usable entries.

```bash
# After setting VLLM_API_KEY, run:
openclaw models scan
```

---

## Manual (Explicit) Configuration

Use explicit config for:
- Non-standard host/port
- Pinning context window and token limits
- Real API keys on protected servers

```json5
{
  models: {
    providers: {
      vllm: {
        baseUrl: "http://192.168.1.50:8000/v1",
        apiKey: "your-real-key",
        models: {
          "my-llama": {
            contextWindow: 131072,
            maxTokens: 4096,
          },
        },
      },
    },
  },
}
```

---

## Limitations

vLLM operates as a proxy-style backend, not native OpenAI. These features are **not available**:

- `service_tier` parameter
- Responses API `store` flag
- Prompt-cache hints
- Reasoning payload injection
- OpenClaw attribution headers on custom base URLs

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| Connection refused | Verify vLLM is running: `curl http://127.0.0.1:8000/v1/models` |
| Model not found | Check model ID matches exactly. Run auto-discovery with `openclaw models scan`. |
| Tool calling broken | Ensure your model and vLLM version support function calling. |
| High memory usage | Use vLLM's `--gpu-memory-utilization` and `--max-model-len` flags. |
