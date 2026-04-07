# GCP Deployment

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/gcp.md

---

## Overview

Run a persistent OpenClaw Gateway on a GCP Compute Engine VM using Docker, with durable state, baked-in binaries, and safe restart behavior.

**Target:** ~$5-12/month depending on machine type and region. Pick the smallest VM that fits your workload.

---

## Prerequisites

- GCP account (free tier eligible for e2-micro)
- gcloud CLI installed (or use Cloud Console)
- SSH access from your laptop
- ~20-30 minutes
- Model auth credentials

---

## Quick Path (Experienced Operators)

1. Create GCP project + enable Compute Engine API
2. Create Compute Engine VM (e2-small, Debian 12, 20 GB)
3. SSH into the VM
4. Install Docker
5. Clone OpenClaw repository
6. Create persistent host directories
7. Configure `.env` and `docker-compose.yml`
8. Bake required binaries, build, and launch

---

## Setup Steps

### 1. Install gcloud CLI (or use Console)

**Option A: gcloud CLI** (recommended for automation)

```bash
gcloud init
gcloud auth login
```

**Option B:** All steps can be done via https://console.cloud.google.com

### 2. Create a GCP project

```bash
gcloud projects create my-openclaw-project --name="OpenClaw Gateway"
gcloud config set project my-openclaw-project
```

Enable billing at https://console.cloud.google.com/billing (required for Compute Engine).

Enable the Compute Engine API:

```bash
gcloud services enable compute.googleapis.com
```

### 3. Create the VM

```bash
gcloud compute instances create openclaw-gateway \
  --machine-type=e2-small \
  --image-family=debian-12 \
  --image-project=debian-cloud \
  --boot-disk-size=20GB \
  --zone=us-central1-a \
  --tags=openclaw-gateway
```

### 4. Configure firewall (SSH tunnel access only)

```bash
# No public ports needed if you use SSH tunneling
# For webhook-receiving channels, add inbound port rule:
gcloud compute firewall-rules create allow-openclaw-webhook \
  --allow tcp:18789 \
  --target-tags openclaw-gateway \
  --description "OpenClaw gateway port"
```

### 5. SSH into the VM

```bash
gcloud compute ssh openclaw-gateway --zone=us-central1-a
```

### 6. Install Docker

```bash
sudo apt-get update
sudo apt-get install -y git curl ca-certificates
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
newgrp docker
```

### 7. Clone and configure

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw

mkdir -p ~/.openclaw/workspace

cat > ~/.openclaw/.env << 'EOF'
ANTHROPIC_API_KEY=sk-ant-...
OPENCLAW_GATEWAY_TOKEN=your-secret-token
# TELEGRAM_BOT_TOKEN=...
EOF
```

### 8. Build and launch

```bash
docker compose up -d
docker compose logs -f
```

### 9. Access Control UI via SSH tunnel

From your laptop:

```bash
gcloud compute ssh openclaw-gateway --zone=us-central1-a -- -N -L 18789:localhost:18789
```

Open `http://localhost:18789` in your browser.

---

## Persistence

State lives at `~/.openclaw` on the VM host. Container rebuilds do not lose data.

To update:

```bash
cd openclaw
git pull
docker compose build && docker compose up -d
```

---

## Cost Notes

- **e2-micro** (free tier): 2 vCPU, 1 GB RAM — may OOM under heavy load
- **e2-small**: 2 vCPU, 2 GB RAM — recommended minimum
- **e2-medium**: 2 vCPU, 4 GB RAM — for heavier workloads
- Storage: ~$0.04/GB/month for standard persistent disk
