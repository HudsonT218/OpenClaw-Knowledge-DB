# RAM Management

**Last Updated**: 2026-04-08
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/providers/ollama
- https://github.com/memovai/mimiclaw
- https://github.com/openclaw/openclaw

## Overview

RAM considerations differ significantly between cloud and local model setups. This page covers both: the OpenClaw gateway process itself, local model inference via Ollama or LM Studio, OS-level memory management, and strategies for constrained environments.

---

## Memory Breakdown by Setup Type

### Cloud-Only Setup (Minimal RAM)

When using Anthropic, OpenAI, Google, or other cloud providers, OpenClaw itself uses minimal RAM — the heavy computation happens on the provider's servers:

| Component | RAM Usage |
|-----------|-----------|
| Gateway process (Node.js) | 100–300 MB |
| Node.js runtime overhead | 50–100 MB |
| Session history (in-memory) | 10–50 MB per active session |
| Workspace file cache | 5–20 MB |
| **Total for cloud-only** | **256 MB min, 512 MB recommended** |

### Local Model Setup (RAM-Intensive)

Local model RAM usage scales with model size and quantization:

| Model Size | RAM (FP16, CPU) | RAM (Q8, CPU) | RAM (Q4, CPU) | GPU VRAM (Q4) |
|-----------|-----------------|---------------|---------------|---------------|
| 1B–3B | 2–6 GB | 1–3 GB | <2 GB | 2–3 GB |
| 7B–8B | 14–16 GB | 8–10 GB | 5–6 GB | 4–6 GB |
| 13B | 26–28 GB | 14–16 GB | 8–10 GB | 8–12 GB |
| 34B | 68 GB | 36 GB | 20–22 GB | 20–24 GB |
| 70B | 140 GB | 74 GB | 40–45 GB | 40–48 GB |

**Key rule**: Q4 quantization roughly halves RAM vs. FP16 with moderate quality loss. Q8 is a good middle ground. Ollama defaults to Q4_K_M for downloaded models.

---

## Local Model RAM Management (Ollama)

### Keep Model in RAM Between Requests

By default, Ollama unloads models from RAM after 5 minutes of inactivity. For OpenClaw's always-on usage pattern, this causes a cold-start delay on every conversation. Fix:

```bash
# Add to ~/.zshrc or ~/.bashrc
export OLLAMA_KEEP_ALIVE=24h   # keep loaded for 24 hours
# or
export OLLAMA_KEEP_ALIVE=-1    # keep loaded indefinitely (until Ollama stops)

# Apply to a single model (API-level, via Ollama keep_alive parameter)
# OpenClaw handles this automatically if OLLAMA_KEEP_ALIVE is set
```

### Check Which Models Are Loaded

```bash
ollama ps
# NAME                  ID          SIZE   PROCESSOR  UNTIL
# llama3.2:latest       abc123def   4.7 GB  100% GPU  4 hours from now
```

### Preload a Model at Startup

Force a model to load at daemon startup (before any user messages):

```bash
# Prime the model with a no-op request
ollama run llama3.2 "" --nowordwrap 2>/dev/null &

# Or in an OpenClaw startup hook (Community-reported)
openclaw cron add --id "preload-model" \
  --schedule "@reboot" \
  --command "ollama run llama3.2 '' --nowordwrap"
```

### Multiple Models and Memory Pressure

Ollama loads one model at a time by default. If you use multiple models:

```bash
# Check concurrent model limit
cat ~/.ollama/config.json | grep concurrent   # or check Ollama docs

# Set max concurrent models (Ollama 0.3+)
export OLLAMA_MAX_LOADED_MODELS=2
```

For multi-agent setups where different agents use different local models, consider:
- One Ollama instance per model (different ports)
- Sequential agent scheduling (stagger heartbeat times)
- Cloud fallback for less-used agents

---

## Node.js Process Memory Tuning

### Set Heap Size Limit

The default Node.js heap size is roughly 25% of system RAM (with a cap). For constrained environments, explicitly cap it:

```bash
# Limit to 256 MB (minimal setup)
NODE_OPTIONS="--max-old-space-size=256" openclaw gateway start

# Limit to 512 MB (recommended minimum)
NODE_OPTIONS="--max-old-space-size=512" openclaw gateway start

# For a beefy server (1 GB heap)
NODE_OPTIONS="--max-old-space-size=1024" openclaw gateway start
```

Add to the daemon startup script or `.env` file:
```bash
# ~/.openclaw/.env
NODE_OPTIONS="--max-old-space-size=512"
```

### Enable Node.js Memory Profiling

When investigating memory leaks or unexpected growth:

```bash
# Start with heap profiling enabled
NODE_OPTIONS="--expose-gc --max-old-space-size=512" \
  openclaw gateway start

# Then from another terminal, trigger GC and check heap
openclaw --eval "require('v8').writeHeapSnapshot('/tmp/openclaw-heap.heapsnapshot')"
```

---

## Session Memory Management

Sessions accumulate tokens in memory as conversations grow. This is separate from model RAM — it's the active conversation context.

### Monitor Session Memory

```bash
# Check token counts per session
openclaw sessions stats

# Show sessions sorted by size
openclaw sessions list --sort size

# Status of current session (in chat)
/status
```

### Compact Large Sessions

Session compaction summarizes older history into a compact form, freeing context window space:

```bash
# Compact a specific session
openclaw sessions compact <session-id>

# Compact all sessions above a threshold
openclaw sessions compact --all --if-tokens-above 40000
```

