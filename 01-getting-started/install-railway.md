# Railway Deployment

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/railway.md

---

## Overview

Deploy OpenClaw on Railway with a one-click template and access it through the web Control UI. Railway runs the Gateway for you — the easiest "no terminal on the server" path.

---

## Quick Checklist

1. Click **Deploy on Railway** (below)
2. Add a **Volume** mounted at `/data`
3. Set required **Variables** (at minimum: `OPENCLAW_GATEWAY_PORT` and `OPENCLAW_GATEWAY_TOKEN`)
4. Enable **HTTP Proxy** on port `8080`
5. Open `https://<your-railway-domain>/openclaw` and connect using the configured shared secret

---

## One-Click Deploy

Visit the Railway template: https://railway.com/deploy/clawdbot-railway-template

After deploy, find your public URL in **Railway → your service → Settings → Domains**.

Then open:
- `https://<your-railway-domain>/openclaw` — Control UI

---

## What You Get

- Hosted OpenClaw Gateway + Control UI
- Persistent storage via Railway Volume (`/data`) so `openclaw.json`, per-agent `auth-profiles.json`, channel/provider state, sessions, and workspace survive redeploys

---

## Required Railway Settings

### Public Networking

Enable **HTTP Proxy** for the service:
- Port: `8080`

### Volume (Required)

Attach a volume mounted at:
- `/data`

### Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `OPENCLAW_GATEWAY_PORT` | Yes | Must be `8080` (must match the port in Public Networking) |
| `OPENCLAW_GATEWAY_TOKEN` | Yes | Admin secret token — treat as sensitive |
| `OPENCLAW_STATE_DIR` | Recommended | Set to `/data/.openclaw` |
| `OPENCLAW_WORKSPACE_DIR` | Recommended | Set to `/data/workspace` |

---

## Blueprint Overview

Railway Blueprints define your infrastructure as YAML. The `render.yaml`-equivalent for OpenClaw on Railway is auto-applied:

```yaml
services:
  - type: web
    name: openclaw
    runtime: docker
    plan: starter
    healthCheckPath: /health
    envVars:
      - key: OPENCLAW_GATEWAY_PORT
        value: "8080"
      - key: OPENCLAW_STATE_DIR
        value: /data/.openclaw
      - key: OPENCLAW_WORKSPACE_DIR
        value: /data/workspace
      - key: OPENCLAW_GATEWAY_TOKEN
        generateValue: true   # auto-generates a secure token
    disk:
      name: openclaw-data
      mountPath: /data
      sizeGB: 1
```

---

## Connect a Channel

Use the Control UI at `/openclaw` or run `openclaw onboard` via Railway's shell for channel setup:

- [Telegram](channel-configuration.md) — fastest, just a bot token
- [Discord](channel-configuration.md)
- [All channels](channel-configuration.md)

---

## Backups and Migration

Export your state, config, auth profiles, and workspace:

```bash
openclaw backup create
```

This creates a portable backup archive. See `openclaw backup --help` for details.

---

## Next Steps

- Set up messaging channels: [Channel Configuration](channel-configuration.md)
- Configure the Gateway: [Gateway Configuration Examples](../03-optimal-setups/gateway-configuration-examples.md)
- Keep OpenClaw up to date: `openclaw update`

---

## Related Documents

- [Install Render](install-render.md)
- [Install DigitalOcean](install-digitalocean.md)
- [Install Kubernetes](install-kubernetes.md)
- [Docker Deployment](docker-deployment.md)
