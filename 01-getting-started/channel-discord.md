# Discord Channel: Setup and Configuration Guide

**Last Updated**: 2026-04-09 (Cycle 19 — corrected dmPolicy flat form, guilds keyed-object format)
**Confidence**: Verified (official docs, Developer Portal steps) + Community-reported (advanced patterns)
**Sources**:
- https://docs.openclaw.ai/channels/discord
- https://open-claw.bot/docs/channels/discord/
- https://open-claw.me/channels/discord
- https://lumadock.com/tutorials/connect-openclaw-to-discord
- https://www.stack-junkie.com/blog/openclaw-discord-setup-guide
- https://cybernews.com/best-web-hosting/run-ai-discord-agent-with-openclaw/

## Overview

The Discord channel connects your OpenClaw gateway to Discord as a bot. It supports server (guild) channels, DMs, thread-specific sessions, and multi-server configurations. Session isolation is automatic: DMs use the agent's main session while each guild channel gets an isolated session, preventing context leakage between servers.

---

## Prerequisites

- Discord account with Developer access
- A server where you have "Manage Server" permissions (for testing)
- OpenClaw gateway installed and running

---

## Step 1: Create a Discord Application and Bot

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications)
2. Click **New Application** — give it a name (e.g., "My OpenClaw")
3. Navigate to **Bot** in the left sidebar
4. Click **Add Bot** → confirm

### Enable Required Intents

Under the Bot settings, scroll to **Privileged Gateway Intents** and enable:

| Intent | Required | Purpose |
|--------|----------|---------|
| Message Content Intent | **Yes** | Read message content (most common setup error if missing) |
| Server Members Intent | Optional | Member lookups, @mention resolution |
| Presence Intent | Optional | User online status awareness |

5. Click **Save Changes**
6. Under **Token**, click **Reset Token** and copy it — this is your `DISCORD_BOT_TOKEN`

> Store this token in an environment variable, not in the config file directly.

---

## Step 2: Generate an OAuth2 Invite URL

1. Go to **OAuth2 → URL Generator** in the sidebar
2. Under **Scopes**, select: `bot`, `applications.commands`
3. Under **Bot Permissions**, select:
   - Read Messages/View Channels
   - Send Messages
   - Send Messages in Threads
   - Embed Links
   - Attach Files
   - Read Message History
   - Use Slash Commands
4. Copy the generated URL and open it in a browser to add the bot to your server

---

## Step 3: Configure OpenClaw

Add the Discord channel configuration to `~/.openclaw/openclaw.json`:

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "${DISCORD_BOT_TOKEN}",
      dmPolicy: "pairing",            // recommended
      groupPolicy: "allowlist",       // block all guilds not explicitly configured
      guilds: {
        "YOUR_GUILD_ID": {            // right-click server → Copy Server ID
          channels: {
            "YOUR_CHANNEL_ID": {      // right-click channel → Copy Channel ID
              allow: true,
            },
          },
        },
      },
    },
  },
}
```

### Environment Variable Setup

```bash
# Add to ~/.zshrc or ~/.bashrc
export DISCORD_BOT_TOKEN="YOUR_TOKEN_HERE"
```

Note: the `DISCORD_BOT_TOKEN` environment variable only applies to the **default** account. For named accounts, set the token directly in config. OpenClaw handles the Discord API "Bot " prefix internally — do not include it in the env var value.

---

## Step 4: Enable Developer Mode in Discord

To get Guild IDs and Channel IDs:

1. Discord Settings → Advanced → Enable **Developer Mode**
2. Right-click your server name → **Copy Server ID** (Guild ID)
3. Right-click a channel → **Copy Channel ID**

---

## Step 5: Pair and Test

```bash
# Restart gateway to load new config
openclaw gateway restart

# In Discord, DM your bot or type in the configured channel:
/pair
# The bot responds with an 8-character pairing code
# Enter it in the Control UI → Nodes → Pair
```

---

## DM Policy Options

| Policy | Behavior | When to Use |
|--------|----------|-------------|
| `pairing` | Requires pairing handshake to allow DMs | Recommended for personal bots |
| `allowlist` | Only explicitly listed Discord user IDs can DM | Team or restricted bots |
| `open` | Anyone can DM (not recommended) | Public bots only, with sandboxing |
| `disabled` | No DMs accepted at all | Channel-only bots |

---

## Group (Guild) Policy Options

| Policy | Behavior |
|--------|----------|
| `allowlist` | Only guilds in the `guilds[]` config array can use the bot |
| `open` | Any server the bot is in can use it |
| `disabled` | No guild channel messages accepted (DM-only mode) |

---

## Session Isolation Behavior

Discord sessions behave differently from messaging channels:

| Message Type | Session |
|-------------|---------|
| DM | Main agent session (persistent across DMs) |
| Guild channel message | Channel-specific isolated session |
| Thread | Thread-specific isolated session |
| Different guild channels | Separate isolated sessions per channel |

This means context from your work Discord server never leaks into your personal server, even if the same bot is in both.

---

## Advanced Configuration

### Multi-Server Setup

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "${DISCORD_BOT_TOKEN}",
      groupPolicy: "allowlist",
      guilds: {
        "WORK_GUILD_ID": {
          channels: {
            "general-channel-id": { allow: true },
            "dev-channel-id":     { allow: true },
          },
        },
        "PERSONAL_GUILD_ID": {
          channels: {
            "ai-channel-id": { allow: true },
          },
        },
      },
    },
  },
}
```

### Multi-Agent Discord Routing

Route different guild channels to different agents:

```json5
{
  agents: {
    routing: [
      {
        channel: "discord",
        guild: "WORK_GUILD_ID",
        agent: "work",
      },
      {
        channel: "discord",
        guild: "PERSONAL_GUILD_ID",
        agent: "personal",
      },
    ],
  },
}
```

### Slash Commands

OpenClaw Discord bot registers slash commands automatically. The primary command is `/pair` for DM pairing. Additional slash commands are available if the `applications.commands` scope was granted during OAuth2 setup.

### Thread Support

The bot can read and respond in threads. Each thread maintains its own isolated session context, making threads useful for project-specific conversations without polluting the main channel session.

---

## Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Bot not responding in channels | Message Content Intent not enabled | Developer Portal → Bot → Enable Message Content Intent |
| Bot responds in DMs but not channels | `groupPolicy: "allowlist"` and guild not listed | Add guild to `guilds[]` in config |
| "Missing Access" error | Bot missing channel permissions | Reinvite with correct permissions or edit role in Discord |
| Slash commands not showing | Missing `applications.commands` scope | Reinvite bot with `applications.commands` scope |
| Bot in server but ignoring all channels | Channel not in `channels[]` allowlist | Add the channel ID to the guild's `channels[]` list |
| Pairing code never arrives | Firewall blocking bot token outbound connection | Check network / proxy settings |

---

## Security Best Practices

1. Use `groupPolicy: "allowlist"` — never `"open"` unless you intend a public bot
2. Store the bot token in an environment variable, not the config file
3. For public bots: enable sandbox mode on the agent
4. Rotate the bot token in the Developer Portal if it's been exposed
5. Limit channel access to specific channels, not the entire server

---

## Related Topics
- [channel-configuration.md](channel-configuration.md) — Overview of all 20+ channels
- [../04-security/access-control.md](../04-security/access-control.md) — DM pairing and allowlisting
- [../06-models/multi-agent-patterns.md](../06-models/multi-agent-patterns.md) — Per-channel agent routing
- [channel-telegram.md](channel-telegram.md) — Telegram channel guide
- [channel-slack.md](channel-slack.md) — Slack channel guide
