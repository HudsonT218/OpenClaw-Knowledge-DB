# Hardware Recommendations

**Last Updated**: 2026-04-06
**Confidence**: Community-reported + Verified
**Sources**:
- https://github.com/memovai/mimiclaw (MimiClaw — $5 chip)
- https://openclaw.ai (community testimonials)
- https://docs.openclaw.ai/install

## Overview

OpenClaw can run on hardware ranging from a $5 chip (with MimiClaw) to a powerful Mac Studio. Requirements depend heavily on whether you're using cloud models (minimal requirements) or local models (GPU/RAM intensive).

## Minimum Requirements (Cloud Models Only)

When using Anthropic, OpenAI, Google, or other cloud providers:

| Component | Minimum |
|-----------|---------|
| CPU | Any modern CPU (2+ cores) |
| RAM | 512 MB available |
| Disk | 500 MB for OpenClaw + workspace |
| Network | Stable internet connection |
| OS | macOS, Linux, or Windows (WSL2) |
| Node.js | 22.14+ |

With cloud models, OpenClaw itself is very lightweight. The compute happens at the provider's servers.

## Recommended (Cloud Models, Best Experience)

| Component | Recommended |
|-----------|-------------|
| CPU | 4+ cores (any modern generation) |
| RAM | 4+ GB |
| Disk | 10+ GB for workspace, logs, and model assets |
| Network | 50+ Mbps broadband |
| OS | macOS (best native experience) or Ubuntu 22.04+ |

## Mac mini (Community Favorite)

Community reference (@nathanclark_):
> "A smart model with eyes and hands at a desk with keyboard and mouse... That's what you have now."

The Mac mini (M4, $599) is the most commonly recommended hardware in the community:
- Always-on power efficiency
- macOS native (iMessage/Telegram/WhatsApp all work)
- Enough RAM for local models (16 GB base)
- Quiet and compact

## For Local Models (Ollama/vLLM)

| Model Size | Min RAM | Recommended | GPU VRAM |
|-----------|---------|-------------|----------|
| 7B-8B | 8 GB | 16 GB | 8 GB |
| 13B | 16 GB | 32 GB | 16 GB |
| 34B-70B | 64 GB | 128 GB | 40-80 GB |

**CPU-only inference speeds** (approximate, modern CPU):
- 7B model: 5-15 tokens/sec
- 13B model: 3-8 tokens/sec
- 70B model: 1-3 tokens/sec

**GPU inference speeds** (NVIDIA RTX 4090, 24GB VRAM):
- 7B model: 100-200+ tokens/sec
- 13B model: 60-100 tokens/sec

## Minimal Hardware (MimiClaw)

For running OpenClaw on embedded/edge hardware:
- **MimiClaw** by memovai: https://github.com/memovai/mimiclaw (5.1k stars)
- Written in C — no Node.js, no OS (Linux only)
- Designed for $5 chips, Raspberry Pi class hardware
- Subset of OpenClaw features

## VPS/Cloud Hosting

For always-on remote deployment:

| Provider | Tier | Notes |
|----------|------|-------|
| DigitalOcean | Basic Droplet ($6/mo) | 1 vCPU, 1 GB RAM — works for cloud models |
| Hetzner | CX11 (€4/mo) | Best value for Europe |
| Oracle Cloud | Always Free tier | Free forever (T3.micro equivalent) |
| Fly.io | Hobby tier | Good for containerized deployments |

For local models on VPS, you need at minimum 8 GB RAM and ideally a GPU instance.

## NAS / Homelab

OpenClaw works well on:
- Synology NAS (via Docker)
- Unraid / TrueNAS (via Docker)
- Raspberry Pi 4/5 (cloud models only)
- Home server running Ubuntu/Debian

## Related Topics
- [performance-tuning.md](performance-tuning.md) — Performance optimization
- [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) — Local model hardware needs
- [../01-getting-started/installation.md](../01-getting-started/installation.md) — Install options
