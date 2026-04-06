# Local vs Cloud Models

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/providers/ollama
- https://docs.openclaw.ai/providers/vllm
- https://docs.openclaw.ai/providers
- https://github.com/memovai/mimiclaw (MimiClaw — run OpenClaw on $5 chip)

## Overview

OpenClaw supports both cloud-hosted models (Anthropic, OpenAI, etc.) and fully local models (Ollama, vLLM, SGLang). You can mix them in a hybrid setup with cloud as fallback.

## Comparison

| Factor | Cloud (Anthropic/OpenAI) | Local (Ollama/vLLM) |
|--------|--------------------------|---------------------|
| Quality | Best-in-class | Good, depends on hardware |
| Privacy | Data sent to provider | 100% private |
| Cost | Pay per token | Free (hardware cost only) |
| Setup | API key only | Requires local install |
| Latency | Network-dependent | Very fast on good hardware |
| Context window | Large (up to 1M) | Limited by VRAM |
| Always available | Depends on internet | Offline-capable |
| Prompt injection risk | Best defense with top models | Higher risk with weaker models |

## When to Use Cloud

- Complex agentic tasks requiring best-in-class reasoning
- Long document processing (1M context window)
- Production/always-on personal assistant
- When you need the strongest available model for security

## When to Use Local

- Privacy-sensitive data (medical, legal, financial)
- Air-gapped environments
- Development/testing without API costs
- Cost optimization for high-volume tasks

## Hybrid Setup (Recommended for Most Users)

Use a local model as primary with cloud as fallback:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "ollama/llama3.2",
        fallbacks: [
          "anthropic/claude-sonnet-4-6",  // cloud fallback when local fails
        ],
      },
    },
  },
}
```

Or cloud primary with local as cost-optimization fallback:
```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: [
          "openai/gpt-5.4",
          "ollama/llama3.2",   // free local last resort
        ],
      },
    },
  },
}
```

## Setting Up Ollama

```bash
# Install Ollama
curl -fsSL https://ollama.ai/install.sh | sh

# Pull a model
ollama pull llama3.2
ollama pull mistral
ollama pull codellama

# Verify it's running
ollama list
```

Configure in OpenClaw:
```json5
{
  agents: {
    defaults: {
      model: { primary: "ollama/llama3.2" },
    },
  },
}
```

## Running OpenClaw on Minimal Hardware

Community project: **MimiClaw** by memovai
- Run OpenClaw on a $5 chip
- No OS (Linux only), no Node.js, no Mac mini needed
- Written in C for minimal resource usage
- GitHub: https://github.com/memovai/mimiclaw (5.1k stars)

## vLLM Setup (High-Throughput Local)

For production-grade local inference:
```bash
pip install vllm
vllm serve meta-llama/Llama-3.2-8B-Instruct
```

Configure:
```json5
{
  providers: {
    vllm: {
      baseUrl: "http://localhost:8000/v1",
    },
  },
  agents: {
    defaults: {
      model: { primary: "vllm/meta-llama/Llama-3.2-8B-Instruct" },
    },
  },
}
```

## Hardware Recommendations for Local Models

| Model Size | Min RAM | Recommended GPU VRAM | Example Models |
|-----------|---------|---------------------|---------------|
| 7B-8B | 8 GB RAM (CPU) | 8 GB VRAM | Llama 3.2 8B, Mistral 7B |
| 13B | 16 GB RAM (CPU) | 12 GB VRAM | CodeLlama 13B |
| 70B | 64 GB RAM (CPU) | 48 GB VRAM | Llama 3.3 70B |

For CPU-only inference, expect 3-10 tokens/sec on modern hardware. GPU acceleration provides 50-200+ tokens/sec.

## Related Topics
- [best-models-ranked.md](best-models-ranked.md) — Cloud model rankings
- [model-comparison.md](model-comparison.md) — Full provider list
- [../05-memory-optimization/ram-management.md](../05-memory-optimization/ram-management.md) — Memory for local models
