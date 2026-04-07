# Render Deployment

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/render.md

---

## Overview

Deploy OpenClaw on Render using Infrastructure as Code. The included `render.yaml` Blueprint defines your entire stack declaratively — deploy with a single click and version your infrastructure alongside your code.

---

## Prerequisites

- A [Render account](https://render.com) (free tier available)
- An API key from your preferred [model provider](../06-models/providers-reference.md)

---

## Deploy with a Render Blueprint

Click: **[Deploy to Render](https://render.com/deploy?repo=https://github.com/openclaw/openclaw)**

This will:
1. Create a new Render service from the `render.yaml` Blueprint
2. Build the Docker image and deploy

Once deployed, your service URL: `https://<service-name>.onrender.com`

---

## Render Plan Options

| Plan | Spin-down | Disk | Best for |
|------|-----------|------|---------|
| Free | After 15 min idle | Not available | Testing, demos |
| Starter | Never | 1GB+ | Personal use, small teams |
| Standard+ | Never | 1GB+ | Production, multiple channels |

> **Note:** The Blueprint defaults to `starter`. For free tier, change `plan: free` in your fork's `render.yaml` (no persistent disk = state resets on each deploy).

---

## Blueprint Reference

The `render.yaml` in the repo configures everything needed:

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
        generateValue: true    # auto-generates a cryptographically secure value
    disk:
      name: openclaw-data
      mountPath: /data
      sizeGB: 1
```

| Feature | Purpose |
|---------|---------|
| `runtime: docker` | Builds from the repo's Dockerfile |
| `healthCheckPath` | Render monitors `/health` and restarts unhealthy instances |
| `generateValue: true` | Auto-generates a cryptographically secure value |
| `disk` | Persistent storage that survives redeploys |

---

## After Deployment

### Access the Control UI

Available at `https://<your-service>.onrender.com/`.

Connect using `OPENCLAW_GATEWAY_TOKEN` (find it in **Dashboard → your service → Environment**).

---

## Render Dashboard Features

| Feature | Location |
|---------|---------|
| **Logs** | Dashboard → your service → Logs (build, deploy, and runtime logs) |
| **Shell access** | Dashboard → your service → Shell |
| **Environment variables** | Dashboard → your service → Environment (changes trigger auto-redeploy) |

---

## Custom Domain

1. Go to **Dashboard → your service → Settings → Custom Domains**
2. Add your domain
3. Configure DNS as instructed (CNAME to `*.onrender.com`)
4. Render provisions a TLS certificate automatically

---

## Scaling

- **Vertical**: Change the plan to get more CPU/RAM
- **Horizontal**: Increase instance count (Standard plan and above)

For OpenClaw, vertical scaling is usually sufficient. Horizontal scaling requires sticky sessions or external state management.

---

## Backups and Migration

In the Render Dashboard shell:

```bash
openclaw backup create
```

Creates a portable backup archive with OpenClaw state plus configured workspace.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Service will not start | Check deploy logs in Dashboard. Common causes: missing `OPENCLAW_GATEWAY_TOKEN`, or port mismatch (ensure `OPENCLAW_GATEWAY_PORT=8080`) |
| Slow cold starts (free tier) | Free tier services spin down after 15 min. Upgrade to Starter plan for always-on. |
| Data loss after redeploy | Free tier has no persistent disk. Upgrade to paid plan or regularly export: `openclaw backup create` |
| Health check failures | Render expects 200 from `/health` within 30 seconds. Check build logs and try running `docker build && docker run` locally |

---

## Related Documents

- [Install Railway](install-railway.md)
- [Install DigitalOcean](install-digitalocean.md)
- [Install Kubernetes](install-kubernetes.md)
- [Docker Deployment](docker-deployment.md)
- [Gateway Configuration Examples](../03-optimal-setups/gateway-configuration-examples.md)
