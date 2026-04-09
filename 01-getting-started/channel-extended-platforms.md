# Extended Platform Channels: Signal, iMessage, IRC, Mattermost, Twitch, Zalo, Tlon

**Last Updated**: 2026-04-09 (Cycle 19 — corrected IRC autoRegister→register, Mattermost chatMode→chatmode)
**Confidence**: Verified (per-channel config fields) + Community-reported (setup tips, workarounds)
**Sources**:
- https://docs.openclaw.ai/channels/signal
- https://docs.openclaw.ai/channels/imessage
- https://docs.openclaw.ai/channels/irc
- https://docs.openclaw.ai/channels/mattermost
- https://docs.openclaw.ai/channels/twitch
- https://docs.openclaw.ai/channels/zalo
- https://docs.openclaw.ai/channels/tlon

## Overview

This document covers seven channels that ship with OpenClaw beyond the primary platforms documented in the dedicated channel guides (Telegram, Discord, Slack, Matrix, WhatsApp, Feishu, LINE, Nostr, WeChat). Each platform has distinct authentication, session, and access-control behaviors.

---

## Signal

Signal is the end-to-end encrypted messenger channel. It requires `signal-cli` running on the gateway host and is currently Linux-first (tested on Ubuntu 24).

### Dependencies

- Linux host (Ubuntu 24 recommended)
- `signal-cli` on PATH ([GitHub: AsamK/signal-cli](https://github.com/AsamK/signal-cli))
- JRE 25+ for the JVM build **or** use the native binary release
- A phone number capable of receiving SMS (for registration path)

### Setup Pathways

**Path A — Link an Existing Account (QR Code)**

This avoids de-registering your personal Signal account:

```bash
# In a terminal with signal-cli available
signal-cli link -n "OpenClaw"
# Scan the QR code output in the Signal app on your phone
```

**Path B — Register a Dedicated Bot Number**

```bash
# Step 1: Register (triggers captcha + SMS verification)
signal-cli -a +15551234567 register --captcha "$(cat captcha.txt)"

# Step 2: Verify the code received by SMS
signal-cli -a +15551234567 verify <SMS-CODE>
```

Captcha completion requires browser access to `https://signalcaptchas.org/registration/generate.html`.

### Configuration

```json5
{
  channels: {
    signal: {
      enabled: true,
      account: "+15551234567",         // E.164 format
      cliPath: "signal-cli",           // or absolute path
      dmPolicy: "pairing",             // "pairing" recommended
      allowFrom: ["+15559876543"],      // or uuid:<id> for UUID-based entries
    },
  },
}
```

### Session Isolation

- DMs route to the main agent session
- Group conversations use isolated sessions: `agent:<agentId>:signal:group:<groupId>`
- ACP conversation bindings work within Signal chats

### Key Limitations

| Limitation | Detail |
|------------|--------|
| No native mention support | Use `mentionPatterns` config for group trigger detection |
| Media uploads capped at 8MB | Configurable via `mediaMaxMb` |
| Read receipts unsupported for groups | Only DM read receipts work |
| Pairing codes expire after 1 hour | Resend if user doesn't respond in time |
| Registration de-auths main app | Registering a new number on the same device disconnects personal Signal |
| Text chunking | Outbound messages limited to 4000 characters (configurable), with paragraph-based splitting |

### Access Control

UUID-based allowlists are preferred since UUIDs are permanent (phone numbers can be ported):

```json5
{
  channels: {
    signal: {
      allowFrom: [
        "+15551234567",           // Phone number format
        "uuid:4c0e3c2a-...",      // Preferred: UUID format
      ],
    },
  },
}
```

---

## iMessage

iMessage integration is **legacy** and may be removed in a future release. New deployments should use **BlueBubbles** instead (which supports iMessage without requiring macOS access).

### Requirements

- macOS host running the Messages app, signed into an Apple ID
- `imsg` CLI tool: `brew install steipete/tap/imsg`
- Full Disk Access permission for the process running OpenClaw
- Automation permission to send via Messages.app

### Configuration

```json5
{
  channels: {
    imessage: {
      enabled: true,
      cliPath: "/usr/local/bin/imsg",
      dbPath: "/Users/<user>/Library/Messages/chat.db",
      dmPolicy: "pairing",
    },
  },
}
```

### Remote Mac Deployment

Deploy iMessage on a headless Mac via SSH:

```json5
{
  channels: {
    imessage: {
      cliPath: "/path/to/ssh-wrapper.sh",    // SSH wrapper script
      remoteHost: "imac.local",              // For SCP attachment transfers
      remoteAttachmentRoots: ["/Users/bot/Downloads"],
    },
  },
}
```

### Message Handling

| Setting | Default | Notes |
|---------|---------|-------|
| Text chunk limit | 4000 chars | Configurable |
| Max media size | 16 MB | Configurable via `mediaMaxMb` |
| Mention detection | Regex patterns | No native mention metadata in iMessage |
| Group sessions | Isolated | `agent:<agentId>:imessage:group:<chat_id>` |

### Addressing Formats

CLI delivery targets in order of preference:
1. `chat_id:123` — database row ID
2. `chat_guid` — stable GUID format
3. `chat_identifier` — phone number or email

---

## IRC

IRC support is built-in. It supports TLS, NickServ authentication, and per-sender tool restrictions.

### Configuration

```json5
{
  channels: {
    irc: {
      enabled: true,
      host: "irc.libera.chat",
      port: 6697,
      nick: "mybot",
      channels: ["#openclaw", "#myproject"],
      tls: true,                         // Recommended; use TLS unless plaintext is intentional
      dmPolicy: "pairing",
      groupPolicy: "allowlist",
      allowFrom: ["*"],                  // nick!user@host format; * = any (not for public)
    },
  },
}
```

### NickServ Authentication

```json5
{
  channels: {
    irc: {
      nickserv: {
        enabled: true,
        service: "NickServ",
        password: "${env:IRC_NICKSERV_PASSWORD}",
        register: false,                 // Set true to register nick on first connect
        registerEmail: "bot@example.com",
      },
    },
  },
}
```

### Access Control

IRC uses `nick!user@host` format for sender identification:

```json5
{
  channels: {
    irc: {
      allowFrom: [
        "alice!*@*",              // Any host for nick "alice"
        "*!*@trusted.isp.com",   // Any nick from this host
      ],
      requireMention: true,      // Require bot nick mention in channels
      toolsBySender: {
        "alice!*@*": ["web_search", "exec"],   // Elevated tools for alice
        "*": ["web_search"],                   // Default: read-only tools
      },
    },
  },
}
```

---

## Mattermost

Mattermost support ships bundled with current OpenClaw releases. Older installations may need:

```bash
openclaw plugins install @openclaw/mattermost
```

### Configuration

```json5
{
  channels: {
    mattermost: {
      enabled: true,
      botToken: "${env:MATTERMOST_BOT_TOKEN}",
      baseUrl: "https://chat.example.com",
      dmPolicy: "pairing",
      chatmode: "oncall",          // "oncall" | "onmessage" | "onchar"
      replyToMode: "first",        // "off" | "first" | "all" — create threads for replies
    },
  },
}
```

Environment variables for default account only: `MATTERMOST_BOT_TOKEN`, `MATTERMOST_URL`.

### Chat Modes (`chatmode` field)

| Mode | Behavior |
|------|----------|
| `oncall` | Responds only to @mentions (default; recommended for busy channels) |
| `onmessage` | Responds to all messages in configured channels |
| `onchar` | Responds to messages starting with a configured prefix character |

### Slash Commands

Slash commands are disabled by default and require explicit opt-in. When enabled, OpenClaw registers native commands that POST callbacks to the gateway HTTP server:

```json5
{
  channels: {
    mattermost: {
      commands: {
        native: true,                                  // enable built-in slash commands
        callbackUrl: "https://openclaw.example.com",  // Optional; for reverse-proxy setups
        callbackPath: "/channel/mattermost",          // local path override
      },
    },
  },
}
```

### Multi-Instance Support

Multiple Mattermost instances can be managed within a single OpenClaw deployment using the `accounts` map:

```json5
{
  channels: {
    mattermost: {
      accounts: {
        work: {
          botToken: "${env:MM_WORK_TOKEN}",
          baseUrl: "https://work.mattermost.com",
        },
        community: {
          botToken: "${env:MM_COMMUNITY_TOKEN}",
          baseUrl: "https://community.mattermost.com",
        },
      },
    },
  },
}
```

### Interactive Elements

Mattermost supports reactions and inline buttons with HMAC-SHA256 verification. Button payloads are verified against `gateway.secret` before being processed.

---

## Twitch

Twitch chat integration enables bot presence in one or more Twitch channels. Token auto-refresh requires a custom Twitch app (tokens from the web generator expire within hours).

### Configuration

```json5
{
  channels: {
    twitch: {
      enabled: true,
      nick: "mybot",
      accessToken: "${env:OPENCLAW_TWITCH_ACCESS_TOKEN}",
      clientId: "${env:TWITCH_CLIENT_ID}",
      channel: "mychannelname",       // Required: target Twitch channel
      requireMention: true,           // Bot responds only when mentioned
      dmPolicy: "pairing",
    },
  },
}
```

Environment variable: `OPENCLAW_TWITCH_ACCESS_TOKEN` is read if the config field is absent.

### OAuth Setup

1. Go to [Twitch Token Generator](https://twitchtokengenerator.com/)
2. Select "Bot Token"
3. Verify `chat:read` and `chat:write` scopes are enabled
4. Copy the access token

For persistent tokens (no manual refresh), create a custom Twitch application at [dev.twitch.tv](https://dev.twitch.tv) and configure:

```json5
{
  channels: {
    twitch: {
      clientSecret: "${env:TWITCH_CLIENT_SECRET}",
      refreshToken: "${env:TWITCH_REFRESH_TOKEN}",
    },
  },
}
```

### Access Control

```json5
{
  channels: {
    twitch: {
      allowedRoles: ["moderator", "vip", "subscriber"],  // Role-based access
      allowFrom: ["123456789"],    // User IDs preferred over names (names can change)
    },
  },
}
```

User IDs are permanent; usernames are not. Use `allowFrom` with numeric user IDs for durable allowlists.

### Message Limits

- 500 characters per message (auto-chunked at word boundaries)
- Session key per account: `agent:<agentId>:twitch:<accountName>`

### Multi-Account

```json5
{
  channels: {
    twitch: {
      accounts: {
        main: { nick: "mainbot", accessToken: "...", channel: "main_channel" },
        alt:  { nick: "altbot",  accessToken: "...", channel: "alt_channel" },
      },
    },
  },
}
```

---

## Zalo

Zalo is a Vietnamese messaging platform. The OpenClaw Zalo channel is **experimental** — DMs are supported; group support is unavailable for Marketplace bots.

```json5
{
  channels: {
    zalo: {
      enabled: true,
      accounts: {
        default: {
          botToken: "${env:ZALO_BOT_TOKEN}",   // Format: numeric_id:secret
          dmPolicy: "pairing",
        },
      },
    },
  },
}
```

Obtain a bot token at [bot.zaloplatforms.com](https://bot.zaloplatforms.com).

### Limitations

| Limitation | Detail |
|------------|--------|
| Text limit | 2000 characters; streaming disabled due to this limit |
| Media cap | 5 MB default (`mediaMaxMb`) |
| Group support | Unavailable for Marketplace bots |
| Images (inbound) | Limited reliability |
| Stickers/voice/video | No agent reply path |

### Delivery Modes

- **Long-polling** (default, no public URL required)
- **Webhook** (requires HTTPS, 8-256 character secret; mutually exclusive with polling)

```bash
# Send a direct message via CLI
openclaw message send --channel zalo --target 123456789 "Hello from OpenClaw"
```

---

## Tlon (Urbit)

Tlon/Urbit is the decentralized network built on Urbit. The OpenClaw Tlon channel connects to a hosted or self-hosted Urbit ship.

### Configuration

```json5
{
  channels: {
    tlon: {
      enabled: true,
      ship: "~sampel-palnet",           // Bot's Urbit ship identifier
      url: "https://your-ship-host",    // Ship host URL
      code: "${env:URBIT_LOGIN_CODE}",  // Current login credential
      ownerShip: "~sampel-palnet",      // Optional: primary authorized ship
    },
  },
}
```

### Access Control

```json5
{
  channels: {
    tlon: {
      dmAllowlist: ["~zod", "~sampel"],   // Leave empty to require owner approval for DMs
      autoAcceptDmInvites: true,           // Auto-accept DM requests from allowlisted ships
      autoAcceptGroupInvites: true,        // Auto-accept all group invitations
    },
  },
}
```

`ownerShip` is automatically authorized everywhere without explicit allowlisting.

### Group and Channel Management

```json5
{
  channels: {
    tlon: {
      autoDiscoverChannels: true,         // Default: auto-discovers all accessible channels
      groupChannels: [                    // Manual pin: format is "chat/~host-ship/channel-name"
        "chat/~zod/general",
        "chat/~sampel/dev-chat",
      ],
      groupChannelRules: [
        {
          channel: "chat/~zod/general",
          mode: "restricted",
          allowedShips: ["~zod", "~sampel"],
        },
      ],
    },
  },
}
```

Group replies require an @ mention by default.

### Local/Private Network

If your Urbit ship is on a private network (LAN, Docker), enable SSRF bypass:

```json5
{
  channels: {
    tlon: {
      allowPrivateNetwork: true,    // Bypass SSRF protections for private hostnames
    },
  },
}
```

Without this flag, the gateway blocks requests to private/internal IP ranges.

### Supported Capabilities

| Feature | Status |
|---------|--------|
| Direct messages | Full support |
| Group @mentions | Full support |
| Thread replies | Full support |
| Markdown formatting | Full support |
| Image uploads | Full support |
| Reactions | Bundled skill only (not native) |
| Polls | Not supported |

---

## Related Topics

- [channel-additional-plugins.md](channel-additional-plugins.md) — Feishu, LINE, Nostr, WeChat
- [channel-configuration.md](channel-configuration.md) — Universal channel config pattern, pairing system
- [channel-discord.md](channel-discord.md) — Discord deep dive
- [channel-telegram.md](channel-telegram.md) — Telegram deep dive
