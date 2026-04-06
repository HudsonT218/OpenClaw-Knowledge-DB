# Docker and Container Deployment

**Last Updated**: 2026-04-06 (Session 4 — rewritten from official docs)
**Confidence**: Verified (official docs scraped 2026-04-06)
**Sources**:
- https://docs.openclaw.ai/install/docker (primary — scraped directly)
- https://docs.openclaw.ai/install (install overview)

## Overview

Docker is **optional**. Use it only if you want a containerized gateway or to validate the Docker flow. Most users on their own machine should use the standard install flow instead.

**Is Docker right for me?**
- **Yes**: you want an isolated, throwaway gateway environment, or to run OpenClaw on a host without local Node.js installs.
- **No**: you're on your own machine and just want the fastest dev loop. Use the [normal install](installation.md) instead.
- **Sandbox note**: agent sandboxing also uses Docker internally, but does **not** require the full gateway to run in a container. See [Sandboxing](../04-security/sandboxing.md).

---

## Prerequisites

- Docker Desktop (or Docker Engine) + Docker Compose v2
- At least **2 GB RAM** for image build (`pnpm install` may be OOM-killed on 1 GB hosts with exit 137)
- Enough disk for images and logs
- If running on a VPS/public host, review [Security hardening](../04-security/hardening-guide.md) and the Docker `DOCKER-USER` firewall policy

---

## Containerized Gateway Setup

### Step 1: Build the Image

From the repo root, run the setup script:

```bash
./scripts/docker/setup.sh
```

To use a pre-built image instead of building locally:

```bash
export OPENCLAW_IMAGE="ghcr.io/openclaw/openclaw:latest"
./scripts/docker/setup.sh
```

