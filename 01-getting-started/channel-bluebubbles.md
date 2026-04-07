# BlueBubbles Channel

**Last Updated**: 2026-04-07 (Session 20)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/bluebubbles.md (2026-04-07)

---

## Overview

BlueBubbles is a bundled plugin that connects OpenClaw to iMessage via the BlueBubbles macOS server over HTTP. It is the **recommended iMessage integration** path, replacing the [legacy `imsg` integration](./channel-imessage.md).

The system operates through REST API calls and webhooks, providing full iMessage feature support including message editing, unsending, reply threading, reactions, and participant management.

**Supported:** DMs, group chats, attachments, stickers, reactions/tapbacks, typing indicators, read receipts, message editing, unsending, reply threading, group renaming, participant management, voice memos.

---

## Prerequisites

- **BlueBubbles server** running on a Mac (macOS Sequoia 15+ recommended)
- Mac with iMessage configured and Apple ID signed in
- OpenClaw gateway accessible via network (for webhook delivery)

---

## Step 1: Set Up BlueBubbles Server

1. Download and install BlueBubbles from [bluebubbles.app](https://bluebubbles.app).
2. Open BlueBubbles and complete the setup wizard.
3. In BlueBubbles settings, enable the **Web API** and set a **server password**.
4. Note the server URL (e.g., `http://192.168.1.10:1234` or your Tailscale/public URL).

**macOS Sequoia 15+ is recommended** for best compatibility and feature support.

---

## Step 2: Configure OpenClaw

```json5
{
  channels: {
    bluebubbles: {
      enabled: true,
      serverUrl: "http://192.168.1.10:1234",
      password: "your-bluebubbles-password",
      webhookPath: "/bluebubbles",
      dmPolicy: "pairing",
    },
  },
}
```

| Field | Description |
|-------|-------------|
| `serverUrl` | BlueBubbles server URL (no trailing slash) |
| `password` | BlueBubbles server password |
| `webhookPath` | Path OpenClaw listens on for incoming webhook events |
| `dmPolicy` | DM access policy: `pairing`, `allowlist`, `open`, `disabled` |
| `groupPolicy` | Group chat policy: `open`, `allowlist`, `disabled` |

---

## Step 3: Configure Webhook in BlueBubbles

In BlueBubbles server settings, add a webhook pointing to your OpenClaw gateway:

```
http://YOUR_GATEWAY_HOST:18789/bluebubbles
```

This allows BlueBubbles to push incoming messages to OpenClaw in real time.

---

## Security

**Webhook authentication is always required.** OpenClaw rejects BlueBubbles webhook requests unless they include a password/GUID that matches the configured credential — regardless of network topology (even on a local network).

The pairing code flow for unknown DM senders expires after **1 hour**.

---

## Access Control

| Policy | Behavior |
|--------|----------|
| `pairing` | Pairing code required for new senders (codes expire after 1 hour) |
| `allowlist` | Only allowed handles can message |
| `open` | Anyone can message |
| `disabled` | No incoming messages accepted |

For group chats, `groupPolicy` supports optional mention gating (require @-mention to activate the agent).

---

## Advanced Features

| Feature | Support |
|---------|---------|
| Reactions / tapbacks | Full support |
| Message editing | Yes |
| Message unsend | Yes |
| Reply threading | Yes |
| Group renaming | Yes |
| Participant management | Yes (add/remove) |
| Typing indicators | Yes |
| Read receipts | Yes |
| Voice memos | Yes |
| Media attachments | Yes |
| Stickers | Yes |

---

## Remote Gateway Setup

If your OpenClaw gateway is not on the same local network as your Mac:

**Option 1 — Tailscale (recommended):**
```
BlueBubbles webhook → Tailscale Funnel URL → OpenClaw gateway
```
OpenClaw gateway connects to BlueBubbles via Tailscale IP.

**Option 2 — Cloudflare Tunnel:**
Expose only the `/bluebubbles` webhook path publicly, keep the Control UI private.

---

## Troubleshooting

| Error | Fix |
|-------|-----|
| Webhook not received | Verify BlueBubbles server has the correct webhook URL configured. Check firewall rules. |
| 401 / auth rejected | Verify `password` in config matches BlueBubbles server password |
| Messages delayed | Check BlueBubbles server is running and the Mac is not sleeping |
| Media attachments missing | Ensure OpenClaw can reach the BlueBubbles server URL for attachment fetching |
| Group chats not responding | Check `groupPolicy` setting and whether mention gating is required |
