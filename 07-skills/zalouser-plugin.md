# Zalo Personal (Zalouser) Plugin

**Last Updated**: 2026-04-07 (Session 40)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/zalouser.md (2026-04-07)

---

## Overview

The `zalouser` plugin enables OpenClaw to automate **personal Zalo user accounts** via the unofficial `zca-js` library. The channel ID is `zalouser` to distinguish it from any future official Zalo Business API integration (which would be `zalo`).

> **Warning:** Unofficial automation may result in account suspension/ban. Use at your own risk.

- Runs entirely in-process via `zca-js` (no external binary required)
- Uses native event listeners for inbound messages
- Sends replies directly through the JS API (text/media/link)

---

## Installation

**Bundled in current releases:** Zalo Personal ships as a bundled plugin in current OpenClaw packaged releases — no separate install needed.

For older builds or custom installs:

```bash
# From npm
openclaw plugins install @openclaw/zalouser

# From local source checkout
openclaw plugins install ./path/to/local/zalouser-plugin
```

Always restart the Gateway after installation:

```bash
openclaw restart
```

---

## Quick Setup

1. Ensure the plugin is available (bundled in current releases).
2. Login via QR code (must be run on the Gateway machine):
   ```bash
   openclaw channels login --channel zalouser
   ```
   Scan the QR code with the Zalo mobile app.
3. Enable in config:
   ```json5
   {
     channels: {
       zalouser: {
         enabled: true,
         dmPolicy: "pairing",
       },
     },
   }
   ```
4. Restart the Gateway.
5. Approve the pairing code when first contacted.

---

## Configuration

```json5
{
  channels: {
    zalouser: {
      enabled: true,
      dmPolicy: "pairing",  // "open" | "pairing" | "allowlist" | "disabled"
    },
  },
}
```

---

## Finding IDs (Directory CLI)

Use the directory CLI to discover peers/groups and their stable IDs:

```bash
openclaw directory self --channel zalouser
openclaw directory peers list --channel zalouser --query "name"
openclaw directory groups list --channel zalouser --query "work"
```

Use numeric IDs in allowlists for reliability — names can change.

---

## Limits

- Outbound text is chunked to ~2000 characters (Zalo client limit)
- Streaming is blocked by default

---

## Access Control (DMs)

`channels.zalouser.dmPolicy` accepts: `pairing | allowlist | open | disabled` (default: `pairing`)

`channels.zalouser.allowFrom` accepts user IDs or names. On setup, names are resolved to IDs via in-process contact lookup.

Approve pairing requests:
```bash
openclaw pairing list zalouser
openclaw pairing approve zalouser <code>
```

---

## Group Access

| Setting | Key | Default |
|---------|-----|---------|
| Group policy | `channels.zalouser.groupPolicy` | `"open"` |
| Allowlist groups | `channels.zalouser.groups` | — |
| Allowlist senders in groups | `channels.zalouser.groupAllowFrom` | falls back to `allowFrom` |

Block all groups: `channels.zalouser.groupPolicy = "disabled"`

```json5
{
  channels: {
    zalouser: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["1471383327500481391"],
      groups: {
        "123456789": { allow: true },
        "Work Chat": { allow: true },
      },
    },
  },
}
```

> **Note:** Group allowlist matching is ID-only by default. Set `channels.zalouser.dangerouslyAllowNameMatching: true` only as a break-glass compatibility mode (re-enables mutable group-name matching).

---

## Group Mention Gating

Control whether group replies require a mention of the bot:

- Config key: `channels.zalouser.groups.<group>.requireMention`
- Resolution order: exact group id/name → normalized group slug → `*` wildcard → default (`true`)
- Quoting a bot message counts as an implicit mention
- Authorized control commands (e.g. `/new`) bypass mention gating
- When skipped for mention requirement, the message is stored as pending group history and included on the next processed message
- Group history limit: `messages.groupChat.historyLimit` (default 50); override per account with `channels.zalouser.historyLimit`

```json5
{
  channels: {
    zalouser: {
      groupPolicy: "allowlist",
      groups: {
        "*": { allow: true, requireMention: true },
        "Work Chat": { allow: true, requireMention: false },
      },
    },
  },
}
```

---

## Multi-Account

```json5
{
  channels: {
    zalouser: {
      enabled: true,
      defaultAccount: "default",
      accounts: {
        work: { enabled: true, profile: "work" },
      },
    },
  },
}
```

---

## Typing, Reactions, and Delivery Acknowledgements

- OpenClaw sends a typing event before dispatching a reply (best-effort)
- The `react` channel action is supported for `zalouser`
  - Use `remove: true` to remove a specific reaction emoji
  - See [Reactions](../03-optimal-setups/reactions-tool.md)
- For inbound messages with event metadata, OpenClaw sends delivered + seen acknowledgements (best-effort)

---

## CLI Reference

```bash
# Login / logout
openclaw channels login --channel zalouser      # QR login
openclaw channels logout --channel zalouser     # Logout

# Status
openclaw channels status --channel zalouser
openclaw channels status --probe

# Pairing
openclaw pairing list zalouser
openclaw pairing approve zalouser <code>

# Directory
openclaw directory self --channel zalouser
openclaw directory peers list --channel zalouser
openclaw directory groups list --channel zalouser

# Send a message
openclaw message send \
  --channel zalouser \
  --target "THREAD_ID" \
  --text "Hello from OpenClaw"
```

---

## Troubleshooting

**Login doesn't stick:**
```bash
openclaw channels status --probe
openclaw channels logout --channel zalouser && openclaw channels login --channel zalouser
```

**Allowlist/group name didn't resolve:**
- Use numeric IDs in `allowFrom`/`groupAllowFrom`/`groups` instead of names
- Names are resolved at startup; if a name is wrong it is silently ignored for auth

**Upgraded from old CLI-based setup:**
- Remove any external `zca` process assumptions
- The channel now runs fully in OpenClaw without external CLI binaries

---

## Related

- [Zalo Channel (Official API)](../01-getting-started/channel-zalo.md)
- [Channels Overview](../01-getting-started/channel-configuration.md)
- [Pairing](../01-getting-started/channel-pairing.md)
- [Groups](../01-getting-started/channel-groups-policy.md)
- [Reactions](../03-optimal-setups/reactions-tool.md)
- [Community Plugins](community-plugins.md)
