# Twitch Channel

**Last Updated**: 2026-04-07 (Session 17 — IRC connection, token refresh, role-based access, multi-account)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/twitch.md (2026-04-07)

---

## Overview

Twitch chat support via IRC connection. OpenClaw connects as a Twitch user (bot account) to receive and send messages in channels.

**Supported:** Text messages, role-based access control, multi-account, token refresh.
**Not supported:** Reactions, media, whispers, EventSub.

---

## Plugin Setup

Twitch ships as a **bundled plugin** in current OpenClaw releases — no separate install needed.

```bash
# Manual install (older builds or custom installs)
openclaw plugins install @openclaw/twitch

# Local checkout
openclaw plugins install ./path/to/local/twitch-plugin
```

---

## Quick Setup

1. Create a dedicated Twitch account for the bot (or use an existing account)
2. Generate credentials at [Twitch Token Generator](https://twitchtokengenerator.com/):
   - Select **Bot Token**
   - Verify scopes `chat:read` and `chat:write` are selected
   - Copy the **Client ID** and **Access Token**
3. Find your Twitch user ID at https://www.streamweasels.com/tools/convert-twitch-username-to-user-id/
4. Configure the token:
   - Env: `OPENCLAW_TWITCH_ACCESS_TOKEN=...` (default account only)
   - Or config: `channels.twitch.accessToken`
   - If both are set, config takes precedence (env fallback is default-account only)
5. Start the gateway

**Important:** Always add access control (`allowFrom` or `allowedRoles`) to prevent unauthorized users from triggering the bot. `requireMention` defaults to `true`.

---

## Minimal Config

```json5
{
  channels: {
    twitch: {
      enabled: true,
      username: "mybotaccount",        // Bot's Twitch account
      accessToken: "oauth:abc123...",  // OAuth Access Token
      clientId: "xyz789...",           // Client ID from Token Generator
      channel: "yourstreamchannel",    // Which chat room to join
      allowFrom: ["123456789"],        // Your Twitch user ID (recommended)
    },
  },
}
```

**Use user IDs, not usernames** — usernames can change (allowing impersonation). User IDs are permanent.

---

## Token Refresh

Tokens from Twitch Token Generator cannot be automatically refreshed — regenerate when expired.

For automatic token refresh, create your own app at [Twitch Developer Console](https://dev.twitch.tv/console) and add:

```json5
{
  channels: {
    twitch: {
      clientSecret: "your_client_secret",
      refreshToken: "your_refresh_token",
    },
  },
}
```

The bot automatically refreshes tokens before expiration and logs refresh events.

---

## Access Control

### Allowlist by User ID (Most Secure)

```json5
{
  channels: {
    twitch: {
      allowFrom: ["123456789", "987654321"],
    },
  },
}
```

### Role-Based Access

```json5
{
  channels: {
    twitch: {
      allowedRoles: ["moderator", "vip"],
    },
  },
}
```

**Available roles:** `"moderator"`, `"owner"`, `"vip"`, `"subscriber"`, `"all"`

`allowFrom` is a hard allowlist. When set, only those user IDs are allowed (regardless of `allowedRoles`). Use `allowedRoles` only when you want role-based access without a hard ID list.

### Disable @mention Requirement

```json5
{
  channels: {
    twitch: {
      requireMention: false,  // default: true
    },
  },
}
```

---

## Multi-Account Support

One bot account, two channels:

```json5
{
  channels: {
    twitch: {
      accounts: {
        channel1: {
          username: "mybotaccount",
          accessToken: "oauth:abc123...",
          clientId: "xyz789...",
          channel: "first_stream",
        },
        channel2: {
          username: "mybotaccount",
          accessToken: "oauth:def456...",
          clientId: "uvw012...",
          channel: "second_stream",
        },
      },
    },
  },
}
```

**Note:** Each account needs its own token (one token per channel).

---

## Full Config Reference

| Field | Type | Description |
|-------|------|-------------|
| `username` | string | Bot's Twitch account name |
| `accessToken` | string | OAuth access token with `chat:read` and `chat:write` |
| `clientId` | string | Twitch Client ID (from Token Generator or your app) |
| `channel` | string | Channel to join (required) |
| `enabled` | boolean | Enable this account (default: `true`) |
| `clientSecret` | string | Optional: for automatic token refresh |
| `refreshToken` | string | Optional: for automatic token refresh |
| `expiresIn` | number | Token expiry in seconds |
| `obtainmentTimestamp` | number | Token obtained timestamp (ms) |
| `allowFrom` | string[] | User ID allowlist |
| `allowedRoles` | string[] | Role-based access: `"moderator"` \| `"owner"` \| `"vip"` \| `"subscriber"` \| `"all"` |
| `requireMention` | boolean | Require @mention (default: `true`) |

---

## Message Limits

- **500 characters** per message (auto-chunked at word boundaries)
- Markdown is stripped before chunking
- No custom rate limiting (uses Twitch's built-in rate limits)

---

## Tool Actions

The agent can call the `twitch` tool with action `send`:

```json5
{
  action: "twitch",
  params: {
    message: "Hello Twitch!",
    to: "#mychannel",
  },
}
```

---

## Troubleshooting

**Run diagnostics first:**
```bash
openclaw doctor
openclaw channels status --probe
```

| Issue | Check |
|-------|-------|
| Bot does not respond | Verify user ID is in `allowFrom`; or remove `allowFrom` and set `allowedRoles: ["all"]` to test |
| Authentication errors | Verify `accessToken` starts with `oauth:` prefix; check `chat:read`/`chat:write` scopes |
| Token refresh not working | Ensure both `clientSecret` and `refreshToken` are set |

**Token refresh log pattern:**
```
Using env token source for mybot
Access token refreshed for user 123456 (expires in 14400s)
```

If you see `"token refresh disabled (no refresh token)"` — set both `clientSecret` and `refreshToken`.

---

## Safety & Ops

- **Treat tokens like passwords** — never commit tokens to git
- **Use automatic token refresh** for long-running bots
- **Use user ID allowlists** instead of usernames for access control
- **Monitor logs** for token refresh events and connection status
- **Scope tokens minimally** — only request `chat:read` and `chat:write`
- **If stuck**: restart the gateway after confirming no other process owns the session

---

## Related Topics

- [Channels Overview](channel-configuration.md) — all supported channels
- [Channel Routing](channel-routing.md) — session routing for messages
- [Security Hardening](../04-security/security-hardening.md) — access model
