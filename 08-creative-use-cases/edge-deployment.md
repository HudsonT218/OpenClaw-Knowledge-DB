# Edge Deployment: Raspberry Pi, ARM, and Low-Resource Devices

**Last Updated**: 2026-04-08
**Confidence**: Verified (official Raspberry Pi docs) + Community-reported (ARM optimization, offline patterns)
**Sources**:
- https://docs.openclaw.ai/install/raspberry-pi
- https://www.raspberrypi.com/news/turn-your-raspberry-pi-into-an-ai-agent-with-openclaw/
- https://blink.new/blog/openclaw-raspberry-pi-5-setup-2026
- https://openclawai.io/blog/openclaw-raspberry-pi-setup-guide/
- https://zenvanriel.com/ai-engineer-blog/openclaw-raspberry-pi-setup-hardware-guide/
- https://clawtrackr.com/openclaw-raspberry-pi-embedded-guide/
- https://www.sunfounder.com/blogs/news/how-to-run-openclaw-on-raspberry-pi-a-practical-setup-guide
- https://www.meta-intelligence.tech/en/insight-openclaw-raspberry-pi

## Overview

OpenClaw's Gateway Headless mode supports ARM64 natively, making Raspberry Pi one of the most popular deployment targets. The architecture is "edge execution + cloud inference" — the Pi handles orchestration, sensor I/O, and task execution while calling cloud-hosted LLMs via API. For fully offline scenarios, Ollama with small models provides local inference.

---

## Architecture: Why Pi + OpenClaw Works Well

OpenClaw does NOT run LLM inference on the Pi. The Pi's role is:

```
Raspberry Pi (OpenClaw Gateway)
  ├── Receives messages from channels (Telegram, etc.)
  ├── Executes shell commands and scripts
  ├── Reads sensors, controls GPIO
  ├── Manages scheduled tasks and heartbeat
  ├── Coordinates multi-agent workflows
  └── Sends requests to cloud LLM APIs
        ↓
   LLM API (Anthropic / OpenAI / Groq / etc.)
        ↓
   Response returned → Pi formats and sends back
```

This separation means Pi handles orchestration (computationally cheap) while LLM inference (computationally expensive) runs in the cloud.

---

## Hardware Recommendations

| Model | RAM | Recommended Use | Notes |
|-------|-----|-----------------|-------|
| Pi 5 (8GB) | 8GB | Primary deployment target | Best performance; ARM Cortex-A76 |
| Pi 5 (4GB) | 4GB | Standard personal assistant | Sufficient for most setups |
| Pi 4 (4GB) | 4GB | Budget option | 2–3x slower than Pi 5 for this workload |
| Pi Zero 2W | 512MB | Ultra-minimal, IoT sensors only | Use PicoClaw or ZeroClaw variants |
| Pi CM4 | 4–8GB | Industrial / embedded / custom carrier boards | Full Pi 4 compute in compact form |

### Power Consumption

| State | Pi 5 | Pi 4 |
|-------|------|------|
| Idle | 3–5W | 2–3W |
| Under load | 8–12W | 5–8W |
| Annual cost (idle, 24/7) | ~$7–14 USD | ~$5–9 USD |

A Pi 5 running OpenClaw 24/7 costs roughly $10–15/year in electricity.

---

## Installation on Raspberry Pi

### Prerequisites

```bash
# Verify ARM64 architecture
uname -m
# Should output: aarch64

# Install Node.js 22+ (required)
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify versions
node --version    # must be >= 22.14
npm --version
```

### Install OpenClaw

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
source ~/.bashrc   # or restart terminal

# Verify installation
openclaw --version
```

### Run Setup Wizard

```bash
openclaw onboard
```

This walks through initial config: choosing providers, setting up channels, and creating workspace files.

---

## Running as a Headless Service

Configure OpenClaw to start automatically on boot using systemd:

```bash
# Create systemd service file
sudo tee /etc/systemd/system/openclaw.service << 'EOF'
[Unit]
Description=OpenClaw Gateway
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi
ExecStart=/home/pi/.local/bin/openclaw gateway start
Restart=on-failure
RestartSec=10
Environment=NODE_ENV=production

[Install]
WantedBy=multi-user.target
EOF

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable openclaw
sudo systemctl start openclaw

# Check status
sudo systemctl status openclaw

# View logs
journalctl -u openclaw -f
```

---

## Memory Optimization for Pi

The mainline OpenClaw requires approximately 390 MB RAM at steady state. On a Pi 5 (4GB), this is fine. On Pi 4 (4GB), reduce overhead:

### Config Optimizations for Low RAM

```json5
{
  gateway: {
    log: {
      level: "warn",      // reduce logging overhead
    },
  },
  models: {
    defaults: {
      maxTokens: 2048,    // cap response length
    },
  },
  agents: {
    defaults: {
      heartbeat: {
        isolatedSession: true,  // reduces heartbeat RAM usage
        lightContext: true,     // ~2-5K tokens vs 10-20K
      },
    },
  },
}
```

### Monitor Memory Usage

```bash
# Real-time memory usage
watch -n 5 'ps aux | grep openclaw | grep -v grep'

# Check if swapping (bad on SD card — causes wear)
vmstat 1 5

# OpenClaw memory specifically
openclaw status --memory
```

**Important**: Avoid swap on SD cards — it dramatically reduces card lifespan. Use a USB SSD as the primary drive if swap is needed.

---

## Model Selection for Pi Deployments

For Pi deployments, prefer fast, cheap models to minimize latency and API cost:

| Use Case | Recommended Model | Why |
|----------|-------------------|-----|
| General assistant | Groq / llama-3.3-70b | Sub-second response via Groq's fast inference |
| Simple commands | Groq / llama-3.1-8b | Extremely fast, very cheap |
| Reasoning tasks | Anthropic / claude-haiku-4-6 | Fast + capable, low cost |
| Offline fallback | Ollama / llama3.2:3b | Local, no internet needed |

---

## Offline and Air-Gapped Deployments

For fully offline operation, use Ollama for local LLM inference:

### Install Ollama on Pi 5 (4GB or 8GB)

```bash
curl -fsSL https://ollama.ai/install.sh | sh
sudo systemctl enable ollama
sudo systemctl start ollama