Pre-built images are published at the [GitHub Container Registry](https://github.com/openclaw/openclaw/pkgs/container/openclaw). Common tags: `main`, `latest`, `<version>` (e.g. `2026.2.26`).

### Step 2: Complete Onboarding

The setup script runs onboarding automatically. It will:
- Prompt for provider API keys
- Generate a gateway token and write it to `.env`
- Start the gateway via Docker Compose

> **Important**: Pre-start onboarding and config writes run through `openclaw-gateway` directly (not `openclaw-cli`). Use `openclaw-cli` only for commands after the gateway container is already running.

### Step 3: Open the Control UI

Open `http://127.0.0.1:18789/` in your browser and paste the configured shared secret into Settings. The setup script writes a token to `.env` by default.

If you need the URL again:

```bash
docker compose run --rm openclaw-cli dashboard --no-open
```

### Step 4: Configure Channels (Optional)

Use the CLI container to add messaging channels:

```bash
# WhatsApp (QR pairing)
docker compose run --rm openclaw-cli channels login

# Telegram
docker compose run --rm openclaw-cli channels add --channel telegram --token "<token>"

# Discord
docker compose run --rm openclaw-cli channels add --channel discord --token "<token>"
```

---

## Manual Flow

If you prefer to run each step yourself instead of using the setup script:

```bash
docker build -t openclaw:local -f Dockerfile .
docker compose run --rm --no-deps --entrypoint node openclaw-gateway \
  dist/index.js onboard --mode local --no-install-daemon
docker compose run --rm --no-deps --entrypoint node openclaw-gateway \
  dist/index.js config set --batch-json '[{"path":"gateway.mode","value":"local"},{"path":"gateway.bind","value":"lan"},{"path":"gateway.controlUi.allowedOrigins","value":["http://localhost:18789","http://127.0.0.1:18789"]}]'
docker compose up -d openclaw-gateway
```

Run `docker compose` from the repo root. If you enabled `OPENCLAW_EXTRA_MOUNTS` or `OPENCLAW_HOME_VOLUME`, the setup script writes `docker-compose.extra.yml`; include it with `-f docker-compose.yml -f docker-compose.extra.yml`.

---

## Environment Variables

The setup script accepts these optional environment variables:

| Variable | Purpose |
|----------|---------|
| `OPENCLAW_IMAGE` | Use a remote image instead of building locally |
| `OPENCLAW_DOCKER_APT_PACKAGES` | Install extra apt packages during build (space-separated) |
| `OPENCLAW_EXTENSIONS` | Pre-install extension deps at build time (space-separated names) |
| `OPENCLAW_EXTRA_MOUNTS` | Extra host bind mounts (comma-separated `source:target[:opts]`) |
| `OPENCLAW_HOME_VOLUME` | Persist `/home/node` in a named Docker volume |
| `OPENCLAW_SANDBOX` | Opt in to sandbox bootstrap (`1`, `true`, `yes`, `on`) |
| `OPENCLAW_DOCKER_SOCKET` | Override Docker socket path |

---

## Health Checks

Container probe endpoints (no auth required):

```bash
curl -fsS http://127.0.0.1:18789/healthz   # liveness
curl -fsS http://127.0.0.1:18789/readyz     # readiness
```

The Docker image includes a built-in `HEALTHCHECK` that pings `/healthz`. If checks keep failing, Docker marks the container as `unhealthy` and orchestration systems can restart or replace it.

Authenticated deep health snapshot:

```bash
docker compose exec openclaw-gateway node dist/index.js health --token "$OPENCLAW_GATEWAY_TOKEN"
```

---

## LAN vs Loopback Bind Mode

`scripts/docker/setup.sh` defaults `OPENCLAW_GATEWAY_BIND=lan` so host access to `http://127.0.0.1:18789` works with Docker port publishing.

| Mode | Effect |
|------|--------|
| `lan` (default for Docker) | Host browser and host CLI can reach the published gateway port |
| `loopback` | Only processes inside the container network namespace can reach the gateway directly |

Use bind mode values in `gateway.bind` (`lan` / `loopback` / `custom` / `tailnet` / `auto`), **not** host aliases like `0.0.0.0` or `127.0.0.1`.

---

## Storage and Persistence

Docker Compose bind-mounts `OPENCLAW_CONFIG_DIR` to `/home/node/.openclaw` and `OPENCLAW_WORKSPACE_DIR` to `/home/node/.openclaw/workspace`, so those paths survive container replacement.

What lives in the mounted config directory:
- `openclaw.json` — behavior config
- `agents/<agentId>/agent/auth-profiles.json` — API keys and OAuth tokens
- `credentials/` — channel/provider state
- `workspace/` — agent workspace (MEMORY.md, skills, prompts)

---

## Agent Sandbox (Inside Docker)

To enable agent sandboxing inside a Docker deployment:

```bash
OPENCLAW_SANDBOX=1 ./scripts/docker/setup.sh
```

Or you can override the Docker socket path:
```bash
OPENCLAW_DOCKER_SOCKET=/var/run/docker.sock ./scripts/docker/setup.sh
```

This bootstraps sandbox config alongside the gateway container. The gateway itself stays on the host network; tool execution is isolated inside a nested Docker sandbox.

---

## Accessing the CLI Inside Docker

```bash
# Run CLI commands via the openclaw-cli container
docker compose run --rm openclaw-cli status
docker compose run --rm openclaw-cli health --json
docker compose run --rm openclaw-cli logs --follow

# Or exec directly into the gateway container
docker compose exec openclaw-gateway node dist/index.js gateway status
```

---

## Reverse Proxy Configuration

When running in Docker behind a reverse proxy:

### nginx

```nginx
server {
    listen 443 ssl;
    server_name openclaw.yourdomain.com;

    ssl_certificate /etc/nginx/certs/cert.pem;
    ssl_certificate_key /etc/nginx/certs/key.pem;

    location / {
        proxy_pass http://127.0.0.1:18789;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Traefik (Docker labels)

```yaml
services:
  openclaw-gateway:
    image: ghcr.io/openclaw/openclaw:latest
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.openclaw.rule=Host(`openclaw.yourdomain.com`)"
      - "traefik.http.routers.openclaw.tls=true"
      - "traefik.http.routers.openclaw.tls.certresolver=letsencrypt"
      - "traefik.http.services.openclaw.loadbalancer.server.port=18789"
```

---

## NAS Deployment (Synology, QNAP)

For NAS devices with Docker support:

1. Pull the image: `ghcr.io/openclaw/openclaw:latest`
2. Map port `18789` (host) → `18789` (container)
3. Mount a persistent volume at `/home/node/.openclaw`
4. Set `OPENCLAW_HOME_VOLUME` or bind-mount config dir
5. Use the NAS's reverse proxy for external HTTPS access
6. Access dashboard at `http://NAS-IP:18789`

For Synology: use the Container Manager app and set up the volume mount. For external access, use Synology's reverse proxy in **Control Panel → Application Portal**.

---

## Nix

Nix support is listed in the install docs. Check current status at https://search.nixos.org/packages?query=openclaw — the package availability varies by Nixpkgs channel.

```nix
# Nix flake (if available)
{
  environment.systemPackages = [ pkgs.openclaw ];
}
```

---

## Ansible

Ansible is listed as a supported deployment method. Check https://galaxy.ansible.com for community roles. Official setup automation may exist under the repo's `deploy/` directory.

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `exit 137` during build | OOM kill — need at least 2 GB RAM for `pnpm install` |
| Gateway unreachable after start | Check `gateway.bind` — use `lan` not `loopback` for Docker |
| CLI commands fail before gateway starts | Use `openclaw-gateway` container for pre-start ops, `openclaw-cli` after |
| Dashboard blank or missing auth | Check `gateway.controlUi.allowedOrigins` includes `http://127.0.0.1:18789` |
| Container marked unhealthy | `/healthz` is failing — check logs: `docker compose logs openclaw-gateway` |
| Credentials lost on restart | Verify volume mount — config dir must be bind-mounted |

---

## Related Topics
- [installation.md](installation.md) — All install methods
- [../04-security/sandboxing.md](../04-security/sandboxing.md) — Agent sandboxing with Docker
- [../04-security/network-security.md](../04-security/network-security.md) — Reverse proxy setup
- [../03-optimal-setups/environment-variables.md](../03-optimal-setups/environment-variables.md) — Env vars reference
