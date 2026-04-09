# Matrix and WhatsApp Channels: Setup Guide

**Last Updated**: 2026-04-09 (Cycle 19 — corrected Matrix homeserverUrl→homeserver, e2ee→encryption, roomPolicy→groupPolicy/autoJoin)
**Confidence**: Verified (official docs) + Community-reported (E2EE, group patterns)
**Sources**:
- https://docs.openclaw.ai/channels/whatsapp
- https://openclaw-ai.com/en/docs/channels/whatsapp
- https://clawtrust.ai/blog/openclaw-whatsapp-setup
- https://team400.ai/blog/2026-03-openclaw-matrix-channel-setup-guide
- https://open-claw.me/channels/whatsapp

## Overview

This guide covers two distinct channels:

- **WhatsApp**: Production-ready via the Baileys library (WhatsApp Web protocol). QR-code authentication, no official API key needed.
- **Matrix**: An open, federated protocol. Implemented as a plugin (updated independently of core OpenClaw). Supports E2EE via the Rust crypto SDK.

---

## Part 1: WhatsApp Channel

### How It Works

WhatsApp is connected via the Baileys library, which implements the WhatsApp Web (multidevice) protocol. This is the same mechanism WhatsApp Web uses in a browser. Your phone links OpenClaw as an additional device.

**Important**: This is NOT the official WhatsApp Business API. It relies on reverse-engineered protocol behavior. WhatsApp may rate-limit or temporarily block aggressive use.

### Step 1: Add the WhatsApp Plugin

```bash
openclaw onboard
# Select WhatsApp when prompted, or:
openclaw channels add --channel whatsapp
```

This installs the WhatsApp plugin if not already present.

### Step 2: Configure

```json5
{
  channels: {
    whatsapp: {
      enabled: true,
      dm: {
        policy: "allowlist",                    // recommended
        allowFrom: ["+1234567890@s.whatsapp.net"],  // your WhatsApp JID
      },
    },
  },
}
```

### Step 3: Authenticate via QR Code

```bash
openclaw gateway start
# A QR code will appear in the terminal output
```

On your phone:
1. Open WhatsApp → Settings → Linked Devices → Link a Device
2. Point your phone at the QR code in the terminal
3. The device links — gateway is now connected

The session is persisted in `~/.openclaw/credentials/whatsapp-session.json`. You will not need to re-scan QR unless you unlink the device or the session expires.

### DM Policy Options

| Policy | Behavior | Notes |
|--------|----------|-------|
| `pairing` | Users must pair first | Not standard for WhatsApp — use `allowlist` |
| `allowlist` | Only specified JIDs can interact | Recommended — most secure |
| `open` | Any WhatsApp contact can message | Not recommended |
| `disabled` | No messages accepted | Bot only mode |

### WhatsApp JID Format

WhatsApp identifies users by JID (Jabber ID):
- Individual: `<phone-number>@s.whatsapp.net` (e.g., `15551234567@s.whatsapp.net`)
- Group: `<group-id>@g.us`

```json5
{
  channels: {
    whatsapp: {
      dm: {
        policy: "allowlist",
        allowFrom: [
          "15551234567@s.whatsapp.net",   // you
          "15559876543@s.whatsapp.net",   // trusted contact
        ],
      },
      groups: {
        policy: "allowlist",
        allowFrom: [
          "120363012345678901@g.us",      // specific group
        ],
      },
    },
  },
}
```

### Media Handling

WhatsApp media (images, voice notes, documents) is processed when received. Voice notes are transcribed if a speech-to-text model is configured. Sent media files are uploaded from the workspace.

### Troubleshooting WhatsApp

| Problem | Cause | Fix |
|---------|-------|-----|
| QR code expires before scan | Timeout (~60 seconds) | Restart gateway to get a new QR code |
| Session disconnected | WhatsApp expired the device link | Re-scan QR code |
| Bot not responding | JID not in `allowFrom` | Check phone number format and add to `allowFrom` |
| "Stream Errored" in logs | WhatsApp rate limit | Wait 30 minutes, reduce message frequency |
| Messages delayed | Long polling interval | Normal for Baileys — near-real-time under normal load |

---

## Part 2: Matrix Channel

### How It Works

Matrix is a federated, open communication protocol. Users can host their own homeservers; all homeservers federate with each other. OpenClaw's Matrix adapter connects as a regular Matrix user account (bot user), supporting E2EE through the Rust crypto SDK (Olm/Megolm protocols).

Matrix is a **plugin** updated independently of OpenClaw core. Install it with:

