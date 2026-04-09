# Access Control

**Last Updated**: 2026-04-08 (Cycle 16 — added CVE-2026-32987 note to bootstrap token section)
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

> **Security note**: CVE-2026-32987 (CVSS 9.3 Critical, fixed in v2026.3.13) disclosed a bootstrap code replay vulnerability where codes could be verified multiple times before consumption, allowing scope escalation to `operator.admin`. Update to v2026.3.13+ and revoke any device pairings made on vulnerable versions. See [vulnerability-notes.md](vulnerability-notes.md).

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

## Role-Based Access Tiers

OpenClaw has a concept of roles for users who interact with agents. These are not fully formalized in all versions but the following pattern is community-established:

| Role | Capabilities | How Assigned |
|------|-------------|-------------|
| Owner | Full access — all tools, config, pairing approval | Whoever controls the bot token |
| Trusted | Can invoke most tools; cannot approve new pairings | In `allowFrom` with elevated flag (Unconfirmed) |
| Paired | Can message the agent; standard tool access | Approved via pairing code |
| Group member | Can interact in allowed group contexts | Configured via `groups.allowFrom` |
| Blocked | Ignored entirely | Added to `denyFrom` list (Community-reported) |

### Denylist Configuration (Community-reported)

```json5
{
  channels: {
    telegram: {
      denyFrom: ["tg:123456789"],    // block a specific user entirely
    },
  },
}
```

> **Unconfirmed**: The `denyFrom` field — verify against current config schema with `openclaw config schema lookup channels.telegram`.

---

## Operator Token Scopes

When a node device is paired, it receives an operator token with limited scopes. These scopes control what the device can do via the Gateway API:

| Scope | Permission |
|-------|-----------|
| `operator.read` | Read agent state, session history |
| `operator.write` | Send messages, update config |
| `operator.approvals` | Approve/reject pending pairings |
| `operator.talk.secrets` | Access and manage stored secrets |

Bootstrap tokens used during device pairing:
- Are single-use and short-lived
- Cannot be used to re-pair a different device
- Scope checks are role-prefixed (operator scopes only satisfy operator-level requests, not node-level)

This means a compromised bootstrap token cannot be escalated beyond its issued scopes.

---

## Multi-User Shared Setup

For shared household or team use where multiple people need access:

```json5
{
  channels: {
    telegram: {
      dmPolicy: "pairing",    // each new user gets a code
      groups: {
        enabled: true,
        allowFrom: ["tg_group:FAMILY_GROUP_ID"],
      },
    },
  },
  agents: {
    defaults: {
      // All approved paired users share the same agent
    },
    list: [
      {
        id: "family",
        bindings: [{ channel: "telegram" }],
        // Shared agent for the whole family
      },
      {
        id: "private",
        bindings: [{ channel: "telegram", account: "private-bot" }],
        tools: { deny: ["exec", "shell"] },  // restrict shared agents
      },
    ],
  },
}
```

### Per-User Agent Isolation

For teams where each user needs a separate agent:
- Create one agent per user with a dedicated bot account
- Each user pairs to their own bot
- `allowFrom` on each agent lists only that user's ID

```json5
{
  channels: {
    telegram: {
      accounts: [
        { id: "alice-bot", botToken: "${env:ALICE_BOT_TOKEN}" },
        { id: "bob-bot",   botToken: "${env:BOB_BOT_TOKEN}" },
      ],
    },
  },
  agents: {
    list: [
      {
        id: "alice",
        bindings: [{ channel: "telegram", account: "alice-bot" }],
        // alice-bot only accepts alice's Telegram ID via pairing
      },
      {
        id: "bob",
        bindings: [{ channel: "telegram", account: "bob-bot" }],
      },
    ],
  },
}
```

---

## Audit Logging Access Events

Access events (pairing requests, approvals, rejections) are logged to the OpenClaw log stream. Monitor them:

```bash
# Watch access events in real time
openclaw logs --follow | grep -i "pair\|auth\|deny\|approve"

# Check who has been approved recently
openclaw pairing allowlist telegram

# Full access audit — check all channel allowlists
for channel in telegram whatsapp discord; do
  echo "=== $channel ==="
  openclaw pairing allowlist $channel 2>/dev/null
done
```

Access log entries typically look like:
```
[INFO] pairing: code ABC12345 issued for tg:123456789 (channel: telegram)
[INFO] pairing: code ABC12345 approved, sender added to allowFrom
[WARN] pairing: unknown sender tg:987654321 — pending code (policy: pairing)
[WARN] access: DM from tg:111111111 rejected (policy: allowlist, not in allowFrom)
```

---

## Periodic Access Review Checklist

Run this review monthly or after any security incident:

```bash
# 1. List all approved senders per channel
openclaw pairing allowlist telegram
openclaw pairing allowlist whatsapp

# 2. Check for any unexpected pending requests
openclaw pairing list

# 3. Review connected devices
openclaw pairing list --devices   # Unconfirmed — check CLI help

# 4. Check file permissions on credentials
ls -la ~/.openclaw/credentials/

# 5. Verify config hasn't been tampered with
openclaw config validate
openclaw config show | grep -i "dmPolicy\|allowFrom\|open"
```

---

## Access Control for the Control UI

The web dashboard (`openclaw dashboard`) deserves its own access control:

```json5
{
  gateway: {
    controlUi: {
      enabled: true,
      allowedOrigins: ["https://openclaw.yourdomain.com"],
      // Additional auth for the UI (Community-reported)
      auth: {
        type: "basic",                  // basic | token | none
        username: "admin",
        password: "${env:DASHBOARD_PASSWORD}",
      },
    },
  },
}
```

> **Note**: Control UI auth configuration format is Community-reported. If running the dashboard externally, put it behind your reverse proxy's auth (nginx auth_basic, Cloudflare Access, Tailscale, etc.) rather than relying on built-in auth alone.

---

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Full security hardening checklist
- [network-security.md](network-security.md) — Network and port security
- [api-key-management.md](api-key-management.md) — API key management
- [../02-error-fixes/connection-errors.md](../02-error-fixes/connection-errors.md) — Pairing troubleshooting
- [../10-tips-and-tricks/advanced-config-patterns.md](../10-tips-and-tricks/advanced-config-patterns.md) — Multi-user config patterns
