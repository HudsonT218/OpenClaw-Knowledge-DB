# Hardware Recommendations

**Last Updated**: 2026-04-08
**Confidence**: Community-reported + Verified
**Sources**:
- https://github.com/memovai/mimiclaw (MimiClaw — $5 chip)
- https://openclaw.ai (community testimonials)
- https://docs.openclaw.ai/install
- https://pchojecki.medium.com/the-best-hardware-setup-for-openclaw-in-2026-from-raspberry-pi-to-mac-mini-and-beyond-893fc4d079e4
- https://www.getopenclaw.ai/openclaw-mac
- https://us.ugreen.com/blogs/docking-stations/is-a-mac-mini-worth-buying-to-run-openclaw-24-7

## Overview

OpenClaw can run on hardware ranging from a $5 chip (with MimiClaw) to a powerful Mac Studio. Requirements depend heavily on whether you're using cloud models (minimal requirements) or local models (GPU/RAM intensive). For cloud-only use, a $24/month VPS handles multi-channel production comfortably. For local model inference, the hardware tier matters significantly.

---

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

With cloud models, OpenClaw itself is very lightweight — it's a Node.js gateway. The compute happens at the provider's servers. CPU is almost never the bottleneck.

---

## Recommended (Cloud Models, Best Experience)

| Component | Recommended |
|-----------|-------------|
| CPU | 4+ cores (any modern generation) |
| RAM | 4+ GB |
| Disk | 10+ GB for workspace, logs, and model assets |
| Network | 50+ Mbps broadband |
| OS | macOS (best native experience) or Ubuntu 22.04+ |

---

## Apple Silicon Mac: The Community Favorite

The Mac mini M4 is the most-recommended OpenClaw host in the community for good reason: it combines always-on power efficiency with Apple Silicon's unified memory architecture, making it viable for both cloud-only and local model use.

### Power Consumption (Always-On Viability)

| Hardware | Idle | Active (cloud models) | Active (local 8B model) |
|----------|------|----------------------|------------------------|
| Mac mini M4 (16 GB) | 6 W | 8-15 W | 20-40 W |
| Mac mini M4 Pro (24 GB) | 8 W | 12-18 W | 30-60 W |
| Raspberry Pi 5 | 3 W | 4-6 W | N/A (too slow) |
| Ubuntu VPS (1 vCPU, 1 GB) | N/A | cloud-billed | N/A |

At 12W average, a Mac mini M4 running 24/7 costs approximately $12-15/year in electricity. This makes it extremely viable as a dedicated always-on OpenClaw host.

### Apple Silicon Model Tiers

| Model | Unified RAM | Price (2026) | Best For |
|-------|------------|-------------|----------|
| Mac mini M4 (16 GB) | 16 GB | ~$599 | Cloud-only + small local models (7B-8B) |
| Mac mini M4 (24 GB) | 24 GB | ~$799 | 13B-14B local models; practical minimum for local work |
| Mac mini M4 Pro (24 GB) | 24 GB | ~$1,399 | 13B-34B; faster inference |
| Mac mini M4 Pro (48 GB) | 48 GB | ~$1,799 | 30B-32B models comfortably; 70B quantized |
| Mac Studio M4 Ultra (192 GB) | 192 GB | ~$3,999+ | Full 70B+ models; production local inference |

### Apple Silicon vs Intel/AMD (Local Inference)

Apple Silicon's unified memory architecture means CPU and GPU share the same RAM pool — critical for local model inference:

- Apple Silicon delivers 3-5x faster token generation than comparable Intel hardware
- M4 chip delivers ~2x tokens/sec compared to M1 or M3 on equivalent RAM
- 32 GB M4 Mac mini running Ollama + Llama 3 8B: 2-3 second response times
- No VRAM limit — unified memory means a 32 GB Mac mini can run a 30B model (quantized), impossible on a GPU-only system with 24 GB VRAM

**Practical performance on M4 Mac mini (32 GB)**:

| Model | Tokens/sec (M4 GPU) | Response feel |
|-------|---------------------|---------------|
| Llama 3.1 8B (Q4) | 80-120 tok/s | Near-instant |
| Gemma 2 9B (Q4) | 60-90 tok/s | Fast |
| Mistral 12B (Q4) | 40-65 tok/s | Responsive |
| Qwen 2.5 14B (Q4) | 30-50 tok/s | Acceptable |
| Llama 3.1 70B (Q4, needs 48 GB) | 8-15 tok/s | Slow but viable |

