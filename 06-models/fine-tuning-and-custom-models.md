# Fine-Tuning and Custom Models

**Last Updated**: 2026-04-09 (Cycle 20 — corrected LM Studio and vLLM custom provider config format)
**Confidence**: Community-reported (patterns) + Unconfirmed (provider-specific fine-tune integration details)
**Sources**:
- https://docs.openclaw.ai/providers
- https://docs.openclaw.ai/concepts/models
- https://github.com/openclaw/openclaw

## Overview

OpenClaw can route requests to fine-tuned and custom models, both through supported cloud providers and through local inference engines. This page covers how to use fine-tuned models, when to fine-tune versus prompt-engineer, and how to integrate custom models via OpenAI-compatible APIs.

---

## When to Fine-Tune vs. Prompt-Engineer

Before fine-tuning, consider whether prompt engineering (SOUL.md, skills, USER.md) achieves the same goal. Fine-tuning adds operational complexity; prompt engineering in OpenClaw is often sufficient.

| Goal | Approach |
|------|----------|
| Change agent persona/tone | Use `SOUL.md` — no fine-tuning needed |
| Teach domain-specific knowledge | Use skills in `SKILL.md` or `USER.md` context |
| Consistent output format | Specify output format in skill or agent instructions |
| Reduce latency | Use a smaller model (Haiku, Groq) rather than fine-tuning a large one |
| Reduce token usage | Trim skills, compact sessions — not fine-tuning |
| Deep domain specialization | Fine-tuning may help (e.g., medical coding, legal language) |
| Consistent style at scale | Fine-tuning a smaller model may be cost-effective |

**Rule of thumb**: Exhaust prompt engineering before fine-tuning. A well-written `SOUL.md` + skill set typically outperforms a poorly fine-tuned base model.

---

## Using OpenAI Fine-Tuned Models

OpenAI lets you create fine-tuned versions of `gpt-4o-mini` and other models. They appear as custom model IDs in your OpenAI account (e.g., `ft:gpt-4o-mini:org:my-model:abcd1234`).

### Configuration

```json5
{
  agents: {
    list: [
      {
        id: "specialized",
        model: {
          primary: "openai/ft:gpt-4o-mini:your-org:model-name:abc123",
          fallbacks: ["openai/gpt-4o-mini"],   // fall back to base model if fine-tune unavailable
        },
      },
    ],
  },
}
```

### Auth Setup

Fine-tuned models use the same OpenAI API key as base models. Ensure your key has access to the fine-tuned model:

```bash
openclaw auth add openai --profile openai-finetune
# (add API key with fine-tune model access)
```

### Limitations

- Fine-tuned OpenAI models do NOT support vision by default (even if the base model does)
- Check OpenAI's fine-tuning docs for which capabilities are preserved
- Token costs for fine-tuned models are higher than base models

---

## Using Anthropic Fine-Tuned Models (Claude)

> **Status**: Anthropic fine-tuning availability is limited to enterprise tier as of early 2026. Check https://docs.anthropic.com for current availability.

If you have access to a fine-tuned Claude model, the model ID format is typically provided by Anthropic's enterprise support.

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-haiku-4-6:ft:my-organization:model-id",
        fallbacks: ["anthropic/claude-haiku-4-6"],
      },
    },
  },
}
```

---

## Local Fine-Tuned Models via Ollama

This is the most accessible path for custom model integration. You can fine-tune a model locally (or download a community fine-tune from Hugging Face) and run it via Ollama.

### Step 1: Get a Fine-Tuned Model

Option A — Download from Hugging Face via Ollama:
```bash
# Many community fine-tunes are available on Ollama's model library
ollama pull hf.co/TheBloke/Mistral-7B-Instruct-v0.2-GGUF:Q4_K_M

# Or a domain-specific fine-tune
ollama pull codellama:13b-instruct   # code-specialized
ollama pull medllama2:7b             # medical-focused (community)
```

Option B — Fine-tune locally with Unsloth or Axolotl, then convert to GGUF and import into Ollama:
```bash
# After training, convert to GGUF
python convert.py my-fine-tuned-model/ --outtype q4_k_m --outfile my-model.gguf

# Create an Ollama Modelfile
cat > Modelfile << EOF
FROM my-model.gguf
SYSTEM "You are a specialized assistant for..."
PARAMETER temperature 0.7
PARAMETER num_ctx 8192
EOF

# Build and tag in Ollama
ollama create my-custom-model -f Modelfile
```

### Step 2: Configure OpenClaw to Use the Model

```json5
{
  agents: {
    list: [
      {
        id: "specialized",
        model: {
          primary: "ollama/my-custom-model",
          fallbacks: [
            "ollama/llama3.2",             // fallback to base model
            "anthropic/claude-haiku-4-6",  // cloud fallback
          ],
        },
      },
    ],
  },
}
```

### Ollama Performance Tuning for Fine-Tuned Models

```bash
# Keep the fine-tuned model loaded in memory
export OLLAMA_KEEP_ALIVE=24h

# Set number of GPU layers (tune for your VRAM)
export OLLAMA_GPU_LAYERS=35   # adjust based on model size

# For Apple Silicon (unified memory)
export OLLAMA_FLASH_ATTENTION=1

# Verify model is loaded
ollama ps
```

---

## Custom OpenAI-Compatible API Endpoints

Many local and cloud services expose an OpenAI-compatible API. OpenClaw can route to any of them via the `openai` provider with a custom base URL.

### LM Studio (Local)

LM Studio hosts any GGUF model with an OpenAI-compatible server:

```bash
# Start LM Studio server (do this in LM Studio UI or CLI)
lms server start --port 1234

