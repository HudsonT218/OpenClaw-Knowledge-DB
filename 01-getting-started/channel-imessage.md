# iMessage Channel (Legacy)

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/imessage.md (2026-04-07)

---

> **Legacy Notice:** The `imsg` integration is marked as **legacy** and may be removed in a future release. For new deployments, use the [BlueBubbles channel](./channel-bluebubbles.md) instead — it is the recommended iMessage integration path.

---

## Overview

The legacy iMessage integration spawns an `imsg rpc` CLI tool and communicates with it via JSON-RPC over stdio. It reads directly from the macOS Messages database.

**Supported:** DMs, group chats, attachments, access control.
**Requires:** macOS only (gateway must run on macOS or connect to one via SSH).

---

## Prerequisites

- macOS with iMessage configured (Apple ID signed in to Messages)
- `imsg` binary installed on the Mac
- **Full Disk Access** granted to the process context running OpenClaw (or the `imsg` binary)
- **Automation** permission granted in System Settings → Privacy & Security

---

## Quick Setup (Local macOS)

1. Install the `imsg` binary on the Mac.
2. Grant Full Disk Access and Automation permissions in System Settings.
3. Configure OpenClaw with the path to the `imsg` binary and the Messages database.
4. Restart the gateway.
5. Send a DM to the bot and approve the pairing code: `openclaw pairing approve imsg <CODE>`.

---

## Minimal Config

```json5
{
  channels: {
    imsg: {
      enabled: true,
      cliPath: "/usr/local/bin/imsg",
      dmPolicy: "pairing",
    },
  },
}
```

| Field | Description |
|-------|-------------|
| `cliPath` | Path to the `imsg` binary |
| `dmPolicy` | DM access policy: `pairing` (recommended), `allowlist`, `open`, `disabled` |
| `groupPolicy` | Group chat policy: `allowlist`, `open`, `disabled` |
| `allowFrom` | Array of handles/emails allowed in DMs or groups |

---

## Remote Mac Setup

For a gateway running on a non-Mac server connecting to a remote Mac:

1. Create an SSH wrapper script on the gateway server that runs `imsg rpc` on the remote Mac:

```bash
#!/bin/bash
ssh -i ~/.ssh/mac_key user@mac-host /usr/local/bin/imsg rpc "$@"
```

2. Make the script executable: `chmod +x /usr/local/bin/imsg-remote`

3. Configure OpenClaw to use the wrapper:

```json5
{
  channels: {
    imsg: {
      enabled: true,
      cliPath: "/usr/local/bin/imsg-remote",
      remoteHost: "user@mac-host",   // optional: enables SCP-based attachment fetching
      dmPolicy: "pairing",
    },
  },
}
```

The `remoteHost` parameter enables SCP-based attachment fetching from the remote Mac.

---

## Access Control

| Policy | Behavior |
|--------|----------|
| `pairing` | Requires pairing code approval for new senders |
| `allowlist` | Only `allowFrom` handles/emails can message |
| `open` | Anyone can message |
| `disabled` | Channel accepts no incoming messages |

For group chats, use `groupPolicy` with optional `mentionPattern` to require @-mentions for activation.

---

## Addressing

Outbound messages support multiple address formats:
- `chat_id` — internal macOS chat identifier
- iMessage handle (phone number in E.164 format)
- Email address associated with Apple ID

---

## Dedicated Bot Account

For clean separation, consider using a **dedicated Apple ID** for the bot rather than your personal Apple ID. This prevents mixing personal and bot message history.

---

## Deployment with Tailscale

For a remote Mac setup using Tailscale:

1. Install Tailscale on both the gateway server and the Mac.
2. Use the Tailscale IP/hostname in the SSH wrapper instead of a public IP.
3. No port forwarding or public exposure required.

---

## Media & Attachments

- Attachments are supported with configurable size limits.
- Text chunking is applied for long messages.
- Stickers and tapbacks are received and forwarded to the agent.

---

## Limitations

- macOS only — the `imsg` binary is macOS-native.
- Full Disk Access is required and must be granted per-process.
- Group @-mention detection may require additional configuration.
- **This integration is legacy** — [BlueBubbles](./channel-bluebubbles.md) is the recommended path for new setups.
