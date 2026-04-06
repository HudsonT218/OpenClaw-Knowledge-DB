# RAM Management

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/providers/ollama
- https://github.com/memovai/mimiclaw

## Overview

RAM considerations differ significantly between cloud and local model setups. This page covers both.

## Cloud Models (Minimal RAM Needed)

When using Anthropic, OpenAI, Google, or other cloud providers, OpenClaw itself uses minimal RAM:

- **Gateway process**: ~100-300 MB RAM
- **Node.js overhead**: ~50-100 MB
- **Workspace files**: minimal (depends on workspace size)

**Total for cloud-only**: 256 MB minimum, 512 MB recommended

## Local Models (RAM-Intensive)

Local model RAM usage scales with model size:

| Model | RAM (CPU, FP16) | RAM (CPU, Q4) | GPU VRAM |
|-------|-----------------|---------------|----------|
| 7B-8B | 14-16 GB | 5-6 GB | 6-8 GB |
| 13B | 26-28 GB | 8-10 GB | 10-16 GB |
| 70B | 140 GB | 40-45 GB | 48-80 GB |

**Note**: Quantized models (Q4, Q8) use significantly less RAM with minor quality trade-off. Ollama uses Q4 by default.

## Keeping Models in RAM (Ollama)

By default, Ollama unloads models from RAM after a period of inactivity. For OpenClaw's always-on usage pattern, keep models loaded:

```bash
# Add to ~/.zshrc or ~/.bashrc
export OLLAMA_KEEP_ALIVE=24h   # keep for 24 hours
# or
export OLLAMA_KEEP_ALIVE=-1    # keep forever (until Ollama restart)
```

## Memory for Multiple Agents

If running multiple agents with local models:
- Each agent can share the same Ollama instance
- Ollama loads one model at a time by default
- Multiple simultaneous requests queue up
- For parallel agent work, consider multi-GPU or larger VRAM

## Context Memory vs Model RAM

These are separate:
- **Model RAM**: required to run the model at all (GPU/CPU VRAM/RAM)
- **Context memory**: the active conversation (stored as tokens in the context window, processed at inference time)

OpenClaw manages context via session compaction — long contexts get summarized, preventing context from growing unboundedly.

## RAM Monitoring

```bash
# System RAM
free -h                    # Linux
vm_stat                    # macOS

# Ollama model RAM usage
ollama ps                  # shows loaded models and memory

# OpenClaw process RAM
ps aux | grep openclaw
```

## Low-RAM Deployments

For VPS or edge deployments with limited RAM:

1. Use cloud models (cloud does the compute)
2. If using local: stick to 7B Q4 quantized models (~4 GB)
3. Set `OLLAMA_KEEP_ALIVE=5m` to free RAM between conversations
4. Consider MimiClaw for truly minimal hardware: https://github.com/memovai/mimiclaw

## Node.js Heap Size Cap

For very constrained environments:
```bash
NODE_OPTIONS="--max-old-space-size=256" openclaw gateway start
```

## Related Topics
- [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) — Local model setup
- [../03-optimal-setups/hardware-recommendations.md](../03-optimal-setups/hardware-recommendations.md) — Hardware guide
- [caching-strategies.md](caching-strategies.md) — Model caching
