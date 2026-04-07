# Google Chat Channel

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/googlechat.md (2026-04-07)

---

## Overview

OpenClaw integrates with Google Chat via the Google Chat API using a service account. The bot receives messages via webhook and responds through the REST API.

**Supported:** Direct messages, group spaces, reactions, typing indicators, media attachments (up to 20MB default).

---

## Prerequisites

- Google Workspace account with Chat API access
- Google Cloud project (for service account and API setup)
- A publicly accessible webhook endpoint for the OpenClaw gateway (or selective exposure via Tailscale/reverse proxy)

---

## Quick Setup (9 Steps)

1. **Create a Google Cloud project** at [console.cloud.google.com](https://console.cloud.google.com).
2. **Enable the Chat API** in the project: APIs & Services → Library → "Google Chat API".
3. **Create a service account**: IAM & Admin → Service Accounts → Create.
4. **Generate JSON credentials**: Service Account → Keys → Add Key → JSON. Save the file.
5. **Configure the Chat app** in Google Cloud Console: APIs & Services → Google Chat API → Configuration.
   - Set the app name, avatar, and description.
   - Set connection type: **HTTP endpoint** and enter your webhook URL.
6. **Enable app status** in the Chat API configuration.
7. **Configure OpenClaw** with the service account file path (see below).
8. Restart the gateway.
9. **Add the bot to a space** or send it a DM to test.

---

## Minimal Config

```json5
{
  channels: {
    googlechat: {
      enabled: true,
      serviceAccountFile: "/etc/openclaw/google-chat-service-account.json",
      webhookPath: "/googlechat",
      dmPolicy: "pairing",
      groupPolicy: "open",
    },
  },
}
```

| Field | Description |
|-------|-------------|
| `serviceAccountFile` | Path to Google service account JSON credentials file |
| `webhookPath` | Path OpenClaw listens on for incoming Chat API events |
| `audienceType` | Bearer token audience type for webhook verification |
| `audience` | Expected audience value for webhook authentication |
| `botUser` | Bot's email address for mention detection in group spaces |
| `dmPolicy` | DM access policy: `pairing`, `allowlist`, `open`, `disabled` |
| `groupPolicy` | Group space policy: `open`, `allowlist`, `disabled` |

---

## Webhook Exposure

OpenClaw needs to receive webhook events from Google Chat. Expose only the `/googlechat` path publicly while keeping the Control UI private.

### Option 1: Tailscale Funnel (Recommended)

```bash
# Private Control UI via Tailscale Serve
tailscale serve https / http://localhost:18789

# Public webhook only via Funnel
tailscale funnel 443 /googlechat http://localhost:18789/googlechat
```

### Option 2: Caddy Reverse Proxy

```caddy
yourdomain.com {
  reverse_proxy /googlechat* localhost:18789
  # Do NOT proxy / (keeps Control UI private)
}
```

### Option 3: Cloudflare Tunnel

Configure ingress rules to route only `/googlechat*` paths to your OpenClaw instance.

---

## Authentication & Verification

Google Chat signs webhook requests with bearer tokens. OpenClaw verifies these tokens against the configured `audienceType` and `audience` values to ensure requests are legitimate.

---

## Session Routing

Sessions are keyed by space type:
- **Direct messages** → routed to the main agent session
- **Group spaces** → isolated session per space

By default, groups require `@bot-mention` to activate the agent. Configure with `groupPolicy: "open"` to respond to all messages.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| "405 Method Not Allowed" | Check that `googlechat` channel is enabled, plugin is not disabled, and gateway was restarted after config change |
| Webhook not received | Verify the webhook URL in Google Chat API configuration matches your exposed endpoint |
| Bot not responding in group spaces | Check `groupPolicy` setting; by default groups require @-mention |
| Media attachments not working | Confirm the gateway can reach Google APIs for attachment download |
| Service account auth failure | Verify JSON credentials file path is correct and readable by the gateway process |

---

## Diagnostic Commands

```bash
# Check channel status
openclaw channels status googlechat

# View recent channel logs
openclaw channels logs googlechat

# Verify plugin is loaded
openclaw channels capabilities googlechat
```