```bash
openclaw channels add --channel matrix
```

### Step 1: Create a Matrix Bot Account

Choose one:

**Option A: Public Homeserver (Quick Start)**
- Register on [matrix.org](https://matrix.org), [element.io](https://element.io), or any public homeserver
- Create a dedicated bot account (e.g., `@mybot:matrix.org`)
- Note the homeserver URL and your credentials

**Option B: Self-Hosted Homeserver (Production)**
- Deploy Synapse, Conduit, or Dendrite on your own server
- Create a bot account on your homeserver
- Full control over data residency

### Step 2: Generate an Access Token

Using Element or curl:

```bash
curl -XPOST \
  -H "Content-Type: application/json" \
  -d '{"type":"m.login.password","user":"@mybot:matrix.org","password":"yourpassword"}' \
  https://matrix.org/_matrix/client/r0/login
# Returns: {"access_token": "syt_..."}
```

### Step 3: Configure OpenClaw

```json5
{
  channels: {
    matrix: {
      enabled: true,
      homeserver: "https://matrix.org",         // or your own homeserver
      accessToken: "${MATRIX_ACCESS_TOKEN}",
      userId: "@mybot:matrix.org",
      dm: {
        policy: "pairing",
      },
      encryption: true,                         // enable E2EE (recommended)
    },
  },
}
```

### Step 4: Invite the Bot and Pair

1. In your Matrix client (Element, etc.), create a DM or room with `@mybot:matrix.org`
2. The bot must accept the invite (this happens automatically when the gateway is running)
3. Send `/pair` — the bot responds with a pairing code
4. Enter the code in Control UI → Nodes → Pair

### E2EE Support

The Matrix adapter supports End-to-End Encryption via the Rust crypto SDK:

- Implements Olm (1:1 encryption) and Megolm (group encryption) protocols
- E2EE sessions are managed automatically when `encryption: true`
- Device keys are stored in `~/.openclaw/credentials/matrix-crypto.db`
- Other clients in the room will show the bot as a verified device after key exchange

```json5
{
  channels: {
    matrix: {
      encryption: true,
      // Optional: cross-sign with your own Matrix account for trust
      crossSigningUserId: "@you:matrix.org",
    },
  },
}
```

### Room and Space Support

Matrix supports Spaces (collections of rooms). The bot operates in any room it's invited to:

```json5
{
  channels: {
    matrix: {
      groupPolicy: "allowlist",
      autoJoin: "allowlist",
      autoJoinAllowlist: [
        "!roomid:matrix.org",     // specific room IDs to auto-accept invites for
      ],
    },
  },
}
```

### Multi-Agent Routing for Matrix

```json5
{
  agents: {
    routing: [
      {
        channel: "matrix",
        room: "!workroomid:matrix.org",
        agent: "work",
      },
      {
        channel: "matrix",
        dm: true,
        agent: "personal",
      },
    ],
  },
}
```

### Troubleshooting Matrix

| Problem | Cause | Fix |
|---------|-------|-----|
| Bot not joining rooms | Access token expired or invalid | Regenerate access token |
| E2EE messages unreadable | Key exchange not completed | Verify device keys in Element; restart gateway |
| Bot ignores DMs | Room not in allowlist or policy issue | Check `groupPolicy` and `autoJoinAllowlist` |
| "Unknown token" error | Wrong `homeserver` URL for the token | Ensure `homeserver` matches where the account was created |
| Plugin not found | Matrix plugin not installed | Run `openclaw channels add --channel matrix` |
| Federation issues | Homeserver federation blocked | Check homeserver federation settings |

---

## Comparison: WhatsApp vs Matrix for OpenClaw

| Aspect | WhatsApp | Matrix |
|--------|----------|--------|
| Setup complexity | Low (QR scan) | Medium (homeserver + token) |
| Official API | No (Baileys / Web protocol) | Yes (Matrix spec) |
| E2EE | Yes (built-in by WhatsApp) | Yes (Olm/Megolm, optional) |
| Self-hosted | No | Yes |
| Federation | No | Yes |
| Risk of account ban | Low-moderate (non-official API) | None |
| Best for | Personal assistant on phone | Privacy-focused teams |

---

## Related Topics
- [channel-configuration.md](channel-configuration.md) — Overview of all 20+ channels
- [channel-telegram.md](channel-telegram.md) — Telegram channel guide
- [channel-discord.md](channel-discord.md) — Discord channel guide
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and allowlist details
- [../04-security/network-security.md](../04-security/network-security.md) — Network hardening
