# Synology Chat Channel

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/synology-chat.md (2026-04-07)

---

## Overview

Synology Chat is a self-hosted team messaging application included in DSM. OpenClaw integrates via Synology Chat's incoming and outgoing webhook system. The plugin is bundled in current OpenClaw releases; no separate install is needed.

---

## Prerequisites

- Synology NAS running DSM 7.x with Synology Chat installed
- OpenClaw gateway accessible from your NAS (Tailscale recommended)
- Admin access to create Synology Chat integrations

---

## Setup

### 1. Create Webhooks in Synology Chat

In Synology Chat → Main Menu → Integration:

1. **Incoming webhook** — OpenClaw will POST replies here. Copy the URL.
2. **Outgoing webhook** — Configure it to POST to your OpenClaw endpoint:
   ```
   https://your-gateway-host/webhook/synology
   ```
   Set the trigger word to `@openclaw` or leave blank for all messages.

### 2. Add the Channel

```bash
openclaw channels add \
  --channel synology-chat \
  --token YOUR_INCOMING_WEBHOOK_TOKEN \
  --url https://your.synology.chat/webapi/entry.cgi/...
```

Or configure in `openclaw.json`:

```json5
{
  channels: {
    "synology-chat": {
      enabled: true,
      token: "your-incoming-webhook-token",
      webhookUrl: "https://your.synology.chat/webapi/entry.cgi/...",
      dmPolicy: "pairing",           // "open" | "pairing" | "disabled"
      allowlist: ["123456", "789012"] // Synology user IDs (recommended)
    }
  }
}
```

### 3. Restart the Gateway

```bash
openclaw restart
```

### 4. Test

Send a direct message to your bot user in Synology Chat.

---

## Access Control

| Mode | Behavior |
|------|----------|
| `allowlist` (recommended) | Only listed Synology user IDs can send messages. Empty allowlist causes startup failure. |
| `open` | Any sender can interact |
| `disabled` | Block all DMs |

Allowlist entries are **numeric Synology user IDs**, not usernames.

---

## Multi-Account Support

Run multiple Synology Chat bots with isolated sessions:

```json5
{
  channels: {
    "synology-chat": {
      enabled: true,
      accounts: {
        "personal-nas": {
          token: "token-a",
          webhookUrl: "https://nas-a.example.com/...",
          allowlist: ["100"]
        },
        "work-nas": {
          token: "token-b",
          webhookUrl: "https://nas-b.example.com/...",
          allowlist: ["200", "201"]
        }
      }
    }
  }
}
```

Each account has its own webhook path, token, and access policy. Sessions are isolated per account and user ID.

---

## Authentication Methods

Incoming webhook tokens are accepted from multiple sources (priority order):

1. Request body (`token` field)
2. Query parameter (`?token=`)
3. Headers: `x-synology-token`, `x-webhook-token`, `x-openclaw-token`, or `Authorization: Bearer <token>`

---

## Sending Outbound Messages

```bash
openclaw message send \
  --channel synology-chat \
  --target 123456 \
  --text "Hello from OpenClaw"
```

Target is the numeric Synology user ID.

---

## Security Notes

- Keep tokens secret; rotate them from the Synology Chat integration settings
- Use HTTPS for the webhook endpoint (Tailscale HTTPS or public TLS)
- OpenClaw uses constant-time token comparison to prevent timing attacks
- Disable SSL verification only if using self-signed certs that you explicitly trust
- For legacy setups: avoid username-based routing where possible

---

## Related

- [Channel Configuration](channel-configuration.md)
- [Channel Routing](channel-routing.md)
- [Tailscale Integration](../03-optimal-setups/tailscale-integration.md)
- [Security Hardening](../04-security/hardening-guide.md)
