# Hugging Face Provider

[Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers) offer OpenAI-compatible chat completions through a single router API. One token gives access to many models (DeepSeek, Llama, Qwen, and more).

> **Scope:** OpenClaw uses the OpenAI-compatible chat completions endpoint only. For text-to-image, embeddings, or speech, use the HF inference clients directly.

## Provider details

| Field | Value |
|-------|-------|
| Provider prefix | `huggingface` |
| Auth env var | `HUGGINGFACE_HUB_TOKEN` or `HF_TOKEN` |
| Token type | Fine-grained with **Make calls to Inference Providers** permission |
| API style | OpenAI-compatible |
| Base URL | `https://router.huggingface.co/v1` |

## Quick start

1. Create a fine-grained token at [Hugging Face → Settings → Tokens](https://huggingface.co/settings/tokens/new) with the **Make calls to Inference Providers** permission.
2. Run onboarding with the Hugging Face auth choice:

```bash
openclaw onboard --auth-choice huggingface-api-key
```

During interactive setup, after entering your token, a **Default Hugging Face model** dropdown is populated from the live Inference API. Your selection is saved as the default model.

## Non-interactive setup

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice huggingface-api-key \
  --huggingface-api-key "$HF_TOKEN"
```

Default model set: `huggingface/deepseek-ai/DeepSeek-R1`

## Environment note

If the Gateway runs as a daemon (launchd/systemd), ensure `HUGGINGFACE_HUB_TOKEN` or `HF_TOKEN` is available to that process (e.g. via `~/.openclaw/.env` or `env.shellEnv`).

## Model discovery

At startup (and during interactive onboarding), OpenClaw calls:

```
GET https://router.huggingface.co/v1/models
Authorization: Bearer $HUGGINGFACE_HUB_TOKEN
```

The response is merged with the built-in catalog to hydrate metadata (context window, cost). If the request fails or no key is set, only the built-in catalog is used.

## Model IDs and policy suffixes

Model refs use Hub-style IDs with `huggingface/` prefix: `huggingface/<org>/<model>`

Two built-in policy suffixes are supported:
- **`:fastest`** — highest throughput variant
- **`:cheapest`** — lowest cost per output token

You can also configure your default provider order at [HF Inference Provider settings](https://hf.co/settings/inference-providers) (no suffix = use that order).

## Example catalog

| Model | Model ref |
|-------|-----------|
| DeepSeek R1 | `huggingface/deepseek-ai/DeepSeek-R1` |
| DeepSeek V3.2 | `huggingface/deepseek-ai/DeepSeek-V3.2` |
| Qwen3 8B | `huggingface/Qwen/Qwen3-8B` |
| Qwen3 32B | `huggingface/Qwen/Qwen3-32B` |
| Qwen2.5 7B Instruct | `huggingface/Qwen/Qwen2.5-7B-Instruct` |
| Llama 3.3 70B Instruct | `huggingface/meta-llama/Llama-3.3-70B-Instruct` |
| Llama 3.1 8B Instruct | `huggingface/meta-llama/Llama-3.1-8B-Instruct` |
| GPT-OSS 120B | `huggingface/openai/gpt-oss-120b` |
| GLM 4.7 | `huggingface/zai-org/GLM-4.7` |
| Kimi K2.5 | `huggingface/moonshotai/Kimi-K2.5` |

Full list via: `GET https://router.huggingface.co/v1/models`

## Config examples

### Primary DeepSeek R1 with Qwen fallback

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "huggingface/deepseek-ai/DeepSeek-R1",
        fallbacks: ["huggingface/Qwen/Qwen3-8B"],
      },
      models: {
        "huggingface/deepseek-ai/DeepSeek-R1": { alias: "DeepSeek R1" },
        "huggingface/Qwen/Qwen3-8B": { alias: "Qwen3 8B" },
      },
    },
  },
}
```

### Qwen with policy suffix variants

```json5
{
  agents: {
    defaults: {
      model: { primary: "huggingface/Qwen/Qwen3-8B" },
      models: {
        "huggingface/Qwen/Qwen3-8B": { alias: "Qwen3 8B" },
        "huggingface/Qwen/Qwen3-8B:cheapest": { alias: "Qwen3 8B (cheapest)" },
        "huggingface/Qwen/Qwen3-8B:fastest": { alias: "Qwen3 8B (fastest)" },
      },
    },
  },
}
```

### Multi-model with aliases

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "huggingface/deepseek-ai/DeepSeek-V3.2",
        fallbacks: [
          "huggingface/meta-llama/Llama-3.3-70B-Instruct",
          "huggingface/openai/gpt-oss-120b",
        ],
      },
      models: {
        "huggingface/deepseek-ai/DeepSeek-V3.2": { alias: "DeepSeek V3.2" },
        "huggingface/meta-llama/Llama-3.3-70B-Instruct": { alias: "Llama 3.3 70B" },
        "huggingface/openai/gpt-oss-120b": { alias: "GPT-OSS 120B" },
      },
    },
  },
}
```

## Custom display names

Override model display names for CLI and UI:

```json5
{
  agents: {
    defaults: {
      models: {
        "huggingface/deepseek-ai/DeepSeek-R1": { alias: "DeepSeek R1 (fast)" },
        "huggingface/deepseek-ai/DeepSeek-R1:cheapest": { alias: "DeepSeek R1 (cheap)" },
      },
    },
  },
}
```

## See also

- [Providers reference](providers-reference.md)
- [Model routing](model-routing.md)
- [Provider authentication](provider-authentication.md)
