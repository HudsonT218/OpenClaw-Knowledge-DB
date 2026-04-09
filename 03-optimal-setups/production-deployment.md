# Production Deployment Patterns

**Last Updated**: 2026-04-08
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/gateway/multiple-gateways
- https://docs.openclaw.ai/gateway/configuration
- https://github.com/jarvisapollo/openclaw-cluster
- https://github.com/OpenClaw-rocks/openclaw-operator
- https://github.com/bfzli/clawhost

## Overview

OpenClaw's Gateway is a single-process service. The official architecture recommends one Gateway per host, but community patterns have emerged for multi-instance, high-availability, and clustered deployments. This page covers production patterns from single-VPS hardening through Kubernetes operator deployments.

---

## Single-Instance Production Hardening

Before exploring multi-instance patterns, ensure your single instance is production-grade.

### Recommended Production Checklist

- [ ] Bind to loopback (`127.0.0.1`) behind a reverse proxy
- [ ] Enable HTTPS with Let's Encrypt (Caddy recommended)
- [ ] Set `gateway.token` authentication
- [ ] Enable session maintenance enforcement
- [ ] Configure logging with rotation
- [ ] Set up health monitoring
- [ ] Enable heartbeat health checks
- [ ] Schedule regular backups of `~/.openclaw/`

### Recommended Gateway Config for Production

```json5
{
  gateway: {
    port: 18789,
    host: "127.0.0.1",
    token: "$OPENCLAW_GATEWAY_TOKEN",
    logLevel: "info",
  },
  session: {
    maintenance: {
      mode: "enforce",
      pruneAfter: "30d",
      maxEntries: 10000,
    },
  },
}
```

---

## Multiple Gateways on One Host

Running two Gateway instances on the same machine is supported — useful for isolation, rescue bots, or staging/production separation.

### Key Isolation Requirements

Every Gateway instance must have unique:

| Resource | How to Isolate |
|----------|----------------|
| Config file | `OPENCLAW_CONFIG_PATH` environment variable |
| State directory | `OPENCLAW_STATE_DIR` environment variable |
| Agent workspace | `agents.defaults.workspace` in config |
| Port | Minimum 20-port spacing recommended |
| Browser CDP port | Per-instance CDP ranges |

> **Warning:** Sharing any of these between instances causes config races, port conflicts, and data corruption.

### Using Profiles (Recommended)

The `--profile` flag automatically scopes all config and state:

```bash
# Primary instance
openclaw --profile main gateway --port 18789

# Rescue/debug instance
openclaw --profile rescue gateway --port 19001
```

Profile names suffix all service names — no manual path overrides needed.

### Primary + Rescue Pattern

Common pattern: keep a second "rescue bot" running on a separate port so you can debug or reconfigure the primary when it's misbehaving:

```bash
# In /etc/systemd/system/openclaw-main.service
ExecStart=openclaw --profile main gateway

# In /etc/systemd/system/openclaw-rescue.service
ExecStart=openclaw --profile rescue gateway --port 19001
```

---

## Blue/Green Deployments

For zero-downtime upgrades, use a two-profile approach behind a reverse proxy:

```
Caddy/nginx → routes to :18789 (blue) or :19001 (green) based on upstream health
```

### Blue/Green Upgrade Procedure

1. Deploy new version to `rescue` (green) profile: `openclaw --profile rescue gateway --port 19001`
2. Verify health: `curl http://localhost:19001/api/status`
3. Switch proxy upstream from `18789` to `19001`
4. Monitor for 5–10 minutes
5. Stop old (blue) instance: `systemctl stop openclaw-main`
6. Rename profiles: make `rescue` the new `main`

> **Important:** Session data is profile-scoped. Users' active sessions in the blue instance will not transfer. For smooth transitions, schedule maintenance windows or accept that active sessions will reset.

---

## Docker Cluster Pattern (Community)

