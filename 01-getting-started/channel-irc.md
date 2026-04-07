# IRC Channel

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/irc.md

---

## Overview

Use IRC when you want OpenClaw in classic channels (`#room`) and direct messages. IRC ships as an extension plugin but is configured in the main config under `channels.irc`.

---

## Quick Start

```json5
{
  channels: {
    irc: {
      enabled: true,
      host: "irc.example.com",
      port: 6697,
      tls: true,
      nick: "openclaw-bot",
      channels: ["#openclaw"],
    },
  },
}
```

Then start/restart the gateway:

```bash
openclaw gateway run
```

> **Prefer a private IRC server** for bot coordination. If using a public IRC network, common choices include Libera.Chat, OFTC, and Snoonet. Avoid predictable public channels for bot or swarm backchannel traffic.

---

## Security Defaults

| Setting | Default |
|---------|---------|
| `dmPolicy` | `"pairing"` |
| `groupPolicy` | `"allowlist"` |
| TLS | Off by default — set `tls: true` unless you intentionally accept plaintext |

---

## Access Control — Two Separate Gates

1. **Channel access** (`groupPolicy` + `groups`): whether the bot accepts messages from a channel at all
2. **Sender access** (`groupAllowFrom` / per-channel `groups["#channel"].allowFrom`): who is allowed to trigger the bot inside that channel

| Config Key | Purpose |
|-----------|---------|
| `channels.irc.allowFrom` | DM allowlist (DM sender access) |
| `channels.irc.groupAllowFrom` | Group sender allowlist (channel sender access) |
| `channels.irc.groups["#channel"]` | Per-channel controls (channel + sender + mention rules) |
| `channels.irc.groupPolicy="open"` | Allow unconfigured channels (still mention-gated by default) |

> **Tip:** Allowlist entries should use stable sender identities (`nick!user@host`). Bare nick matching is mutable and only enabled with `channels.irc.dangerouslyAllowNameMatching: true`.

### Common Gotcha: `allowFrom` is for DMs, Not Channels

If you see logs like `irc: drop group sender alice!ident@host (policy=allowlist)`, it means the sender wasn't allowed for **group/channel** messages. Fix by setting `channels.irc.groupAllowFrom` (global for all channels) or per-channel sender allowlists.

Example — allow anyone in `#tuirc-dev` to talk to the bot:

```json5
{
  channels: {
    irc: {
      groupPolicy: "allowlist",
      groups: {
        "#tuirc-dev": { allowFrom: ["*"] },
      },
    },
  },
}
```

---

## Reply Triggering (Mentions)

By default, OpenClaw is **mention-gated** in group contexts. You may see `drop channel … (missing-mention)` unless the message includes a mention pattern.

To reply in an IRC channel **without needing a mention:**

```json5
{
  channels: {
    irc: {
      groupPolicy: "allowlist",
      groups: {
        "#tuirc-dev": {
          requireMention: false,
          allowFrom: ["*"],
        },
      },
    },
  },
}
```

To allow **all** IRC channels with no mention requirement:

```json5
{
  channels: {
    irc: {
      groupPolicy: "open",
      groups: {
        "*": { requireMention: false, allowFrom: ["*"] },
      },
    },
  },
}
```

---

## Security: Restricting Tools in Public Channels

If you allow `allowFrom: ["*"]` in a public channel, anyone can prompt the bot. Restrict tools to reduce risk:

### Same tools for everyone

```json5
{
  channels: {
    irc: {
      groups: {
        "#tuirc-dev": {
          allowFrom: ["*"],
          tools: {
            deny: ["group:runtime", "group:fs", "gateway", "nodes", "cron", "browser"],
          },
        },
      },
    },
  },
}
```

### Different tools per sender

Use `toolsBySender` to apply stricter policies to the general public and a looser one to your nick:

```json5
{
  channels: {
    irc: {
      groups: {
        "#tuirc-dev": {
          allowFrom: ["*"],
          toolsBySender: {
            "*": {
              deny: ["group:runtime", "group:fs", "gateway", "nodes", "cron", "browser"],
            },
            "id:eigen": {
              deny: ["gateway", "nodes", "cron"],
            },
          },
        },
      },
    },
  },
}
```

> **Note:** `toolsBySender` keys should use `id:` prefix for IRC sender identity values. Legacy unprefixed keys are still accepted and matched as `id:`. The first matching sender policy wins; `"*"` is the wildcard fallback.

---

## NickServ

To identify with NickServ after connect:

```json5
{
  channels: {
    irc: {
      nickserv: {
        enabled: true,
        service: "NickServ",
        password: "your-nickserv-password",
      },
    },
  },
}
```

One-time registration on connect (disable after the nick is registered):

```json5
{
  channels: {
    irc: {
      nickserv: {
        register: true,
        registerEmail: "bot@example.com",
      },
    },
  },
}
```

---

## Environment Variables (Default Account)

| Variable | Description |
|----------|-------------|
| `IRC_HOST` | IRC server hostname |
| `IRC_PORT` | IRC server port |
| `IRC_TLS` | Enable TLS (`true`/`false`) |
| `IRC_NICK` | Bot nickname |
| `IRC_USERNAME` | IRC username |
| `IRC_REALNAME` | IRC real name |
| `IRC_PASSWORD` | IRC server password |
| `IRC_CHANNELS` | Comma-separated channel list |
| `IRC_NICKSERV_PASSWORD` | NickServ password |
| `IRC_NICKSERV_REGISTER_EMAIL` | NickServ registration email |

Env vars apply only to the **default** account. Other accounts must use config values.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Bot connects but never replies in channels | Verify `channels.irc.groups` **and** whether mention-gating is dropping messages (`missing-mention`). Set `requireMention:false` for the channel if you want replies without pings. |
| Login fails | Verify nick availability and server password |
| TLS fails on a custom network | Verify host/port and certificate setup |

---

## Related Documents

- [Channel Configuration](channel-configuration.md)
- [Channel Matrix](channel-matrix.md)
- [Channel Mattermost](channel-mattermost.md)
- [Access Control](../04-security/access-control.md)