# Verify it's running
curl http://localhost:1234/v1/models
```

Configure in OpenClaw:
```json5
{
  models: {
    providers: {
      lmstudio: {
        baseUrl: "http://127.0.0.1:1234/v1",
        apiKey: "lm-studio",           // LM Studio accepts any non-empty string
        api: "openai-completions",     // LM Studio uses completions API, not responses
        models: [
          {
            id: "my-fine-tuned-model",  // must match exactly what LM Studio reports
            name: "My Fine-Tuned Model (LM Studio)",
            contextWindow: 32768,
            maxTokens: 4096,
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
          },
        ],
      },
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "lmstudio/my-fine-tuned-model",
        fallbacks: ["anthropic/claude-haiku-4-6"],
      },
    },
  },
}
```

> **Config note**: LM Studio is not a built-in provider — use the `models.providers.<name>` custom provider framework. The `api: "openai-completions"` field is required (not `type: "openai_compatible"`). The provider key must be camelCase with no underscores (`lmstudio`, not `lm_studio`). See [provider-deepdives.md](provider-deepdives.md) for the full LM Studio config reference.

### vLLM (Self-Hosted)

vLLM is a high-performance inference server for large models:

```bash
# Start vLLM with a Hugging Face model
python -m vllm.entrypoints.openai.api_server \
  --model mistralai/Mistral-7B-Instruct-v0.2 \
  --port 8000
```

```json5
{
  models: {
    providers: {
      vllm: {
        baseUrl: "http://localhost:8000/v1",
        apiKey: "optional-key",        // omit if your vLLM server has no auth
        api: "openai-completions",     // use openai-completions for vLLM compatibility
        models: [
          {
            id: "mistralai/Mistral-7B-Instruct-v0.2",
            name: "Mistral 7B (vLLM)",
            contextWindow: 32768,
            maxTokens: 8192,
            cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
          },
        ],
      },
    },
  },
  agents: {
    defaults: {
      model: {
        primary: "vllm/mistralai/Mistral-7B-Instruct-v0.2",
        fallbacks: ["anthropic/claude-sonnet-4-6"],
      },
    },
  },
}
```

> **Config note**: vLLM is configured via `models.providers` (same as LM Studio). The `api: "openai-completions"` field specifies the API format. The provider key (`vllm`) in `models.providers` is user-defined — it becomes the prefix in model IDs (e.g., `vllm/<model-id>`).

### Together AI (Cloud GPU Inference)

Together AI provides fine-tuning and inference of community and custom models:

```json5
{
  auth: {
    profiles: [
      {
        id: "together",
        provider: "together",
        type: "api_key",
        apiKey: "${env:TOGETHER_API_KEY}",
      },
    ],
  },
  agents: {
    defaults: {
      model: {
        primary: "together/meta-llama/Llama-3-70b-chat-hf",
        fallbacks: ["anthropic/claude-sonnet-4-6"],
      },
    },
  },
}
```

### Fireworks AI (Fast Inference)

Fireworks AI specializes in fast inference for open-source models:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "fireworks/accounts/fireworks/models/llama-v3p1-70b-instruct",
        fallbacks: ["groq/llama-3.3-70b-versatile"],
      },
    },
  },
}
```

---

## Specialty Model Configurations

OpenClaw supports different models for different media types. Use fine-tuned or specialized models for specific content types:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",      // general text
      },
      imageModel: {
        primary: "anthropic/claude-sonnet-4-6",       // vision tasks
      },
      pdfModel: {
        primary: "google/gemini-2.5-pro",             // long-context PDFs
      },
      imageGenerationModel: {
        primary: "fal/flux-1.1-pro",                  // image generation
      },
      musicGenerationModel: {
        primary: "google/lyria-2",                    // music
      },
      videoGenerationModel: {
        primary: "runway/gen-4",                      // video
      },
      speechToTextModel: {
        primary: "openai/whisper-large-v3",           // STT
      },
      textToSpeechModel: {
        primary: "openai/tts-1-hd",                   // TTS
      },
    },
  },
}
```

---

## Testing Custom Models

After configuring a custom model, always test it:

```bash
# Test the model directly
openclaw models test lmstudio/my-model
openclaw models test ollama/my-custom-model

# Check the model is recognized and auth is valid
openclaw models status

# Send a test message through the full pipeline
openclaw agent send --agent specialized "Hello, can you confirm you are the specialized model?"
```

---

## Model Performance Comparison Workflow

When evaluating a fine-tuned model against the base model:

```bash
# Test with the same prompt on both models
openclaw agent send --agent base-agent "Test prompt: Summarize the key concepts in quantum entanglement in 3 bullet points"
openclaw agent send --agent fine-tuned-agent "Test prompt: Summarize the key concepts in quantum entanglement in 3 bullet points"

# Compare latency
openclaw models test openai/gpt-4o-mini
openclaw models test openai/ft:gpt-4o-mini:org:model:id

# Check token usage difference
/status   # in chat -- shows token counts
```

---

## Related Topics

- [model-comparison.md](model-comparison.md) — Provider and model comparison
- [local-vs-cloud.md](local-vs-cloud.md) — Local vs cloud tradeoffs
- [providers-reference.md](providers-reference.md) — All providers with config details
- [../05-memory-optimization/ram-management.md](../05-memory-optimization/ram-management.md) — RAM for local models
- [../03-optimal-setups/performance-tuning.md](../03-optimal-setups/performance-tuning.md) — Performance optimization