The [openclaw-cluster](https://github.com/jarvisapollo/openclaw-cluster) project demonstrates a production-grade 24-bot cluster with:

- Optional load balancer at ingress
- 24 independent agent instances
- Shared Redis (caching/session coordination)
- Shared PostgreSQL (coordination state)
- Shared Ollama (local inference)
- Grafana + Prometheus observability

### Architecture Diagram

```
         [Load Balancer / nginx]
                  │
        ┌─────────┼─────────┐
   [bot-1]    [bot-2]   [bot-N]
        └─────────┬─────────┘
             [Redis]
           [PostgreSQL]
             [Ollama]
         [Prometheus/Grafana]
```

### Security Practices in This Pattern

- Non-root execution (UID 65532)
- Distroless/Chainguard base images
- Automated Trivy + Grype scanning
- Docker secrets for credentials (never environment variables in compose)
- Read-only filesystems where applicable

### Core Startup

```bash
# 1. Auth to GHCR
echo $GHCR_TOKEN | docker login ghcr.io -u $GHCR_USER --password-stdin

# 2. Deploy shared services
docker compose up -d redis postgres ollama

# 3. Onboard bots
./scripts/clawdbot-onboard.sh

# 4. Scale to N workers
docker compose up -d --scale bot=12
```

---

## Kubernetes Operator (Community)

The [openclaw-operator](https://github.com/OpenClaw-rocks/openclaw-operator) provides a Kubernetes-native operator for production deployments using a custom `OpenClawInstance` CRD.

### What the Operator Manages

- Deployment (pod spec, resource limits)
- Service (ClusterIP for internal access)
- PersistentVolumeClaim (agent workspace)
- ConfigMap (non-secret config)
- Secret (API keys, tokens)
- Health monitoring and restarts
- Config rollouts without full pod restarts

### Sample OpenClawInstance Resource

```yaml
apiVersion: openclaw.rocks/v1alpha1
kind: OpenClawInstance
metadata:
  name: my-openclaw
  namespace: ai-agents
spec:
  version: "2026.4.8"
  agents:
    - id: main
      model:
        primary: "anthropic/claude-sonnet-4-6"
  channels:
    telegram:
      token: "$(TELEGRAM_BOT_TOKEN)"
  resources:
    requests:
      memory: "512Mi"
      cpu: "250m"
    limits:
      memory: "2Gi"
      cpu: "2"
  storage:
    workspace: "10Gi"
```

### vs. Manual Kustomize Deployment

| Feature | Manual Kustomize | Operator |
|---------|-----------------|---------|
| Config rolling updates | Manual redeploy | Automatic |
| Health management | Kubernetes default | Enhanced with OpenClaw health checks |
| Secret rotation | Manual | Operator-managed |
| Multi-instance | Manual duplication | CRD per instance |
| Learning curve | Low | Medium (needs K8s operator knowledge) |

---

## One-Click VPS Hosting (ClawHost)

[ClawHost](https://github.com/bfzli/clawhost) is an open-source tool that provisions a production OpenClaw instance on a VPS in under one minute:

- Provisions VPS (DigitalOcean, Hetzner, Vultr)
- Configures DNS
- Sets up SSL/TLS with Let's Encrypt
- Configures firewall
- Installs and starts OpenClaw

```bash
npx clawhost deploy --provider digitalocean --region nyc1
```

Good for solo users who want a reliable non-local deployment without managing Kubernetes.

---

## High Availability Considerations

OpenClaw is not designed as a distributed system. True HA (multiple active instances serving the same bot identity) is not officially supported because:

- Session state is local to each Gateway process
- Auth profile rotation uses per-session stickiness
- Channel connections (Telegram, Discord, etc.) register one webhook per bot token

### Practical HA Strategy

| Concern | Recommended Approach |
|---------|---------------------|
| Instance failure recovery | `systemd` with `Restart=always` + rescue bot profile |
| Upgrade without downtime | Blue/green with proxy switching |
| Data durability | Regular backup of `~/.openclaw/` to object storage |
| Multi-region | Run independent OpenClaw instances per region with separate bot identities |

### systemd Production Service

```ini
[Unit]
Description=OpenClaw Gateway
After=network.target

[Service]
Type=simple
User=openclaw
ExecStart=/usr/local/bin/openclaw gateway
Restart=always
RestartSec=5
Environment="NODE_ENV=production"
EnvironmentFile=/etc/openclaw/env

[Install]
WantedBy=multi-user.target
```

---

## Monitoring in Production

Minimum monitoring stack for production:

```bash
# Health endpoint (unauthenticated)
curl http://localhost:18789/api/status

# Prometheus metrics scrape (if metrics plugin enabled)
curl http://localhost:18789/metrics

# Log-based alerting
journalctl -u openclaw -f | grep -i "ERROR\|FATAL\|crash"
```

See [monitoring-and-observability.md](monitoring-and-observability.md) for full observability setup.

---

## Related Topics

- [kubernetes-deployment.md](../01-getting-started/kubernetes-deployment.md) — Official Kubernetes setup with Kustomize
- [docker-deployment.md](../01-getting-started/docker-deployment.md) — Docker basics
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Security checklist
- [monitoring-and-observability.md](monitoring-and-observability.md) — Metrics and alerting
- [backup-and-recovery.md](backup-and-recovery.md) — Backup strategies
