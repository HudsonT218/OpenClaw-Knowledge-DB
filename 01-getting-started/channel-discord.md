# Discord Channel

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/discord.md
- https://docs.openclaw.ai/concepts/streaming.md
- https://docs.openclaw.ai/tools/subagents

---

## Overview

Discord is the most popular channel for community and team use. OpenClaw ships a bundled Discord plugin supporting DMs, guild channels, threads, reactions, preview streaming, and thread-bound subagent sessions.

> **Recommendation:** Set `requireMention: true` in servers so the bot only activates when @mentioned.

---

## Quick Setup

1. Create a Discord application at [discord.com/developers/applications](https://discord.com/developers/applications)
2. Under **Bot**, create a bot user and copy the **bot token**
3. Enable **Message Content Intent** under Privileged Gateway Intents
4. Invite the bot to your server with permissions: `Send Messages`, `Read Message History`, `Add Reactions`, `Use Slash Commands`
5. Configure OpenClaw:

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "YOUR_BOT_TOKEN",
      dm: {
        enabled: true,
        allowFrom: ["YOUR_USER_ID"],
      },
    },
  },
}
```

6. Start the gateway: `openclaw gateway run`

---

## Minimal Config

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "YOUR_BOT_TOKEN",
      dm: {
        enabled: true,
        allowFrom: ["123456789012345678"],  // your Discord user ID
      },
    },
  },
}
```

---

## Guild (Server) Config

Restrict the bot to specific channels within your server:

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "YOUR_BOT_TOKEN",
      guilds: {
        "123456789012345678": {
          slug: "my-server",           // human-readable label
          requireMention: true,        // must @mention the bot
          channels: {
            "111111111111111111": { allow: true },               // allow all
            "222222222222222222": { allow: true, requireMention: true },
          },
        },
      },
    },
  },
}
```

### Getting Discord IDs

Enable **Developer Mode** in Discord settings (`User Settings → Advanced → Developer Mode`), then:
- **User ID**: Right-click a user → Copy User ID
- **Server ID**: Right-click the server icon → Copy Server ID
- **Channel ID**: Right-click the channel name → Copy Channel ID

---

## DM Configuration

```json5
{
  channels: {
    discord: {
      dm: {
        enabled: true,
        dmPolicy: "pairing",           // "pairing" | "allowlist" | "open"
        allowFrom: ["123456789012345678"],
      },
    },
  },
}
```

DMs are separate from guild channels — they use the `dm.*` config block.

---

## Preview Streaming

Discord supports live-update preview streaming: OpenClaw sends an initial placeholder message and edits it as the response generates.

```json5
{
  channels: {
    discord: {
      blockStreaming: true,           // enable streaming updates
      maxLinesPerMessage: 17,        // split tall replies (default: 17)
    },
  },
}
```

> OpenClaw uses edit-based streaming (not token deltas). The message appears immediately and grows until complete.

---

## Thread-Bound Subagents

Discord threads are the native surface for subagent isolation. Spawn a subagent bound to a thread:

```json5
// via sessions_spawn tool
{
  task: "Research this topic in depth",
  thread: true,           // OpenClaw creates a Discord thread for this run
  mode: "run",
  cleanup: "keep",
}
```

When `thread: true`:
- OpenClaw creates a Discord thread on the triggering message
- The subagent posts results inside that thread
- Multiple subagents can run in parallel, each in its own thread

---

## Multi-Guild Setup

Connect to multiple Discord servers with one bot:

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "YOUR_BOT_TOKEN",
      guilds: {
        "GUILD_ID_1": {
          slug: "work-server",
          requireMention: true,
          channels: { "CHANNEL_ID": { allow: true } },
        },
        "GUILD_ID_2": {
          slug: "personal-server",
          requireMention: false,
          channels: { "CHANNEL_ID": { allow: true } },
        },
      },
    },
  },
}
```

---

## Reactions

OpenClaw can add reactions to Discord messages (acknowledgment, status):

```json5
{
  messages: {
    ackReaction: "👀",
    ackReactionScope: "group-mentions",   // or "all" / "dms"
  },
}
```

See [Reactions Tool](../03-optimal-setups/reactions-tool.md) for full reaction tool config.

---

## Routing Multiple Agents

Route specific channels to dedicated agents:

```json5
{
  agents: {
    list: [
      { id: "main", default: true },
      { id: "work", workspace: "~/.openclaw/workspace-work" },
    ],
  },
  channels: {
    discord: {
      guilds: {
        "GUILD_ID": {
          channels: {
            "GENERAL_CHANNEL_ID": { allow: true },
            "WORK_CHANNEL_ID": { allow: true, agentId: "work" },
          },
        },
      },
    },
  },
}
```

---

## dmScope for Shared Bots

When multiple users DM the same bot, isolate their context:

```json5
{
  session: { dmScope: "per-channel-peer" },
  channels: {
    discord: {
      dm: {
        enabled: true,
        dmPolicy: "allowlist",
        allowFrom: ["USER_1_ID", "USER_2_ID"],
      },
    },
  },
}
```

---

## Environment Variables

| Variable | Description |
|----------|-------------|
| `DISCORD_TOKEN` | Bot token |

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Bot connects but never responds in a channel | Verify the channel is in `guilds.<id>.channels` with `allow: true`; check `requireMention` |
| Bot doesn't see message content | Enable **Message Content Intent** in the Discord Developer Portal |
| Bot responds to every message | Set `requireMention: true` in guild/channel config |
| Thread subagents not appearing | Ensure `thread: true` in `sessions_spawn` and the bot has `Create Threads` permission |
| Preview streaming jumps | Normal behavior — edits are batched, not per-token |
| 403 on reactions | Add `Add Reactions` permission when inviting the bot |

---

## Related Documents

- [Channel Configuration](channel-configuration.md)
- [Channel Routing](channel-routing.md)
- [Streaming Guide](../03-optimal-setups/streaming-guide.md)
- [Sub-Agents Guide](../06-models/subagents-guide.md)
- [Reactions Tool](../03-optimal-setups/reactions-tool.md)
- [Access Control](../04-security/access-control.md)
