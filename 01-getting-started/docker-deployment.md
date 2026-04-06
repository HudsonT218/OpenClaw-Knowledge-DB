# Docker and Container Deployment

**Last Updated**: 2026-04-06
**Confidence**: Community-reported + Unconfirmed (official Docker docs not yet scraped)
**Sources**:
- https://docs.openclaw.ai/install/docker (pending scrape)
- https://docs.openclaw.ai/install (install overview — Docker/Podman/Nix/Ansible listed)
- https://github.com/openclaw/openclaw (README install options)

## Overview

OpenClaw supports containerized deployment via Docker and Podman. This is useful for:
- Server/headless deployments
- Isolated environments
- NAS devices (Synology, QNAP, Unraid)
- Home server setups
- CI/CD environments

The official install docs list Docker and Podman as supported deployment methods alongside Nix and Ansible.

---

## Basic Docker Setup

### Quick Start

```bash
# Run OpenClaw in a container
docker run -d \
  --name openclaw \
  --restart unless-stopped \
  -p 18789:18789 \
  -v ~/.openclaw:/root/.openclaw \
  openclaw/openclaw:latest
```

### With Environment Variables

```bash
docker run -d \
  --name openclaw \
  --restart unless-stopped \
  -p 18789:18789 \
  -v ~/.openclaw:/root/.openclaw \
  -e OPENCLAW_HOME=/root/.openclaw \
  openclaw/openclaw:latest
```

---

## Docker Compose

Recommended for persistent, production-style deployments:

```yaml
# docker-compose.yml
version: "3.8"

services:
  openclaw:
    image: openclaw/openclaw:latest
    container_name: openclaw
    restart: unless-stopped
    ports:
      - "18789:18789"
    volumes:
      - ~/.openclaw:/root/.openclaw
      - ~/.openclaw/workspace:/root/.openclaw/workspace
    environment:
      - OPENCLAW_HOME=/root/.openclaw
      - NODE_ENV=production
    healthcheck:
      test: ["CMD", "openclaw", "health", "--json"]
      interval: 60s
      timeout: 10s
      retries: 3
```

Start/stop:
```bash
docker compose up -d
docker compose logs -f
docker compose down
```

---

## Volume Mounts

| Host Path | Container Path | Purpose |
|-----------|---------------|---------|
| `~/.openclaw` | `/root/.openclaw` | Config, credentials, workspace |
| `~/.openclaw/workspace` | `/root/.openclaw/workspace` | Agent workspace (can be separate) |

**Important**: The `~/.openclaw/credentials/` directory contains API keys and should be backed up separately.

---

## Podman

Podman is supported as a rootless alternative to Docker:

```bash
# Rootless Podman
podman run -d \
  --name openclaw \
  -p 18789:18789 \
  -v ~/.openclaw:/root/.openclaw:Z \
  docker.io/openclaw/openclaw:latest

# With systemd service (recommended for NAS/server)
podman generate systemd --name openclaw > ~/.config/systemd/user/openclaw.service
systemctl --user enable --now openclaw
```

---

## Reverse Proxy Configuration

When running in Docker behind a reverse proxy, expose the dashboard securely:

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
  openclaw:
    image: openclaw/openclaw:latest
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.openclaw.rule=Host(`openclaw.yourdomain.com`)"
      - "traefik.http.routers.openclaw.tls=true"
      - "traefik.http.routers.openclaw.tls.certresolver=letsencrypt"
      - "traefik.http.services.openclaw.loadbalancer.server.port=18789"
```

---

## Accessing the CLI Inside Docker

```bash
# Run CLI commands inside the container
docker exec -it openclaw openclaw status
docker exec -it openclaw openclaw models status
docker exec -it openclaw openclaw health --json

# Follow logs
docker exec -it openclaw openclaw logs --follow

# Or view Docker logs directly
docker logs -f openclaw
```

---

## NAS Deployment (Synology)

For Synology NAS with Docker package:

1. Open Synology **Docker** or **Container Manager** app
2. Search for `openclaw/openclaw` in the registry
3. Configure:
   - Port: map host `18789` to container `18789`
   - Volume: map a Synology shared folder to `/root/.openclaw`
   - Auto-restart: enabled
4. Add environment variables as needed
5. Start container
6. Access dashboard at `http://NAS-IP:18789`

For external access, use Synology's reverse proxy in **Control Panel > Application Portal**.

---

## Nix (NixOS / Home Manager) [Unconfirmed]

OpenClaw is referenced in the install docs as having Nix support:

```nix
# Unconfirmed — verify against official Nix package
{
  environment.systemPackages = [
    pkgs.openclaw
  ];
}
```

Or via home-manager:
```nix
home.packages = [ pkgs.openclaw ];
```

Check the official Nix package status at: https://search.nixos.org/packages?query=openclaw

---

## Ansible [Unconfirmed]

The install docs reference Ansible support. A community Ansible role likely exists. Check:
- https://galaxy.ansible.com (search "openclaw")
- https://github.com/openclaw/openclaw/tree/main/deploy/ansible (unconfirmed path)

---

## Troubleshooting Docker Deployments

| Problem | Fix |
|---------|-----|
| Gateway unreachable | Check `docker ps` — is container running? Check port mapping |
| Config not persisting | Verify volume mount — `~/.openclaw` host path must exist |
| Auth errors | Check `~/.openclaw/credentials/` is mounted correctly |
| Dashboard blank | Check `gateway.controlUi.allowedOrigins` if accessing remotely |
| Container restarts | View logs: `docker logs openclaw --tail 50` |

---

## Related Topics
- [installation.md](installation.md) — All install methods
- [../04-security/network-security.md](../04-security/network-security.md) — Reverse proxy setup
- [../03-optimal-setups/environment-variables.md](../03-optimal-setups/environment-variables.md) — Env vars
- [../09-faq/technical-faq.md](../09-faq/technical-faq.md) — Architecture questions
