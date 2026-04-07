# LiteLLM Provider

**Last Updated**: 2026-04-07 (Session 21)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/litellm.md (2026-04-07)

---

## Overview

**LiteLLM** is an open-source gateway providing unified API access to 100+ model providers. When integrated with OpenClaw, it enables centralized management, consolidated cost tracking, and automatic failover across backends (Claude, GPT-4, Gemini, Bedrock, and more).

---

## Authentication

```bash
# Interactive
openclaw onboard --auth-choice litellm-api-key

# Manual
export LITELLM_API_KEY="..."
```

### Manual Config

```json5
{
  env: { LITELLM_API_KEY: "sk-..." },
  agents: {
    defaults: {
      model: { primary: "litellm/claude-opus-4-6" },
    },
  },
}
```

---

## Setup

1. Install and launch LiteLLM proxy on port 4000:

```bash
pip install litellm
litellm --model anthropic/claude-opus-4-6 --port 4000
```

2. Set `LITELLM_API_KEY` in your environment.

3. Reference models via `litellm/<model-id>`.

---

## Key Benefits

| Benefit | Description |
|---------|-------------|
| Consolidated cost tracking | Monitor spend across all model backends in one place |
| Provider switching | Swap between Claude, GPT-4, Gemini, Bedrock without config changes |
| Spend-limited keys | Issue API keys with budget caps for controlled access |
| Full request/response logging | Complete audit trail |
| Automatic failover | Route to fallback providers on failure |

---

## Model Configuration

Define multiple models from different backends through a single LiteLLM instance:

```json5
{
  models: {
    providers: {
      litellm: {
        baseUrl: "http://localhost:4000/v1",
        apiKey: "sk-...",
        models: {
          "claude-opus": {
            contextWindow: 200000,
            maxTokens: 8192,
            reasoning: true,
          },
          "gpt-5": {
            contextWindow: 128000,
            maxTokens: 16384,
          },
        },
      },
    },
  },
}
```

---

## Limitations

- **Native OpenAI-only request shaping does not apply** through LiteLLM — prompt caching hints and specialized payload formatting are unavailable.
- OpenClaw attribution headers are not injected through the LiteLLM proxy.
- LiteLLM must be running and accessible from the OpenClaw gateway.

---

## Budget Tracking

Monitor usage and spending via LiteLLM's API:

```bash
# View usage via LiteLLM API
curl http://localhost:4000/spend/keys -H "Authorization: Bearer $LITELLM_API_KEY"
```

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| Connection refused | Ensure LiteLLM proxy is running: `curl http://localhost:4000/health` |
| 401 | Check `LITELLM_API_KEY` matches the key configured in LiteLLM. |
| Model not found | Add model to your LiteLLM proxy configuration. |
| Provider errors | Check LiteLLM logs — it surfaces the upstream provider error. |
