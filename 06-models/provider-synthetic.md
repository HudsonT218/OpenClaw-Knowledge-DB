# Synthetic Provider

**Last Updated**: 2026-04-07 (Session 28)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/synthetic.md

---

## Overview

Synthetic is a provider that exposes Anthropic-compatible API endpoints with zero-cost model access. OpenClaw registers it as the `synthetic` provider and uses the Anthropic Messages API format for communication.

Default model: `synthetic/hf:MiniMaxAI/MiniMax-M2.5`

---

## Setup

```bash
export SYNTHETIC_API_KEY="your-key"
openclaw onboard --auth-choice synthetic
```

**Base URL**: `https://api.synthetic.new/anthropic` (OpenClaw automatically appends `/v1`)
**API Type**: Anthropic-messages compatible
**Pricing**: All models configured with zero cost (input, output, cache operations)

---

## Configuration

```json5
{
  auth: {
    profiles: [
      {
        provider: "synthetic",
        type: "api_key",
        key: "${SYNTHETIC_API_KEY}"
      }
    ]
  },
  agents: {
    defaults: {
      model: {
        primary: "synthetic/hf:MiniMaxAI/MiniMax-M2.5"
      }
    }
  }
}
```

---

## Model Catalog (21 Models)

### Reasoning-Enabled

| Model | Context | Notes |
|-------|---------|-------|
| `synthetic/kimi-k2-thinking` | 256K | Kimi K2 with reasoning |
| `synthetic/glm-5` | 256K | GLM-5 with reasoning + multimodal |
| `synthetic/qwen3-235b-a22b-thinking` | 256K | Qwen3 235B with reasoning |

### Multimodal (Text + Image)

| Model | Context | Notes |
|-------|---------|-------|
| `synthetic/kimi-k2.5` | 256K | Multimodal |
| `synthetic/qwen3-vl-235b-a22b-instruct` | 256K | Vision + language |
| `synthetic/glm-5` | 256K | Vision + language |

### Largest Context Windows

| Model | Context | Provider |
|-------|---------|----------|
| `synthetic/hf:meta-llama/Llama-4-Maverick` | 524K | Meta |
| `synthetic/kimi-k2.5` | 256K | Moonshot |
| `synthetic/qwen3-235b-a22b` | 256K | Alibaba |
| `synthetic/glm-5` | 256K | Z.AI |

### Other Notable Models

| Model | Context | Provider |
|-------|---------|----------|
| `synthetic/hf:deepseek-ai/DeepSeek-R1-0528` | 128K | DeepSeek |
| `synthetic/hf:meta-llama/Llama-4-Scout` | 128K | Meta |
| `synthetic/hf:Qwen/Qwen3-30B-A3B` | 128K | Alibaba |
| `synthetic/hf:MiniMaxAI/MiniMax-M2.5` | 128K | MiniMax (default) |

---

## Notes

- When using model allowlists (`agents.defaults.model.allowlist`), you must explicitly include each `synthetic/...` model intended for use
- Synthetic uses Anthropic-compatible API format, so provider rules from model-providers docs apply
- All models are billed at zero cost — useful for development and testing
- Context windows are large across all models, making Synthetic suitable for long-context tasks

---

## Related Docs

- [provider-opencode.md](provider-opencode.md) — OpenCode Zen catalog
- [provider-opencode-go.md](provider-opencode-go.md) — OpenCode Go catalog
- [provider-kilocode.md](provider-kilocode.md) — Kilo unified multi-model gateway
- [providers-reference.md](providers-reference.md) — Full provider reference
