# Channel Pairing (DM Access & Node Devices)

**Last Updated**: 2026-04-07 (Session 30)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/pairing.md

## Overview

OpenClaw uses an explicit approval system called **pairing** in two distinct contexts:

1. **DM Pairing** — Controls which users can send direct messages to the bot
2. **Node Pairing** — Manages which devices connect to the gateway network

---

## DM Pairing (Inbound Chat Access)

When a channel is configured with `policy: "pairing"`, unapproved senders receive a short pairing code. Their messages are held unprocessed until you grant approval from the gateway side.

### Pairing Code Specifications

| Property | Value |
|----------|-------|
| Length | 8 characters, uppercase |
| Character set | Excludes visually ambiguous characters |
| Expiry | 1 hour |
| Max pending requests | 3 per channel (default, configurable) |

### Approval Commands

```bash
# List pending pairing requests for a channel
openclaw pairing list telegram
openclaw pairing list discord
openclaw pairing list slack

# Approve a pending request
openclaw pairing approve telegram <CODE>

# Reject a request
openclaw pairing reject telegram <CODE>

# View approved allowlist
openclaw pairing list --approved telegram
```

Supported channels: Telegram, Discord, Slack, Signal, WhatsApp, and others.

### Storage Paths

| File | Purpose |
|------|---------|
| `~/.openclaw/credentials/<channel>-pairing.json` | Pending requests |
| `~/.openclaw/credentials/<channel>-allowFrom.json` | Approved sender allowlist |

Account-scoped variants exist for multi-account setups (e.g., `<channel>-<accountId>-allowFrom.json`).

### Important Note

DM pairing approval grants access to **direct messages only**. Group channel permissions require separate configuration (see [channel-configuration.md](channel-configuration.md) and [channel-group-messages.md](channel-group-messages.md)).

---

## Node Device Pairing

Devices connecting as `role: node` (iOS, Android, Raspberry Pi cameras, etc.) require gateway approval before joining the network.

### Telegram-Based Setup (Recommended)

1. Send `/pair` to your OpenClaw Telegram bot
2. The bot returns a setup code (base64-encoded JSON containing connection details)
3. Paste the code into the iOS or Android app Settings → Connect
4. Approve the pending request from your gateway:

```bash
openclaw devices list
openclaw devices approve <requestId>
```

### Device Management Commands

```bash
# List all devices (pending + approved)
openclaw devices list

# Approve a device
openclaw devices approve <requestId>

# Reject a device
openclaw devices reject <requestId>

# Remove an approved device
openclaw devices remove <deviceId>
```

### Storage Paths

| File | Purpose |
|------|---------|
| `~/.openclaw/devices/pending.json` | Pending device requests |
| `~/.openclaw/devices/paired.json` | Approved devices |

---

## Configuring Pairing Policy

Set `policy: "pairing"` in your channel configuration to enable pairing mode:

```json5
{
  channels: {
    telegram: {
      enabled: true,
      token: "...",
      policy: "pairing"   // "open", "pairing", or "allowlist"
    }
  }
}
```

| Policy | Behavior |
|--------|---------|
| `"open"` | Anyone can message the bot |
| `"pairing"` | New users get a code; must be approved |
| `"allowlist"` | Only pre-configured senders allowed |

---

## Related

- [channel-configuration.md](channel-configuration.md) — Channel setup and policy options
- [channel-group-messages.md](channel-group-messages.md) — Group message activation modes
- [access-control.md](../04-security/access-control.md) — Full access control reference
- [nodes-guide.md](nodes-guide.md) — Node device setup