Configure auto-compaction:
```json5
{
  agents: {
    defaults: {
      maxContextTokens: 40000,   // trigger auto-compact when exceeded
    },
  },
}
```

### Prune Old Sessions

Old inactive sessions stay in memory (and on disk). Prune them regularly:

```bash
# Delete sessions older than 30 days
openclaw sessions prune --older-than 30d

# Delete all but the most recent N sessions
openclaw sessions prune --keep-latest 10

# Automate via cron
openclaw cron add --id "session-cleanup" \
  --schedule "0 2 * * 0" \
  --command "openclaw sessions prune --older-than 30d"
```

---

## OS-Level Memory Optimization

### Linux: Swap Configuration

For servers with limited RAM but good SSD storage, swap can handle memory overflow:

```bash
# Check current swap
free -h
swapon --show

# Create a 4GB swapfile (if none exists)
sudo fallocate -l 4G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile

# Make permanent
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# Tune swappiness (lower = use RAM longer before swapping)
sudo sysctl vm.swappiness=10
echo 'vm.swappiness=10' | sudo tee -a /etc/sysctl.conf
```

> **Warning**: Swap is much slower than RAM. Local model inference into swap will be extremely slow. Swap is appropriate as a safety valve for the gateway process, not as a substitute for model RAM.

### Linux: Memory Overcommit

For low-RAM servers where OpenClaw + system processes must coexist:

```bash
# Allow overcommit (Node.js benefits from this)
sudo sysctl vm.overcommit_memory=1

# Check current setting
cat /proc/sys/vm/overcommit_memory
```

### macOS: Memory Pressure Monitoring

```bash
# Check memory pressure (compressed memory indicator)
vm_stat | grep "Pages"

# Use Activity Monitor or CLI
memory_pressure   # shows system memory pressure level

# Purge inactive memory (macOS admin)
sudo purge
```

### Limit OpenClaw to a Memory Cgroup (Linux Advanced)

For systems running OpenClaw alongside other services, use cgroups to enforce a RAM limit:

```bash
# Create a cgroup for OpenClaw (systemd-based)
# /etc/systemd/system/openclaw.service
[Service]
MemoryMax=1G        # hard limit: OOM-kill if exceeded
MemoryHigh=768M     # soft limit: throttle before hard limit
MemorySwapMax=512M  # max swap usage
```

---

## Context Memory vs Model RAM — The Distinction

These are frequently confused:

| Concept | What it is | Where it lives | Managed by |
|---------|-----------|----------------|------------|
| **Model RAM** | The weights loaded into memory to run inference | CPU RAM or GPU VRAM | Ollama / LM Studio |
| **Context window** | The active conversation (tokens) | Node.js heap | OpenClaw gateway |
| **Session history** | Archived past sessions | Disk (`~/.openclaw/sessions/`) | openclaw CLI |
| **Workspace** | Agent's file system | Disk | Agent / user |

OpenClaw manages context via session compaction — long contexts are summarized, preventing unbounded growth in the Node.js heap.

---

## RAM Usage by Deployment Size

| Deployment | RAM Budget | Configuration |
|-----------|------------|---------------|
| VPS (512 MB total) | Cloud only | `NODE_OPTIONS="--max-old-space-size=256"`, no local models |
| Raspberry Pi 4 (4 GB) | Cloud + tiny local | Ollama with 1B–3B model, Q4 quant |
| Laptop (16 GB) | Cloud + mid local | Ollama with 7B Q4 model (~6 GB), 8 GB free |
| Mac Studio M2 (32 GB unified) | Cloud + large local | Ollama with 13B–34B model |
| Workstation (64 GB) | Local first | Ollama with 70B Q4 (~45 GB), full local pipeline |

---

## Low-RAM Deployments (Under 2 GB Total)

For VPS or edge deployments with severe RAM constraints:

1. **Use cloud models only** — cloud providers do the compute
2. **Disable unused agents**: set `lazyStart: true` for rarely used agents
3. **Keep session count low**: `openclaw sessions prune --older-than 7d`
4. **Minimize workspace**: keep `notes/` and skill directories small
5. **Set a Node.js heap cap**: `NODE_OPTIONS="--max-old-space-size=256"`
6. **Consider MimiClaw**: for truly minimal hardware (as little as a $5 microcontroller): https://github.com/memovai/mimiclaw

```json5
// Minimal config for low-RAM VPS
{
  gateway: {
    log: { level: "warn" },   // reduce logging overhead
  },
  agents: {
    defaults: {
      lazyStart: true,         // only load agents when needed
      maxContextTokens: 20000, // aggressive compaction threshold
    },
  },
}
```

---

## Memory Monitoring Commands Summary

```bash
# Linux: System memory overview
free -h

# macOS: System memory overview
vm_stat
top -l 1 | grep PhysMem

# OpenClaw gateway process memory
ps -o pid,rss,vsz,comm -p $(pgrep -f "openclaw gateway")

# Ollama loaded models and their memory
ollama ps

# OpenClaw session memory
openclaw sessions stats

# Full OpenClaw status
openclaw status --all
```

---

## Related Topics

- [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) — Local model setup tradeoffs
- [../03-optimal-setups/hardware-recommendations.md](../03-optimal-setups/hardware-recommendations.md) — Hardware guide
- [caching-strategies.md](caching-strategies.md) — Model caching strategies
- [context-window-optimization.md](context-window-optimization.md) — Context window management
- [session-history-management.md](session-history-management.md) — Session lifecycle
- [../02-error-fixes/performance-errors.md](../02-error-fixes/performance-errors.md) — Performance troubleshooting
