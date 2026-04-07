# Hetzner Deployment

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/hetzner.md

---

## Overview

Run a persistent OpenClaw Gateway on a Hetzner VPS using Docker, with durable state, baked-in binaries, and safe restart behavior. ~$5/month for a persistent AI assistant.

**Security model reminder:**
- Company-shared agents are fine when everyone is in the same trust boundary and the runtime is business-only.
- For adversarial users, split by gateway/host/OS user.
- Keep strict separation: dedicated VPS + dedicated accounts; no personal profiles on that host.

---

## Prerequisites

- Hetzner VPS with root access
- SSH access from your laptop
- Basic comfort with SSH + copy/paste
- ~20 minutes
- Docker and Docker Compose
- Model auth credentials (API key for your model provider)

---

## Setup Steps

### 1. Provision the VPS

Create an Ubuntu or Debian VPS in Hetzner. Connect as root:

```bash
ssh root@YOUR_VPS_IP
```

### 2. Install Docker

```bash
apt-get update
apt-get install -y git curl ca-certificates
curl -fsSL https://get.docker.com | sh
```

Verify:

```bash
docker --version
docker compose version
```

### 3. Clone the OpenClaw repository

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
```

### 4. Create persistent host directories

```bash
mkdir -p ~/.openclaw/workspace
```

The mounted `~/.openclaw` state includes `openclaw.json`, per-agent `agents/<agentId>/agent/auth-profiles.json`, and `.env`. This survives container restarts and rebuilds.

### 5. Configure `.env`

```bash
cat > ~/.openclaw/.env << 'EOF'
# Model provider credentials (at least one required)
ANTHROPIC_API_KEY=sk-ant-...
# OPENAI_API_KEY=sk-...

# Gateway token (required for non-loopback binding)
OPENCLAW_GATEWAY_TOKEN=your-secret-token

# Channel tokens (optional)
# TELEGRAM_BOT_TOKEN=...
# DISCORD_BOT_TOKEN=...
EOF
```

### 6. Configure `docker-compose.yml`

```yaml
version: "3.8"
services:
  openclaw:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    ports:
      - "18789:18789"
    volumes:
      - ~/.openclaw:/root/.openclaw
    env_file:
      - ~/.openclaw/.env
    environment:
      - NODE_ENV=production
```

### 7. Build and launch

```bash
docker compose up -d
```

### 8. Verify

```bash
docker compose logs -f
```

Look for: `[gateway] listening on ws://...`

### 9. Access the Control UI

From your laptop, create an SSH tunnel:

```bash
ssh -N -L 18789:localhost:18789 root@YOUR_VPS_IP
```

Then open `http://localhost:18789` in your browser. Use the token from your `.env` to authenticate.

---

## Persistence

All state lives on the host at `~/.openclaw`. Container rebuilds and updates do not lose data.

To update OpenClaw:

```bash
cd openclaw
git pull
docker compose build
docker compose up -d
```

---

## Security

- Expose port 18789 to Tailscale or via SSH tunnel only — not the public internet.
- Use a strong `OPENCLAW_GATEWAY_TOKEN`.
- See [Network Security](../04-security/network-security.md) for firewall hardening.