# Download a small model that fits in RAM
ollama pull llama3.2:3b      # ~2 GB — fits in Pi 5 4GB
ollama pull phi3.5:mini      # ~2.2 GB — Microsoft's efficient small model
ollama pull qwen2.5:1.5b     # ~1 GB — ultra-minimal, Pi Zero 2W compatible
```

### Configure OpenClaw to Use Ollama

```json5
{
  models: {
    primary: "ollama/llama3.2:3b",
    providers: {
      ollama: {
        baseUrl: "http://127.0.0.1:11434",
      },
    },
    fallbacks: [
      "anthropic/claude-haiku-4-6",  // cloud fallback when internet is available
    ],
  },
}
```

### Model Size vs RAM Budget (Pi 5)

| Model | Size | Min RAM | Quality |
|-------|------|---------|---------|
| `qwen2.5:1.5b` | ~1 GB | 512MB | Basic |
| `llama3.2:3b` | ~2 GB | 2GB | Good general use |
| `phi3.5:mini` | ~2.2 GB | 2.5GB | Strong reasoning |
| `llama3.1:8b` | ~4.7 GB | 6GB | Very capable |
| `llama3.3:70b` | ~40 GB | Pi 5 8GB + swap | Not practical on Pi |

---

## Lightweight Pi-Specific OpenClaw Variants

The community has developed specialized variants for constrained hardware:

| Variant | Language | RAM Usage | Best For |
|---------|----------|-----------|----------|
| **PicoClaw** | Go | < 10 MB | IoT, embedded, Pi Zero |
| **ZeroClaw** | Rust | < 20 MB | Security-focused edge, 22+ providers |
| **NanoClaw** | Go | < 15 MB | Containerized, isolated agents |

These are third-party projects inspired by OpenClaw's architecture but rewritten for resource-constrained environments. They lack some features of mainline OpenClaw but run on much weaker hardware.

A community installer (`openclaw-pi-installer`) handles deploying 7 different OpenClaw flavors to Raspberry Pi hardware from a single script.

---

## Practical Pi Use Cases

### Home Automation Controller

Pi as a 24/7 home automation agent with GPIO access:

```bash
# Install RPi.GPIO for Python (allows shell scripts to control GPIO)
pip3 install RPi.GPIO

# Agent can run shell scripts to control GPIO
# In HEARTBEAT.md:
# Check temperature sensor every 5 min — alert if > 28°C
```

```json5
{
  agents: {
    defaults: {
      tools: { allow: ["exec", "message"] },
      heartbeat: {
        every: "5m",
        quiet: "none",
      },
    },
  },
}
```

### Security Camera Monitor

Pi reads camera snapshots and sends alerts:

```json5
{
  agents: {
    list: [
      {
        id: "camera-monitor",
        tools: { allow: ["exec", "message"] },
        heartbeat: {
          every: "1m",
          quiet: "none",
        },
        model: { primary: "anthropic/claude-haiku-4-6" },
      },
    ],
  },
}
```

HEARTBEAT.md:
```markdown
# Camera Monitor

## Every minute
- Check if latest snapshot (~/camera/latest.jpg) is newer than 2 minutes
- If motion detected in image, alert via Telegram with the image attached
```

### Network Monitor

Pi monitors local network devices:

```bash
# Example script the agent can run
# scripts/check-devices.sh
for device in 192.168.1.1 192.168.1.2 192.168.1.10; do
  if ! ping -c 1 -W 2 $device > /dev/null 2>&1; then
    echo "OFFLINE: $device"
  fi
done
```

---

## Storage Recommendations

| Storage | Read Speed | Write Speed | Lifespan | Recommendation |
|---------|-----------|-------------|----------|----------------|
| SD Card (Class 10) | 25 MB/s | 10 MB/s | ~10K writes | Minimum — avoid for heavy I/O |
| SD Card (A2 rating) | 60 MB/s | 30 MB/s | ~20K writes | Acceptable for light workloads |
| USB SSD | 400+ MB/s | 300+ MB/s | Years of daily writes | Recommended for production |
| NVMe via Pi 5 HAT | 900+ MB/s | 700+ MB/s | Years | Best — fastest storage option |

For production deployments, boot from USB SSD and avoid SD cards as the primary drive.

---

## Keeping the Pi Running Reliably

```bash
# Watchdog — restart OpenClaw if it crashes
# (handled by systemd Restart=on-failure above)

# Log rotation — prevent logs from filling the SD card
sudo tee /etc/logrotate.d/openclaw << 'EOF'
/tmp/openclaw/openclaw-*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
}
EOF

# Check disk space regularly
df -h /

# Temperature monitoring (Pi can throttle if too hot)
vcgencmd measure_temp
```

---

## Related Topics
- [../03-optimal-setups/hardware-recommendations.md](../03-optimal-setups/hardware-recommendations.md) — General hardware guide
- [../05-memory-optimization/ram-management.md](../05-memory-optimization/ram-management.md) — RAM optimization
- [../06-models/local-vs-cloud.md](../06-models/local-vs-cloud.md) — Local Ollama vs cloud models
- [../08-creative-use-cases/home-automation.md](../08-creative-use-cases/home-automation.md) — Home automation patterns
- [../03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — Heartbeat on constrained devices
