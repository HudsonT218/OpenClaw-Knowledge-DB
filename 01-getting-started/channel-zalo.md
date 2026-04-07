# Zalo Channel

**Last Updated**: 2026-04-07 (Session 18 — Zalo Bot API channel: setup, capabilities, access control, webhook vs polling, config reference)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/zalo.md (2026-04-07)

---

## Overview

Zalo is a Vietnam-focused messaging app. The OpenClaw Zalo channel connects via the **Zalo Bot API** and supports 1:1 DM conversations. It ships as a **bundled plugin** in current OpenClaw releases.

**Status:** Experimental. DMs are supported. Group support was not available for Marketplace/Bot Creator bots in practice (see [Capabilities](#capabilities)).

---

## Bundled Plugin

Current packaged builds include the Zalo plugin. For older or custom installs:

```bash
openclaw plugins install @openclaw/zalo
# or from source:
openclaw plugins install ./path/to/local/zalo-plugin
```

---

## Quick Setup

1. Ensure the Zalo plugin is available.
2. Set the token via env or config.
3. Restart the gateway.
4. DM access defaults to `pairing` — approve the code on first contact.

**Minimal config:**

```json5
{
  channels: {
    zalo: {
      enabled: true,
      accounts: {
        default: {
          botToken: "12345689:abc-xyz",
          dmPolicy: "pairing",
        },
      },
    },
  },
}
```

**Env var (default account only):**
```bash
export ZALO_BOT_TOKEN="12345689:abc-xyz"
```

---

## Getting a Bot Token

1. Go to https://bot.zaloplatforms.com and sign in.
2. Create a new bot and configure settings.
3. Copy the full bot token (format: `numeric_id:secret`). For Marketplace bots, the runtime token may appear in the bot's welcome message after creation.

---

## Behavior

- Inbound messages are normalized into the shared channel envelope.
- Replies always route back to Zalo.
- Long-polling by default; webhook mode available.
- **Zalo Official Account (OA) bots** are a different Zalo product surface and may behave differently from Marketplace bots.

---

## Capabilities

Current status for **Zalo Bot Creator / Marketplace bots**:

| Feature | Status |
|---------|--------|
| Direct messages | ✅ Supported |
| Groups | ❌ Not available for Marketplace bots |
| Media (inbound images) | ⚠️ Limited — verify in your environment |
| Media (outbound images) | ⚠️ Not re-tested for Marketplace bots |
| Plain URLs in text | ✅ Supported |
| Link previews | ⚠️ Unreliable for Marketplace bots |
| Reactions | ❌ Not supported |
| Stickers | ⚠️ No agent reply for Marketplace bots |
| Voice notes / audio / video | ⚠️ No agent reply for Marketplace bots |
| File attachments | ⚠️ No agent reply for Marketplace bots |
| Threads | ❌ Not supported |
| Polls | ❌ Not supported |
| Native commands | ❌ Not supported |
| Streaming | ⚠️ Blocked (2000 char limit) |

---

## Access Control

### DMs

- Default: `dmPolicy = "pairing"`. Unknown senders receive a pairing code; messages are ignored until approved (codes expire after 1 hour).
- Approve via:
  ```bash
  openclaw pairing list zalo
  openclaw pairing approve zalo <CODE>
  ```
- `allowFrom` accepts numeric user IDs (no username lookup available).

### Groups (schema present but limited)

Group-related config keys exist in the schema but were not usable for Marketplace bots in practice. If you are using a different Zalo bot surface with verified group behavior, document that separately.

| Config | Values |
|--------|--------|
| `channels.zalo.groupPolicy` | `open \| allowlist \| disabled` (default: `allowlist`) |
| `channels.zalo.groupAllowFrom` | Sender ID allowlist; falls back to `allowFrom` when unset |

If `channels.zalo` is missing entirely, runtime falls back to `groupPolicy="allowlist"` for safety.

---

## Limits

- Outbound text chunked to **2000 characters** (Zalo API limit).
- Media capped by `channels.zalo.mediaMaxMb` (default 5 MB).
- Streaming is blocked by default (2000 char limit makes it less useful).

---

## Long-Polling vs Webhook

Default: long-polling (no public URL required).

**Webhook mode:**

```json5
{
  channels: {
    zalo: {
      webhookUrl: "https://your-gateway-host/zalo/webhook",
      webhookSecret: "my-secret",
    },
  },
}
```

Webhook requirements:
- URL must use HTTPS.
- Secret must be 8–256 characters.
- Zalo sends events with `X-Bot-Api-Secret-Token` header for verification.
- `Content-Type: application/json` (or `+json`) required.
- Duplicate events (`event_name + message_id`) are ignored for a short replay window.
- Burst traffic is rate-limited per path/source (HTTP 429 returned).

> **Note:** Long-polling (`getUpdates`) and webhook are mutually exclusive per Zalo API docs.

---

## Multi-Account

```json5
{
  channels: {
    zalo: {
      accounts: {
        primary: {
          botToken: "123:abc",
          dmPolicy: "pairing",
          name: "Main Bot",
        },
        secondary: {
          botToken: "456:def",
          dmPolicy: "allowlist",
          allowFrom: ["987654321"],
        },
      },
    },
  },
}
```

---

## Delivery Targets (CLI/Cron)

```bash
openclaw message send --channel zalo --target 123456789 --message "hello"
```

Target is a Zalo numeric chat ID.

---

## Troubleshooting

**Bot doesn't respond:**
```bash
openclaw channels status --probe
openclaw logs --follow
openclaw pairing list zalo
```

**Webhook not receiving events:**
- Ensure webhook URL uses HTTPS.
- Verify secret is 8–256 characters.
- Confirm gateway HTTP endpoint is reachable on the configured path.
- Check that long-polling is not also running.

---

## Configuration Reference

| Field | Description |
|-------|-------------|
| `channels.zalo.enabled` | Enable/disable channel startup |
| `channels.zalo.botToken` | Bot token (legacy single-account shorthand) |
| `channels.zalo.tokenFile` | Read token from regular file path (symlinks rejected) |
| `channels.zalo.dmPolicy` | `pairing \| allowlist \| open \| disabled` (default: `pairing`) |
| `channels.zalo.allowFrom` | DM allowlist (numeric user IDs); `open` requires `"*"` |
| `channels.zalo.groupPolicy` | `open \| allowlist \| disabled` (default: `allowlist`) |
| `channels.zalo.groupAllowFrom` | Group sender allowlist; falls back to `allowFrom` when unset |
| `channels.zalo.mediaMaxMb` | Inbound/outbound media cap (MB, default 5) |
| `channels.zalo.webhookUrl` | Enable webhook mode (HTTPS required) |
| `channels.zalo.webhookSecret` | Webhook secret (8–256 chars) |
| `channels.zalo.webhookPath` | Webhook path on the gateway HTTP server |
| `channels.zalo.proxy` | Proxy URL for API requests |
| `channels.zalo.accounts.<id>.botToken` | Per-account token |
| `channels.zalo.accounts.<id>.tokenFile` | Per-account token file (symlinks rejected) |
| `channels.zalo.accounts.<id>.name` | Display name |
| `channels.zalo.accounts.<id>.enabled` | Enable/disable account |
| `channels.zalo.accounts.<id>.dmPolicy` | Per-account DM policy |
| `channels.zalo.accounts.<id>.allowFrom` | Per-account allowlist |
| `channels.zalo.accounts.<id>.groupPolicy` | Per-account group policy |
| `channels.zalo.accounts.<id>.groupAllowFrom` | Per-account group sender allowlist |
| `channels.zalo.accounts.<id>.webhookUrl` | Per-account webhook URL |
| `channels.zalo.accounts.<id>.webhookSecret` | Per-account webhook secret |
| `channels.zalo.accounts.<id>.webhookPath` | Per-account webhook path |
| `channels.zalo.accounts.<id>.proxy` | Per-account proxy URL |

> The flat top-level keys (`channels.zalo.botToken` etc.) are a legacy single-account shorthand. Prefer `channels.zalo.accounts.<id>.*` for new configs.

---

## Related

- [channel-configuration.md](channel-configuration.md) — all channels overview
- [gateway-pairing.md](../03-optimal-setups/gateway-pairing.md) — DM authentication and pairing flow
- [access-control.md](../04-security/access-control.md) — access model and hardening
