# Deploy on Northflank

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/northflank.md (2026-04-07)

---

## Overview

Deploy OpenClaw on Northflank using a one-click template. This is the easiest "no terminal on the server" deployment path — Northflank runs the Gateway for you with persistent storage and a public URL.

**Best for:** Users who want a managed cloud deployment with minimal setup and no server administration.

---

## Quick Deploy (No Terminal Required)

1. Click **[Deploy OpenClaw](https://northflank.com/stacks/deploy-openclaw)** to open the template.
2. Create a [Northflank account](https://app.northflank.com/signup) if you don't have one.
3. Click **Deploy OpenClaw now**.
4. Set the required environment variable: `OPENCLAW_GATEWAY_TOKEN` — use a strong, random value (this is your access credential).
5. Click **Deploy stack** to build and run the OpenClaw template.
6. Wait for the deployment to complete, then click **View resources**.
7. Open the OpenClaw service.
8. Access the Control UI at the public OpenClaw URL at `/openclaw`.

### Connecting to the Control UI

Connect using your configured credential:
- If using the default template: use the `OPENCLAW_GATEWAY_TOKEN` value you set in step 4.
- If you replaced it with password auth: use that password instead.

---

## What You Get

| Feature | Details |
|---------|---------|
| Hosted Gateway + Control UI | Fully managed, publicly accessible |
| Persistent storage | Northflank Volume mounted at `/data` |
| State persistence | `openclaw.json`, auth profiles, channel/provider state, sessions, and workspace survive redeploys |
| Automatic HTTPS | Northflank provides TLS for the public URL |

---

## Connect a Channel

After deploying, set up a messaging channel via the Control UI at `/openclaw` or run:

```bash
openclaw onboard
```

via SSH (if SSH access is configured in Northflank).

**Fastest channels to set up:**
- [Telegram](./channel-telegram.md) — just a bot token
- [Discord](./channel-discord.md)
- [Browse all channels](./channel-configuration.md)

---

## Updating OpenClaw

To update to a new OpenClaw version:
1. Trigger a redeploy in the Northflank dashboard.
2. Northflank pulls the latest image and redeploys.
3. Persistent state is preserved via the `/data` volume.

---

## Next Steps

- [Configure channels](./channel-configuration.md)
- [Gateway configuration](../03-optimal-setups/gateway-configuration.md)
- [Updating OpenClaw](./version-history.md)

---

## Comparison with Other Cloud Deployments

| Platform | Ease | Cost | Notes |
|----------|------|------|-------|
| Northflank | Easiest (one-click) | Paid tiers | No terminal needed, managed |
| Railway | Easy | Paid tiers | Similar one-click experience |
| Render | Easy | Free tier available | Free tier resets state on deploy |
| Fly.io | Moderate | Paid tiers | More control, persistent volume |
| DigitalOcean | Moderate | Paid | Droplet-based, full control |
| GCP / Azure | Advanced | Pay-as-you-go | Most control, most setup |