---

## For Local Models: RAM Requirements

Unified memory or GPU VRAM requirements by model size:

| Model Size | Min RAM | Recommended | Notes |
|-----------|---------|-------------|-------|
| 7B-8B | 8 GB | 16 GB | Smooth on 16 GB M4; Q4 quantized |
| 12B-14B | 16 GB | 24 GB | 24 GB M4 Mac mini is the practical floor |
| 30B-32B | 32 GB | 48 GB | Needs 48 GB for comfortable headroom |
| 70B | 48 GB (Q4) | 64 GB | Requires Pro/Max/Ultra chips |
| 405B | 192 GB+ | 320 GB+ | Mac Studio Ultra only; or multi-GPU server |

**Note on NVIDIA GPU (RTX 4090, 24 GB VRAM)**:

| Model | Tokens/sec |
|-------|-----------|
| 7B (FP16) | 150-200+ tok/s |
| 13B (FP16) | 80-120 tok/s |
| 70B (requires multi-GPU) | N/A single card |

NVIDIA GPUs are faster per token on small models but VRAM-limited (24 GB max on consumer cards). Apple Silicon is more practical for models larger than ~13B.

---

## VPS / Cloud Hosting

For always-on remote deployment with cloud-only models:

| Provider | Tier | Price | Notes |
|----------|------|-------|-------|
| DigitalOcean | Basic Droplet (1 vCPU, 1 GB) | $6/mo | Works for cloud models; tight on RAM |
| DigitalOcean | Basic Droplet (2 vCPU, 4 GB) | $24/mo | Comfortable for multi-channel production |
| Hetzner | CX11 (1 vCPU, 2 GB) | €3.79/mo | Best value in Europe |
| Hetzner | CX22 (2 vCPU, 4 GB) | €5.99/mo | Recommended Hetzner tier |
| Oracle Cloud | Always Free tier (1 vCPU, 1 GB) | Free | Free forever; tight RAM |
| Fly.io | Hobby tier | ~$5/mo | Good for containerized Docker deployments |
| Vultr | Cloud Compute 1GB | $5/mo | Good US/global coverage |

For local models on VPS: minimum 8 GB RAM, and GPU instances cost 10-50x more. Cloud models are almost always more cost-effective on VPS.

---

## NAS / Homelab

OpenClaw works well on:
- Synology NAS (via Docker) — cloud models only; low CPU makes local inference impractical
- Unraid / TrueNAS (via Docker)
- Raspberry Pi 4/5 (cloud models only) — Node.js runs fine; too slow for local inference
- Home server running Ubuntu/Debian — best choice for NVIDIA GPU local inference

---

## Minimal Hardware (MimiClaw)

For running OpenClaw on embedded/edge hardware:
- **MimiClaw** by memovai: https://github.com/memovai/mimiclaw (5.1k stars)
- Written in C — no Node.js, no full OS required (Linux only)
- Designed for $5 chips, Raspberry Pi class hardware
- Subset of OpenClaw features; connects back to a full OpenClaw gateway

---

## Hardware Selection Decision Guide

Use this to pick your hardware tier:

| Use Case | Recommended Hardware | Why |
|----------|---------------------|-----|
| Basic cloud-only, low budget | $6/mo VPS | No local compute needed |
| Cloud-only, production multi-channel | 4 GB VPS ($24/mo) or Raspberry Pi 5 | Reliable; cheap |
| Cloud-only, best experience, desktop | Mac mini M4 16 GB | macOS channels, low power, fast |
| Local 7B-8B models | Mac mini M4 16 GB | Plenty of unified memory |
| Local 13B-14B models | Mac mini M4 24 GB | Minimum practical tier for mid-size models |
| Local 30B models | Mac mini M4 Pro 48 GB | Room for model + OS + OpenClaw overhead |
| Local 70B models | Mac Studio M4 Max 128 GB | Minimum for full 70B inference |
| Privacy-critical, budget | Repurposed x86 desktop with 32 GB RAM | Runs quantized models; no GPU needed |

---

## Related Topics
- [performance-tuning.md](performance-tuning.md) — Performance optimization
- [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) — Local model hardware needs
- [../01-getting-started/installation.md](../01-getting-started/installation.md) — Install options
- [../05-memory-optimization/ram-management.md](../05-memory-optimization/ram-management.md) — RAM tuning for local models
