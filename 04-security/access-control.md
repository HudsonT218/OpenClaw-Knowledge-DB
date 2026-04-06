# Access Control

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/pairing
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/help/faq

## Overview

OpenClaw's access control has two layers:
1. **DM Pairing** — controls who can send messages to the assistant
2. **Node/Device Pairing** — controls which devices/nodes join the Gateway network

Both require explicit owner approval. This is the primary security mechanism for a personal AI assistant that has access to your files, browser, and shell.

---

## DM Pairing (Who Can Talk to Your Bot)

### DM Policy Options

Set per-channel in config:

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "...",
      dmPolicy: "pairing",   // pairing | allowlist | open | disabled
    },
  },
}
```

| Policy | Behavior |
|--------|---------|
| `pairing` | Unknown senders get a code; message held until owner approves (recommended) |
| `allowlist` | Only senders in `allowFrom` list can message |
| `open` | Anyone can message the bot (not recommended) |
| `disabled` | No DMs accepted |

### Pairing Code Details

- Codes are 8 characters, uppercase, no ambiguous characters (`0O1I`)
- Codes expire after **1 hour**
- Pending requests capped at **3 per channel** by default
- Additional requests are ignored until one expires or is approved

### Approving a Sender

```bash
openclaw pairing list telegram
openclaw pairing list whatsapp
openclaw pairing approve telegram <CODE>
```

Supported channels: `bluebubbles`, `discord`, `feishu`, `googlechat`, `imessage`, `irc`, `line`, `matrix`, `mattermost`, `msteams`, `nextcloud-talk`, `nostr`, `signal`, `slack`, `synology-chat`, `telegram`, `twitch`, `whatsapp`, `zalo`, `zalouser`

### Where Pairing State Lives

```
~/.openclaw/credentials/
├── <channel>-pairing.json           # Pending requests
├── <channel>-allowFrom.json         # Approved allowlist (default account)
└── <channel>-<accountId>-allowFrom.json  # Approved allowlist (non-default account)
```

**These files are sensitive** — they gate access to your assistant. Protect them like credentials.

### Important: DM Approval ≠ Group Access

Approving a DM pairing code does NOT automatically allow that sender to run group commands. Group authorization is configured separately:
- `groupAllowFrom` — allowed group senders
- `groups` — per-group overrides
- Per-topic overrides depend on the channel

---

## Node/Device Pairing (Which Devices Join the Network)

Nodes connect to the Gateway as devices with `role: node`. Each must be explicitly approved.

### Pairing via Telegram (Recommended for iOS/Android)

1. In Telegram, message your bot: `/pair`
2. Bot sends a setup code (base64-encoded JSON payload)
3. On your phone: OpenClaw app → Settings → Gateway → Paste setup code → Connect
4. Back in Telegram: `/pair pending` — review the request, then approve it

### Manual Device Pairing

```bash
openclaw pairing list              # See pending device requests
openclaw pairing approve <id>      # Approve by device ID
```

### Bootstrap Token Security

The setup code contains a `bootstrapToken` — a short-lived single-device token for the initial pairing handshake:
- Handed-off `node` token has `scopes: []` (no extra permissions)
- Handed-off `operator` token is bounded to: `operator.approvals`, `operator.read`, `operator.talk.secrets`, `operator.write`
- Bootstrap scope checks are role-prefixed (operator scopes only satisfy operator requests)

---

## Allowlist Configuration

### Simple Phone Number Allowlist

```json5
{
  channels: {
    whatsapp: {
      allowFrom: ["+15555550123", "+447700900999"],
    },
  },
}
```

### Telegram User ID Allowlist

```json5
{
  channels: {
    telegram: {
      dmPolicy: "allowlist",
      allowFrom: ["tg:123456789"],
    },
  },
}
```

---

## Group Access Control

### Require Bot Mention in Groups

```json5
{
  channels: {
    discord: {
      requireMention: true,     // bot must be @mentioned to respond
      mentionPatterns: ["claw"], // custom mention triggers
    },
  },
}
```

### Restrict Which Groups the Bot Operates In

```json5
{
  channels: {
    telegram: {
      groups: {
        enabled: true,
        allowFrom: ["tg_group:123456789"],  // allowed group IDs
      },
    },
  },
}
```

---

## Security Best Practices

1. **Use `dmPolicy: "pairing"`** — never use `open` unless you're doing a controlled demo
2. **Protect `~/.openclaw/credentials/`** — set permissions to `700`
3. **Use HTTPS for remote gateways** — don't expose port 18789 without TLS
4. **Review pending pairings regularly** — `openclaw pairing list`
5. **Keep `allowFrom` lists minimal** — only add contacts you trust
6. **For group chats, use `requireMention: true`** — prevents unintended triggers

---

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Full security hardening checklist
- [network-security.md](network-security.md) — Network and port security
- [api-key-management.md](api-key-management.md) — API key management
- [../02-error-fixes/connection-errors.md](../02-error-fixes/connection-errors.md) — Pairing troubleshooting
