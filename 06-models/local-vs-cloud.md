# Local vs Cloud Models

**Last Updated**: 2026-04-08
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

---

## Detailed Cost Breakdown (April 2026)

### Cloud Costs

| Usage Level | Monthly API Cost | VPS Hosting | Total |
|-------------|-----------------|-------------|-------|
| Light (casual chat, occasional tasks) | $3–5 (GPT-4o-mini or Sonnet) | $7–13 (4 vCPU/8GB VPS) | $10–18/mo |
| Medium (daily tasks, ~50k tokens/day) | $15–40 | $10 | $25–50/mo |
| Heavy (always-on agent, 300k+ tokens/day) | $80–150 | $10–20 | $90–170/mo |

### Local Costs

| Setup | Hardware | Electricity | Ongoing API | Total |
|-------|----------|------------|------------|-------|
| Mac mini M4 (existing) | $0 amortized | ~$3–5/mo | $0 | ~$5/mo |
| Dedicated mini PC | ~$500 one-time | ~$8/mo | $0 | Break-even at ~8 months |
| Raspberry Pi 5 (small models only) | ~$80 one-time | ~$2/mo | $0 | Low-end only |

**Important caveat**: Published analysis (April 2026) found that when hardware amortization, electricity, and maintenance time are honestly included, local self-hosting costs $126–233/month for most setups vs. managed cloud at $45/month. Local wins only at high token volumes (>100M tokens/month) or when privacy requirements are non-negotiable.

### Hybrid ROI

The hybrid approach (local primary, cloud fallback) reduces cloud API costs by **60–80%** for workloads with frequent, lightweight background tasks. The key is identifying which tasks need cloud intelligence and routing everything else locally.

---

## Privacy Considerations in Depth

### What Data Leaves Your Machine with Cloud Models

When using cloud providers (Anthropic, OpenAI, Google):
- Every message and tool result is sent to the provider's API
- Conversation context (which grows per session) is transmitted on each call
- File contents passed to tools are uploaded
- Provider data retention policies vary; review each provider's terms

### Data Residency Requirements

| Provider | Data Residency Options |
|----------|----------------------|
| Anthropic | US-based; no EU residency option currently |
| OpenAI | US-based; Azure OpenAI offers EU regions |
| Google | Multi-region including EU via Vertex AI |
| Mistral | France-based; GDPR compliant by design |
| Ollama (local) | 100% on your hardware; no external transmission |
| Venice | Privacy-first cloud; no data logging claimed |

### When Local Is Non-Negotiable

Use local models (`ollama/*`, `vllm/*`) when:
- Processing medical records, legal documents, or financial data
- Working under HIPAA, GDPR, or SOC 2 compliance obligations
- Handling client data under NDA
- Operating in an air-gapped or classified environment
- Using OpenClaw with internal corporate documents

---

## Advanced Hybrid Patterns

### Pattern 1: Privacy-Tiered Routing

Route sensitive content locally, non-sensitive content to cloud:

```json5
{
  agents: {
    list: [
      {
        id: "private",
        // Handle sensitive channels here
        bindings: [{ channel: "telegram", account: "private-bot" }],
        model: {
          primary: "ollama/llama3.2",
          fallbacks: ["ollama/mistral"],  // no cloud fallback
        },
      },
      {
        id: "general",
        bindings: [{ channel: "telegram", account: "public-bot" }],
        model: {
          primary: "anthropic/claude-sonnet-4-6",
          fallbacks: ["ollama/llama3.2"],
        },
      },
    ],
  },
}
```

### Pattern 2: Cost-Optimized Primary/Fallback Chain

Maximize local usage while retaining cloud for when local fails or is inadequate:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "ollama/llama3.2",       // free local
        fallbacks: [
          "deepseek/deepseek-v3.2",       // ~$0.53/M — cheap cloud
          "anthropic/claude-sonnet-4-6",  // ~$18/M — quality fallback
        ],
      },
    },
  },
}
```

### Pattern 3: Offline-First with Graceful Degradation

For setups that may lose internet:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "ollama/llama3.2",         // works offline
        fallbacks: [
          "google/gemini-2.5-flash",        // fast cheap cloud if online
          "anthropic/claude-sonnet-4-6",    // full quality if online
        ],
      },
    },
  },
}
```

This ensures the agent remains functional during internet outages, degrading gracefully to cloud when connectivity returns.

### Pattern 4: Development vs Production

Use local models for dev/test to avoid incurring API costs during iteration:

```bash
# Development: use local
OPENCLAW_CONFIG_PATH=~/.openclaw/dev-config.json openclaw gateway --port 18790

# dev-config.json sets primary: "ollama/llama3.2"
# prod-config.json sets primary: "anthropic/claude-sonnet-4-6"
```

---

## Local Model Performance Guide

### Recommended Models by Hardware Tier

| Hardware | Best Local Models | Expected Speed | Notes |
|----------|-----------------|----------------|-------|
| M1/M2 Mac mini | llama3.2:8b, mistral:7b | 20–35 tok/s | Solid for single-agent use |
| M3/M4 Mac (Pro/Max) | llama3.2:8b, qwen2.5:14b | 40–80 tok/s | Can handle multi-agent |
| RTX 4090 | llama3.3:70b, qwen2.5:72b | 50–100 tok/s | Near-cloud quality |
| CPU-only (16GB RAM) | llama3.2:8b Q4_K_M | 5–12 tok/s | Usable, not fast |
| Raspberry Pi 5 | llama3.2:1b, phi3:mini | 2–5 tok/s | Heartbeats only |

### Quantization Impact

| Quantization | Quality | Speed | VRAM Use |
|-------------|---------|-------|----------|
| Q8_0 | ~99% of FP16 | Moderate | High |
| Q4_K_M | ~95% | Fast | Medium |
| Q3_K_S | ~90% | Very fast | Low |
| Q2_K | ~80% | Fastest | Lowest |

For OpenClaw agents, Q4_K_M is the recommended default — the quality loss vs. full precision is barely perceptible for instruction-following tasks.

---

## Related Topics
- [best-models-ranked.md](best-models-ranked.md) — Cloud model rankings
- [model-comparison.md](model-comparison.md) — Full provider list and cost data
- [model-routing.md](model-routing.md) — Routing logic and failover
- [../05-memory-optimization/ram-management.md](../05-memory-optimization/ram-management.md) — Memory for local models
- [../03-optimal-setups/cost-optimization.md](../03-optimal-setups/cost-optimization.md) — Full cost breakdown
