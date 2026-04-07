# Matrix Channel

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/matrix.md

---

## Overview

Matrix is a decentralized messaging protocol. OpenClaw's Matrix bundled plugin uses `matrix-js-sdk` and supports DMs, rooms, threads, media, reactions, polls, location, and E2EE.

---

## Bundled Plugin

Matrix ships as a bundled plugin in current OpenClaw releases — no separate install required.

For older builds or custom installs:

```bash
# Install from npm
openclaw plugins install @openclaw/matrix

# Install from a local checkout
openclaw plugins install ./path/to/local/matrix-plugin
```

---

## Setup

1. Ensure the Matrix plugin is available (bundled in current releases)
2. Create a Matrix account on your homeserver
3. Configure `channels.matrix` with either:
   - `homeserver` + `accessToken`, or
   - `homeserver` + `userId` + `password`
4. Restart the gateway
5. Start a DM with the bot or invite it to a room

### Interactive Setup

```bash
openclaw channels add
openclaw configure --section channels
```

The wizard asks for:
- Homeserver URL
- Auth method: access token or password
- User ID (only if you choose password auth)
- Optional device name
- Whether to enable E2EE
- Whether to configure Matrix room access now

---

## Minimal Configs

### Token-Based Setup

```json5
{
  channels: {
    matrix: {
      enabled: true,
      homeserver: "https://matrix.example.org",
      accessToken: "syt_xxx",
      dm: { policy: "pairing" },
    },
  },
}
```

### Password-Based Setup (Token Cached After Login)

```json5
{
  channels: {
    matrix: {
      enabled: true,
      homeserver: "https://matrix.example.org",
      userId: "@bot:example.org",
      password: "replace-me",
      deviceName: "OpenClaw Gateway",
    },
  },
}
```

---

## Practical Baseline Config

With DM pairing, room allowlist, and E2EE enabled:

```json5
{
  channels: {
    matrix: {
      enabled: true,
      homeserver: "https://matrix.example.org",
      accessToken: "syt_xxx",
      encryption: true,

      dm: {
        policy: "pairing",
        sessionScope: "per-room",
        threadReplies: "off",
      },

      groupPolicy: "allowlist",
      groupAllowFrom: ["@admin:example.org"],
      groups: {
        "!roomid:example.org": {
          requireMention: true,
        },
      },
    },
  },
}
```

---

## Auto-Join Behavior

> **Important:** `channels.matrix.autoJoin` defaults to `off`. If unset, the bot will not join invited rooms or fresh DM-style invites — it will not appear in new groups or invited DMs unless you join manually first.

| `autoJoin` Value | Behavior |
|-----------------|---------|
| `off` | **Default.** Bot does not auto-join any invites |
| `"allowlist"` | Only join invites from `autoJoinAllowlist` |
| `"always"` | Join every invite |

### Allowlist Example

```json5
{
  channels: {
    matrix: {
      autoJoin: "allowlist",
      autoJoinAllowlist: ["!ops:example.org", "#support:example.org"],
      groups: {
        "!ops:example.org": {
          requireMention: true,
        },
      },
    },
  },
}
```

### Join Every Invite

```json5
{
  channels: {
    matrix: {
      autoJoin: "always",
    },
  },
}
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `MATRIX_HOMESERVER` | Homeserver URL |
| `MATRIX_ACCESS_TOKEN` | Access token |
| `MATRIX_USER_ID` | Bot's Matrix user ID |
| `MATRIX_PASSWORD` | Bot's password |
| `MATRIX_DEVICE_ID` | Device ID |
| `MATRIX_DEVICE_NAME` | Device name |

For non-default accounts, use account-scoped env vars:

```
MATRIX_<ACCOUNT_ID>_HOMESERVER
MATRIX_<ACCOUNT_ID>_ACCESS_TOKEN
MATRIX_<ACCOUNT_ID>_USER_ID
...
```

**Important:** Punctuation in account IDs is escaped. For example, `-` becomes `_X2D_`, so account `ops-bot` maps to `MATRIX_OPS_X2D_BOT_*`.

---

## Credential Storage

Cached credentials are stored in `~/.openclaw/credentials/matrix/`:
- Default account: `credentials.json`
- Named accounts: `credentials-<account>.json`

When cached credentials exist there, OpenClaw treats Matrix as configured even if current auth is not set directly in config.

---

## Access Control

### DM Access

| `dm.policy` | Behavior |
|------------|---------|
| `"pairing"` | **Default.** Unknown senders get a pairing code |
| `"open"` | Allow all DMs |
| `"allowlist"` | Only senders in `allowFrom` |

### Room (Group) Access

```json5
{
  channels: {
    matrix: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["@trusted-user:example.org"],
      groups: {
        "!room:example.org": {
          requireMention: true,
          allowFrom: ["@admin:example.org", "@mod:example.org"],
        },
      },
    },
  },
}
```

---

## Room Identity

- Runtime room/session identity uses the **stable Matrix room ID** (`!room:server`)
- Room-declared aliases (`#alias:server`) are only used as lookup inputs, not as the long-term session key
- To resolve room names before saving them: `openclaw channels resolve --channel matrix "Project Room"`

---

## Wizard Notes

- DM allowlist prompts accept full `@user:server` values immediately
- Room allowlist prompts accept room IDs and aliases directly
- When adding another Matrix account interactively, the entered account name is normalized to the account ID (e.g., `Ops Bot` → `ops-bot`)
- Wizard offers env-var shortcut if Matrix auth env vars already exist for the selected account and no Matrix auth is saved in config

---

## Multi-Account

```json5
{
  channels: {
    matrix: {
      accounts: {
        default: {
          homeserver: "https://matrix.example.org",
          accessToken: "syt_xxx",
        },
        work: {
          homeserver: "https://matrix.work.org",
          accessToken: "syt_work_xxx",
          encryption: true,
        },
      },
    },
  },
}
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Bot not joining rooms | Check `autoJoin` setting — it defaults to `off`. Set `autoJoin: "allowlist"` or `"always"` |
| Not responding in rooms | Check `groupPolicy` and `requireMention` settings |
| E2EE issues | Verify encryption is enabled and the device has verified keys |
| Cached credentials cause issues | Delete `~/.openclaw/credentials/matrix/credentials.json` and re-run `openclaw channels login` |
| Room name doesn't resolve in wizard | Use full room ID (`!room:server`) or alias (`#alias:server`) instead of display name |

---

## Related Documents

- [Channel Configuration](channel-configuration.md)
- [Channel Mattermost](channel-mattermost.md)
- [Channel Microsoft Teams](channel-msteams.md)
- [Channel IRC](channel-irc.md)
- [Access Control](../04-security/access-control.md)
