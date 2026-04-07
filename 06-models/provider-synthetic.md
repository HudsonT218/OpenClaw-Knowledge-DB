# Synthetic Provider

**Last Updated**: 2026-04-07 (Session 43 — config format corrected, model catalog updated)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/synthetic.md

---

## Overview

Synthetic exposes Anthropic-compatible endpoints with zero-cost model access. OpenClaw registers it as the `synthetic` provider using the Anthropic Messages API format.

Default model: `synthetic/hf:MiniMaxAI/MiniMax-M2.5`

---

## Setup

```bash
# Set the API key
export SYNTHETIC_API_KEY="sk-..."

# Run onboarding
openclaw onboard --auth-choice synthetic-api-key
```

**Base URL**: `https://api.synthetic.new/anthropic` (OpenClaw appends `/v1` automatically — do not include `/v1` in the base URL)
**API Type**: Anthropic-messages compatible
**Pricing**: All models configured with zero cost (input, output, cache operations)

---

## Configuration

The recommended config uses `env` + `models.providers.synthetic`:

```json5
{
  env: { SYNTHETIC_API_KEY: "sk-..." },
  agents: {
    defaults: {
      model: { primary: "synthetic/hf:MiniMaxAI/MiniMax-M2.5" },
      models: { "synthetic/hf:MiniMaxAI/MiniMax-M2.5": { alias: "MiniMax M2.5" } },
    },
  },
  models: {
    mode: "merge",
    providers: {
      synthetic: {
        baseUrl: "https://api.synthetic.new/anthropic",
        apiKey: "${SYNTHETIC_API_KEY}",
        api: "anthropic-messages",
        models: [
          {
            id: "hf:MiniMaxAI/MiniMax-M2.5",
            name: "MiniMax M2.5",
            reasoning: false,
            input: ["text"],
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
            contextWindow: 192000,
            maxTokens: 65536,
          },
        ],
      },
    },
  },
}
```

Model refs use the format `synthetic/<modelId>` (e.g., `synthetic/hf:MiniMaxAI/MiniMax-M2.5`).

---

## Model Catalog

All models use cost `0` (input, output, cache). Full `hf:...` model IDs shown below.

| Model ID | Context Window | Max Tokens | Reasoning | Input |
|----------|---------------|------------|-----------|-------|
| `hf:MiniMaxAI/MiniMax-M2.5` | 192,000 | 65,536 | No | text |
| `hf:moonshotai/Kimi-K2-Thinking` | 256,000 | 8,192 | Yes | text |
| `hf:moonshotai/Kimi-K2-Instruct-0905` | 256,000 | 8,192 | No | text |
| `hf:moonshotai/Kimi-K2.5` | 256,000 | 8,192 | Yes | text + image |
| `hf:zai-org/GLM-4.5` | 128,000 | 128,000 | No | text |
| `hf:zai-org/GLM-4.6` | 198,000 | 128,000 | No | text |
| `hf:zai-org/GLM-4.7` | 198,000 | 128,000 | No | text |
| `hf:zai-org/GLM-5` | 256,000 | 128,000 | Yes | text + image |
| `hf:deepseek-ai/DeepSeek-V3` | 128,000 | 8,192 | No | text |
| `hf:deepseek-ai/DeepSeek-V3-0324` | 128,000 | 8,192 | No | text |
| `hf:deepseek-ai/DeepSeek-V3.1` | 128,000 | 8,192 | No | text |
| `hf:deepseek-ai/DeepSeek-V3.1-Terminus` | 128,000 | 8,192 | No | text |
| `hf:deepseek-ai/DeepSeek-V3.2` | 159,000 | 8,192 | No | text |
| `hf:deepseek-ai/DeepSeek-R1-0528` | 128,000 | 8,192 | No | text |
| `hf:meta-llama/Llama-3.3-70B-Instruct` | 128,000 | 8,192 | No | text |
| `hf:meta-llama/Llama-4-Maverick-17B-128E-Instruct-FP8` | 524,000 | 8,192 | No | text |
| `hf:openai/gpt-oss-120b` | 128,000 | 8,192 | No | text |
| `hf:Qwen/Qwen3-235B-A22B-Instruct-2507` | 256,000 | 8,192 | No | text |
| `hf:Qwen/Qwen3-235B-A22B-Thinking-2507` | 256,000 | 8,192 | Yes | text |
| `hf:Qwen/Qwen3-Coder-480B-A35B-Instruct` | 256,000 | 8,192 | No | text |
| `hf:Qwen/Qwen3-VL-235B-A22B-Instruct` | 250,000 | 8,192 | No | text + image |

### Notable Models by Category

**Reasoning-capable**: Kimi-K2-Thinking, Kimi-K2.5, GLM-5, DeepSeek-R1-0528, Qwen3-235B-A22B-Thinking-2507

**Multimodal (text + image)**: Kimi-K2.5, GLM-5, Qwen3-VL-235B-A22B-Instruct

**Largest context windows**: Llama-4-Maverick (524K), Kimi-K2.5/GLM-5/Qwen3 models (256K)

---

## Notes

- If you enable a model allowlist (`agents.defaults.models`), add every `synthetic/...` model you plan to use
- Synthetic uses Anthropic-compatible API format — [Model providers](../concepts/model-providers.md) rules apply
- All models are billed at zero cost — useful for development, testing, and budget-conscious deployments
- The large context windows across the catalog make Synthetic well-suited for long-context tasks

---

## Related Docs

- [provider-opencode.md](provider-opencode.md) — OpenCode Zen catalog
- [provider-opencode-go.md](provider-opencode-go.md) — OpenCode Go catalog
- [provider-kilocode.md](provider-kilocode.md) — Kilo unified multi-model gateway
- [providers-reference.md](providers-reference.md) — Full provider reference
