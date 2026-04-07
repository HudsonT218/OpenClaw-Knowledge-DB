# Docker VM Runtime (Building Custom Images)

**Last Updated**: 2026-04-07 (Session 30)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/docker-vm-runtime.md

## Overview

This guide covers deploying OpenClaw on VM-based Docker installations (GCP, Hetzner, DigitalOcean, etc.) where you need to bundle external binaries into the container image rather than installing them at runtime.

> **Critical principle**: "Installing binaries inside a running container is a trap" — runtime installations are lost on every container restart. All external binaries must be built into the Docker image.

---

## Why Custom Images?

The standard `openclaw/gateway` Docker image includes the OpenClaw gateway and Node.js runtime, but **does not** include third-party CLI tools used by integrations such as:

- `gog` — Gmail access CLI
- `goplaces` — Google Places CLI
- `wacli` — WhatsApp CLI

These must be added in a custom `Dockerfile` that extends the base image.

---

## Binary Installation Pattern

```dockerfile
FROM openclaw/gateway:latest

# Install gog (Gmail access)
RUN curl -fsSL https://github.com/openclaw/gog/releases/latest/download/gog-linux-x86_64.tar.gz \
    | tar -xz -C /usr/local/bin/

# Install goplaces (Google Places)
RUN curl -fsSL https://github.com/openclaw/goplaces/releases/latest/download/goplaces-linux-x86_64.tar.gz \
    | tar -xz -C /usr/local/bin/

# Install wacli (WhatsApp CLI)
RUN curl -fsSL https://github.com/openclaw/wacli/releases/latest/download/wacli-linux-x86_64.tar.gz \
    | tar -xz -C /usr/local/bin/
```

> **ARM note**: The examples above use `x86_64` URLs. For ARM-based VMs (e.g., Ampere on Oracle, Graviton on AWS), use the `arm64` release variants from each tool's GitHub release page.

---

## Deployment Commands

```bash
# Build the custom image
docker compose build

# Start the gateway container in detached mode
docker compose up -d openclaw-gateway

# Verify binaries are present
docker compose exec openclaw-gateway which gog goplaces wacli

# Check gateway logs
docker compose logs -f openclaw-gateway
```

The gateway should show a WebSocket listener on port `18789` in the logs.

---

## Persistence Architecture

State management requires **host volume mounts** for all persistent data. The container image holds the runtime; the host holds the state:

| Volume | Contents | Mount Type |
|--------|---------|-----------|
| `~/.openclaw/openclaw.json` | Main config | File mount |
| `~/.openclaw/.env` | API keys and secrets | File mount |
| `~/.openclaw/credentials/` | Auth profiles (Telegram, etc.) | Directory mount |
| `~/.openclaw/agents/` | Agent workspaces and memory | Directory mount |
| `~/.openclaw/skills/` | Custom skills | Directory mount |
| `~/.openclaw/channels/whatsapp/` | WhatsApp session data | Directory mount |
| `~/.openclaw/credentials/gmail/` | Gmail keyring | Directory mount |

**Gmail note**: Gmail's keyring uses `GOG_KEYRING_PASSWORD` for encryption. Set this in your `.env` file.

### Example `docker-compose.yml` volume section

```yaml
services:
  openclaw-gateway:
    image: openclaw-custom:latest
    build: .
    ports:
      - "18789:18789"
    volumes:
      - ~/.openclaw/openclaw.json:/root/.openclaw/openclaw.json
      - ~/.openclaw/.env:/root/.openclaw/.env
      - ~/.openclaw/credentials:/root/.openclaw/credentials
      - ~/.openclaw/agents:/root/.openclaw/agents
      - ~/.openclaw/skills:/root/.openclaw/skills
    restart: unless-stopped
```

---

## Updating

```bash
# Pull latest changes
git pull

# Rebuild the image (picks up base image updates + any Dockerfile changes)
docker compose build

# Restart the container
docker compose up -d
```

---

## Platform-Specific Notes

### GCP (Google Cloud Platform)
- Use `e2-standard-2` or larger for comfortable performance
- Enable the Container-Optimized OS image for reduced surface area
- Store secrets in Secret Manager; reference via SecretRefs in config

### Hetzner
- CPX21 or higher recommended
- ARM option: CAX21 (uses `arm64` binaries)
- Use `OPENCLAW_NO_RESPAWN=1` and `NODE_COMPILE_CACHE` env vars for ARM optimization

---

## Related

- [docker-deployment.md](docker-deployment.md) — Standard Docker deployment guide
- [install-gcp.md](install-gcp.md) — GCP-specific deployment
- [install-hetzner.md](install-hetzner.md) — Hetzner deployment
- [secrets-management.md](../04-security/secrets-management.md) — SecretRef configuration
