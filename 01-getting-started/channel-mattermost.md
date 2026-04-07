# Mattermost Channel

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/mattermost.md

---

## Overview

Mattermost is a self-hostable team messaging platform. OpenClaw ships a bundled Mattermost plugin supporting channels, groups, DMs, reactions, interactive buttons, and native slash commands via bot token + WebSocket events.

---

## Bundled Plugin

Mattermost ships as a bundled plugin in current OpenClaw releases — no separate install required for normal packaged builds.

For older builds or custom installs:

```bash
# Install via npm
openclaw plugins install @openclaw/mattermost

# Install from local checkout
openclaw plugins install ./path/to/local/mattermost-plugin
```

---

## Quick Setup

**Minimum required:**
1. Create a Mattermost bot account and copy the **bot token**
2. Copy the Mattermost **base URL** (e.g., `https://chat.example.com`)
3. Configure OpenClaw and start the gateway

```json5
{
  channels: {
    mattermost: {
      enabled: true,
      botToken: "mm-token",
      baseUrl: "https://chat.example.com",
      dmPolicy: "pairing",
    },
  },
}
```

---

## Environment Variables (Default Account)

| Variable | Description |
|----------|-------------|
| `MATTERMOST_BOT_TOKEN` | Bot token |
| `MATTERMOST_URL` | Mattermost base URL |

Env vars apply only to the **default** account. Other accounts must use config values.

---

## Chat Modes

| Mode | Behavior |
|------|---------|
| `oncall` | **Default.** Respond only when @mentioned in channels |
| `onmessage` | Respond to every channel message |
| `onchar` | Respond when a message starts with a trigger prefix |

```json5
{
  channels: {
    mattermost: {
      chatmode: "onchar",
      oncharPrefixes: [">", "!"],
    },
  },
}
```

> `onchar` still responds to explicit @mentions.

---

## Threading and Sessions

Control whether channel/group replies start a thread or stay in the main channel:

| `replyToMode` | Behavior |
|--------------|---------|
| `off` | **Default.** Only reply in a thread when the inbound post is already in one |
| `first` | Start a thread under top-level channel/group posts; route conversation to thread-scoped session |
| `all` | Same as `first` for Mattermost today |

```json5
{
  channels: {
    mattermost: {
      replyToMode: "all",
    },
  },
}
```

---

## Native Slash Commands

Opt-in to native slash commands that Mattermost registers as `/oc_*`:

```json5
{
  channels: {
    mattermost: {
      commands: {
        native: true,
        nativeSkills: true,
        callbackPath: "/api/channels/mattermost/command",
        // Use when Mattermost cannot reach the gateway directly:
        callbackUrl: "https://gateway.example.com/api/channels/mattermost/command",
      },
    },
  },
}
```

> **Reachability requirement:** The callback endpoint must be reachable from the Mattermost server. Do not set `callbackUrl` to `localhost` unless Mattermost runs on the same host/network namespace.

> **Mattermost egress allowlist:** If your callback targets private/tailnet/internal addresses, set Mattermost `ServiceSettings.AllowedUntrustedInternalConnections` to include the callback host/domain.

---

## Access Control

### DM Access

| Setting | Description |
|---------|-------------|
| `dmPolicy: "pairing"` | **Default.** Unknown senders get a pairing code |
| `dmPolicy: "open"` | Allow all DMs (requires `allowFrom: ["*"]`) |

```bash
openclaw pairing list mattermost
openclaw pairing approve mattermost <CODE>
```

### Channel Access

```json5
{
  channels: {
    mattermost: {
      groupPolicy: "open",
      groups: {
        "*": { requireMention: true },
        "team-channel-id": { requireMention: false },
      },
    },
  },
}
```

> `@username` matching is mutable — only enable with `channels.mattermost.dangerouslyAllowNameMatching: true`.

---

## Outbound Delivery Targets

| Target Format | Delivers To |
|--------------|------------|
| `channel:<id>` | A specific channel |
| `user:<id>` | A DM to a specific user |
| `@username` | A DM (resolved via Mattermost API) |

> **Bare opaque IDs** are ambiguous in Mattermost (user ID vs channel ID). OpenClaw resolves them **user-first**. Always use explicit prefixes for deterministic behavior.

---

## Interactive Buttons

Enable buttons for interactive responses:

```json5
{
  channels: {
    mattermost: {
      capabilities: ["inlineButtons"],
    },
  },
}
```

Use `message action=send` with a `buttons` parameter (2D array of rows):

```
message action=send channel=mattermost target=channel:<channelId> buttons=[[{"text":"Yes","callback_data":"yes"},{"text":"No","callback_data":"no"}]]
```

Button fields:
- `text` (required): display label
- `callback_data` (required): value sent back on click
- `style` (optional): `"default"`, `"primary"`, or `"danger"`

> **Important for external scripts:** Button action `id` must be **alphanumeric only** (`[a-zA-Z0-9]`) — hyphens and underscores break Mattermost's action router. Attachments go in `props.attachments`, not top-level `attachments`.

**HMAC verification:** Button callbacks use HMAC-SHA256 (automatic, no config needed for agent-generated buttons). External scripts must generate tokens — see the official docs for the signing algorithm.

---

## Reactions (Message Tool)

```
message action=react channel=mattermost target=channel:<channelId> messageId=<postId> emoji=thumbsup
message action=react channel=mattermost target=channel:<channelId> messageId=<postId> emoji=thumbsup remove=true
```

- `emoji` accepts names like `thumbsup` or `:+1:` (colons are optional)
- Set `remove=true` (boolean) to remove a reaction

---

## DM Channel Retry

Tune retry behavior for DM channel creation failures:

```json5
{
  channels: {
    mattermost: {
      dmChannelRetry: {
        maxRetries: 3,
        initialDelayMs: 1000,
        maxDelayMs: 10000,
        timeoutMs: 30000,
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
    mattermost: {
      accounts: {
        default: { name: "Primary", botToken: "mm-token", baseUrl: "https://chat.example.com" },
        alerts: { name: "Alerts", botToken: "mm-token-2", baseUrl: "https://alerts.example.com" },
      },
    },
  },
}
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| No replies in channels | Check the bot is in the channel; verify mention-gating (`oncall`), trigger prefix (`onchar`), or set `chatmode: "onmessage"` |
| Auth errors | Check bot token, base URL, and enabled status |
| Native slash commands return `Unauthorized: invalid command token` | Registration failed or callback is hitting wrong gateway/account; check logs for registration errors |
| Buttons appear as white boxes | Check that each button has both `text` and `callback_data` fields |
| Buttons render but clicks do nothing | Verify `AllowedUntrustedInternalConnections` in Mattermost and `EnablePostActionIntegration: true` in ServiceSettings |
| Buttons return 404 on click | Button `id` contains hyphens or underscores — use alphanumeric only |
| Gateway logs `invalid _token` | HMAC mismatch; check sorted keys and compact JSON (no spaces) in signing |
| Confirmation shows raw ID instead of button name | `context.action_id` does not match the button's `id` |

---

## Related Documents

- [Channel Configuration](channel-configuration.md)
- [Channel Matrix](channel-matrix.md)
- [Channel Microsoft Teams](channel-msteams.md)
- [Channel IRC](channel-irc.md)
- [Access Control](../04-security/access-control.md)
