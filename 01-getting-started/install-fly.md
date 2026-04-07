# Fly.io Deployment

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/fly.md

---

## Overview

Run OpenClaw Gateway on a Fly.io machine with persistent storage, automatic HTTPS, and channel access. Fly.io's free tier is sufficient to start.

---

## Prerequisites

- [flyctl CLI](https://fly.io/docs/hands-on/install-flyctl/) installed
- Fly.io account (free tier works)
- Model auth: API key for your chosen model provider
- Channel credentials: Discord bot token, Telegram token, etc.

---

## Quick Path

1. Clone repo → customize `fly.toml`
2. Create app + volume → set secrets
3. Deploy with `fly deploy`
4. SSH in to create config or use Control UI

---

## Setup Steps

### 1. Create the Fly app

```bash
# Clone the repo
git clone https://github.com/openclaw/openclaw.git
cd openclaw

# Create a new Fly app (pick your own name)
fly apps create my-openclaw

# Create a persistent volume (1 GB is usually enough)
fly volumes create openclaw_data --size 1 --region iad
```

Region options: `lhr` (London), `iad` (Virginia), `sjc` (San Jose).

### 2. Configure `fly.toml`

Edit `fly.toml` to match your app name and requirements:

```toml
app = "my-openclaw"  # Your app name
primary_region = "iad"

[build]
  dockerfile = "Dockerfile"

[env]
  NODE_ENV = "production"
  OPENCLAW_PREFER_PNPM = "1"
  OPENCLAW_STATE_DIR = "/data"
  NODE_OPTIONS = "--max-old-space-size=1536"

[processes]
  app = "node dist/index.js gateway --allow-unconfigured --port 3000 --bind lan"

[http_service]
  internal_port = 3000
  force_https = true
  auto_stop_machines = false
  auto_start_machines = true
  min_machines_running = 1
  processes = ["app"]

[[vm]]
  size = "shared-cpu-2x"
  memory = "2048mb"

[mounts]
  source = "openclaw_data"
  destination = "/data"
```

**Key settings:**

| Setting | Why |
|---------|-----|
| `--bind lan` | Binds to `0.0.0.0` so Fly's proxy can reach the gateway |
| `--allow-unconfigured` | Starts without a config file (create one after first deploy) |
| `internal_port = 3000` | Must match `--port 3000` for Fly health checks |
| `memory = "2048mb"` | 512 MB is too small; 2 GB recommended |
| `OPENCLAW_STATE_DIR = "/data"` | Persists state on the volume |

### 3. Set secrets

```bash
# Required: Gateway token (for non-loopback binding)
fly secrets set OPENCLAW_GATEWAY_TOKEN=$(openssl rand -hex 32)

# Model provider API keys
fly secrets set ANTHROPIC_API_KEY=sk-ant-...

# Optional: Other providers
fly secrets set OPENAI_API_KEY=sk-...

# Channel tokens
fly secrets set DISCORD_BOT_TOKEN=MTQ...
fly secrets set TELEGRAM_BOT_TOKEN=...
```

**Notes:**
- Non-loopback binds (`--bind lan`) require a valid `OPENCLAW_GATEWAY_TOKEN`.
- Prefer env vars over config file for all secrets. This keeps secrets out of `openclaw.json`.

### 4. Deploy

```bash
fly deploy
```

First deploy builds the Docker image (~2-3 minutes). Subsequent deploys are faster.

After deployment, verify:

```bash
fly status
fly logs
```

Look for: `[gateway] listening on ws://0.0.0.0:3000 (PID xxx)`

### 5. Create config via SSH

```bash
fly ssh console
```

Inside the container:

```bash
mkdir -p /data
cat > /data/openclaw.json << 'EOF'
{
  "agents": {
    "defaults": {
      "model": { "primary": "anthropic/claude-opus-4-6" }
    }
  },
  "channels": {
    "telegram": {
      "botToken": "${TELEGRAM_BOT_TOKEN}",
      "dmPolicy": "pairing"
    }
  }
}
EOF
```

Then restart:

```bash
fly machine restart
```

---

## Private Deployment (Hardened)

For no public IP, use `fly.private.toml` (available in the repo). This routes all traffic through Fly's WireGuard mesh — accessible via `fly proxy` or Tailscale.

---

## Monitoring

```bash
fly logs              # Tail logs
fly status            # Machine status
fly ssh console       # Drop into the container
fly volumes list      # Check volume status
```

---

## Updating

```bash
fly deploy
```

State persists on the volume across deploys.
