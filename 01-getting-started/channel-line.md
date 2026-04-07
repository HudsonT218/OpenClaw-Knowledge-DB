# LINE Channel

**Last Updated**: 2026-04-07 (Session 17 — webhook setup, access control, Flex messages, ACP)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/line.md (2026-04-07)

---

## Overview

LINE connects to OpenClaw via the LINE Messaging API. The plugin runs as a webhook receiver on the gateway and uses your channel access token + channel secret for authentication.

**Supported:** Direct messages, group chats, media, locations, Flex messages, template messages, and quick replies.
**Not supported:** Reactions, threads.

---

## Plugin Setup

LINE ships as a **bundled plugin** in current OpenClaw releases — no separate install needed.

```bash
# Manual install (older builds or custom installs)
openclaw plugins install @openclaw/line

# Local checkout
openclaw plugins install ./path/to/local/line-plugin
```

---

## Setup Steps

1. Create a LINE Developers account and open the Console: https://developers.line.biz/console/
2. Create (or pick) a Provider and add a **Messaging API** channel
3. Copy the **Channel access token** and **Channel secret** from the channel settings
4. Enable **Use webhook** in the Messaging API settings
5. Set the webhook URL to your gateway endpoint (HTTPS required):
   ```
   https://gateway-host/line/webhook
   ```
   The gateway responds to LINE's webhook verification (GET) and inbound events (POST).

To use a custom path:
```json5
{
  channels: {
    line: {
      webhookPath: "/line/custom-path",
    },
  },
}
```

**Security note:** LINE signature verification is body-dependent (HMAC over the raw body). OpenClaw applies strict pre-auth body limits and timeout before verification. Upstream middleware-transformed body values are ignored for signature-integrity safety.

---

## Minimal Config

```json5
{
  channels: {
    line: {
      enabled: true,
      channelAccessToken: "LINE_CHANNEL_ACCESS_TOKEN",
      channelSecret: "LINE_CHANNEL_SECRET",
      dmPolicy: "pairing",
    },
  },
}
```

**Env vars (default account only):**
- `LINE_CHANNEL_ACCESS_TOKEN`
- `LINE_CHANNEL_SECRET`

**File-based credentials:**
```json5
{
  channels: {
    line: {
      tokenFile: "/path/to/line-token.txt",
      secretFile: "/path/to/line-secret.txt",
    },
  },
}
```
`tokenFile` and `secretFile` must point to regular files. Symlinks are rejected.

---

## Multi-Account

```json5
{
  channels: {
    line: {
      accounts: {
        marketing: {
          channelAccessToken: "...",
          channelSecret: "...",
          webhookPath: "/line/marketing",
        },
        support: {
          channelAccessToken: "...",
          channelSecret: "...",
          webhookPath: "/line/support",
        },
      },
    },
  },
}
```

---

## Access Control

Direct messages default to pairing. Unknown senders receive a pairing code and their messages are ignored until approved.

```bash
openclaw pairing list line
openclaw pairing approve line <CODE>
```

### Policies and Allowlists

| Config | Description |
|--------|-------------|
| `channels.line.dmPolicy` | `pairing` \| `allowlist` \| `open` \| `disabled` |
| `channels.line.allowFrom` | Allowlisted LINE user IDs for DMs |
| `channels.line.groupPolicy` | `allowlist` \| `open` \| `disabled` |
| `channels.line.groupAllowFrom` | Allowlisted LINE user IDs for groups |
| `channels.line.groups.<groupId>.allowFrom` | Per-group override |

**LINE ID formats (case-sensitive):**
- User: `U` + 32 hex chars
- Group: `C` + 32 hex chars
- Room: `R` + 32 hex chars

**Note:** If `channels.line` is completely missing, runtime falls back to `groupPolicy="allowlist"` for group checks (even if `channels.defaults.groupPolicy` is set).

---

## Message Behavior

- Text chunked at **5000 characters**
- Markdown formatting stripped; code blocks and tables converted to Flex cards when possible
- Streaming responses are buffered; LINE receives full chunks with a loading animation while the agent works
- Media downloads capped by `channels.line.mediaMaxMb` (default: 10)

---

## Rich Messages (channelData)

Use `channelData.line` to send quick replies, locations, Flex cards, or template messages:

```json5
{
  text: "Here you go",
  channelData: {
    line: {
      quickReplies: ["Status", "Help"],
      location: {
        title: "Office",
        address: "123 Main St",
        latitude: 35.681236,
        longitude: 139.767125,
      },
      flexMessage: {
        altText: "Status card",
        contents: {
          /* LINE Flex Message payload */
        },
      },
      templateMessage: {
        type: "confirm",
        text: "Proceed?",
        confirmLabel: "Yes",
        confirmData: "yes",
        cancelLabel: "No",
        cancelData: "no",
      },
    },
  },
}
```

**Card command shortcut:**
```
/card info "Welcome" "Thanks for joining!"
```

---

## Outbound Media

The LINE plugin supports sending images, videos, and audio files:
- **Images**: sent as LINE image messages with automatic preview generation
- **Videos**: sent with explicit preview and content-type handling
- **Audio**: sent as LINE audio messages
- Generic media sends fall back to image-only route when LINE-specific path is unavailable

---

## ACP Support

LINE supports ACP (Agent Communication Protocol) conversation bindings:
```
/acp spawn <agent> --bind here
```

Binds the current LINE chat to an ACP session without creating a child thread.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Webhook verification fails | Ensure webhook URL is HTTPS and `channelSecret` matches the LINE console |
| No inbound events | Confirm webhook path matches `channels.line.webhookPath` and gateway is reachable from LINE |
| Media download errors | Raise `channels.line.mediaMaxMb` if media exceeds the default 10MB limit |

---

## Related Topics

- [Channels Overview](channel-configuration.md) — all supported channels
- [Channel Routing](channel-routing.md) — session routing for messages
- [Broadcast Groups](broadcast-groups.md) — multi-agent delivery strategies
- [Security Hardening](../04-security/security-hardening.md) — access model
