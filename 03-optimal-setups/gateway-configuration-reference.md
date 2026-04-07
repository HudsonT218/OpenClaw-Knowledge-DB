# Gateway Configuration Reference

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/configuration-reference.md

---

## Overview

Every field available in `~/.openclaw/openclaw.json`. For a task-oriented overview, see [Configuration](gateway-configuration.md).

Config format is **JSON5** (comments + trailing commas allowed). All fields are optional — OpenClaw uses safe defaults when omitted.

---

## Channels

Each channel starts automatically when its config section exists (unless `enabled: false`).

### DM and Group Access Policies

All channels support DM policies and group policies:

| DM Policy | Behavior |
|-----------|----------|
| `pairing` (default) | Unknown senders get a one-time pairing code; owner must approve |
| `allowlist` | Only senders in `allowFrom` (or paired allow store) |
| `open` | Allow all inbound DMs (requires `allowFrom: ["*"]`) |
| `disabled` | Ignore all inbound DMs |

| Group Policy | Behavior |
|-------------|----------|
| `allowlist` (default) | Only groups matching the configured allowlist |
| `open` | Bypass group allowlists (mention-gating still applies) |
| `disabled` | Block all group/room messages |

Notes:
- `channels.defaults.groupPolicy` sets the default when a provider's `groupPolicy` is unset
- Pairing codes expire after 1 hour
- Pending DM pairing requests capped at **3 per channel**
- If a provider block is missing entirely, runtime group policy falls back to `allowlist` (fail-closed) with a startup warning

### Channel Model Overrides

Pin specific channel IDs to a model:

```json5
{
  channels: {
    modelByChannel: {
      discord: {
        "123456789012345678": "anthropic/claude-opus-4-6",
      },
      slack: {
        C1234567890: "openai/gpt-4.1",
      },
      telegram: {
        "-1001234567890": "openai/gpt-4.1-mini",
        "-1001234567890:topic:99": "anthropic/claude-sonnet-4-6",
      },
    },
  },
}
```

### Channel Defaults

```json5
{
  channels: {
    defaults: {
      groupPolicy: "allowlist",      // open | allowlist | disabled
      contextVisibility: "all",       // all | allowlist | allowlist_quote
      heartbeat: {
        showOk: false,
        showAlerts: true,
        useIndicator: true,
      },
    },
  },
}
```

---

## WhatsApp

```json5
{
  channels: {
    whatsapp: {
      dmPolicy: "pairing",
      allowFrom: ["+15555550123"],
      textChunkLimit: 4000,
      chunkMode: "length",           // length | newline
      mediaMaxMb: 50,
      sendReadReceipts: true,
      groups: {
        "*": { requireMention: true },
      },
      groupPolicy: "allowlist",
      groupAllowFrom: ["+15551234567"],
    },
  },
  web: {
    enabled: true,
    heartbeatSeconds: 60,
    reconnect: {
      initialMs: 2000,
      maxMs: 120000,
      factor: 1.4,
      jitter: 0.2,
      maxAttempts: 0,
    },
  },
}
```

Multi-account WhatsApp: `channels.whatsapp.accounts.<id>` with optional per-account `sendReadReceipts`, `dmPolicy`, `allowFrom`.

---

## Telegram

```json5
{
  channels: {
    telegram: {
      enabled: true,
      botToken: "your-bot-token",
      dmPolicy: "pairing",
      allowFrom: ["tg:123456789"],
      groups: {
        "*": { requireMention: true },
        "-1001234567890": {
          allowFrom: ["@admin"],
          systemPrompt: "Keep answers brief.",
          topics: {
            "99": {
              requireMention: false,
              skills: ["search"],
            },
          },
        },
      },
      customCommands: [
        { command: "backup", description: "Git backup" },
      ],
      historyLimit: 50,
      replyToMode: "first",          // off | first | all | batched
      linkPreview: true,
      streaming: "partial",           // off | partial | block | progress
      actions: { reactions: true, sendMessage: true },
      reactionNotifications: "own",   // off | own | all
      mediaMaxMb: 100,
    },
  },
}
```

---

## Discord

```json5
{
  channels: {
    discord: {
      enabled: true,
      token: "your-bot-token",
      mediaMaxMb: 100,
      allowBots: false,              // true | false | "mentions"
      replyToMode: "off",
      dmPolicy: "pairing",
      allowFrom: ["1234567890"],
      guilds: {
        "123456789012345678": {
          requireMention: false,
          ignoreOtherMentions: true,
          channels: {
            general: { allow: true },
            help: {
              allow: true,
              requireMention: true,
              users: ["987654321098765432"],
            },
          },
        },
      },
      historyLimit: 20,
      textChunkLimit: 2000,
      streaming: "off",
      maxLinesPerMessage: 17,
      threadBindings: {
        enabled: true,
        idleHours: 24,
        maxAgeHours: 0,
        spawnSubagentSessions: false,
      },
      execApprovals: {
        enabled: "auto",             // true | false | "auto"
        approvers: ["987654321098765432"],
        target: "dm",                // dm | channel | both
        cleanupAfterResolve: false,
      },
    },
  },
}
```

Notes:
- `allowBots: "mentions"`: only accept bot messages that mention the bot
- `ignoreOtherMentions`: drop messages that mention another user/role but not the bot
- `maxLinesPerMessage` (default 17): splits tall messages even when under 2000 chars
- Reaction notifications: `off`, `own` (default), `all`, `allowlist`

---

## Slack

```json5
{
  channels: {
    slack: {
      enabled: true,
      botToken: "xoxb-...",
      appToken: "xapp-...",          // Required for Socket Mode
      dmPolicy: "pairing",
      allowFrom: ["U123", "U456"],
      historyLimit: 50,
      streaming: "partial",
      nativeStreaming: true,
      textChunkLimit: 4000,
      typingReaction: "hourglass_flowing_sand",
      execApprovals: {
        enabled: "auto",
        approvers: ["U123"],
        target: "dm",
      },
    },
  },
}
```

- **Socket Mode:** requires both `botToken` and `appToken`
- **HTTP Mode:** requires `botToken` plus `signingSecret`
- Thread session isolation: `thread.historyScope` (`"thread"` or `"channel"`)
- `typingReaction`: temporary reaction added while reply is running

---

## Google Chat

```json5
{
  channels: {
    googlechat: {
      enabled: true,
      serviceAccountFile: "/path/to/service-account.json",
      audienceType: "app-url",       // app-url | project-number
      audience: "https://gateway.example.com/googlechat",
      webhookPath: "/googlechat",
      dm: {
        enabled: true,
        policy: "pairing",
        allowFrom: ["users/1234567890"],
      },
      groupPolicy: "allowlist",
      groups: {
        "spaces/AAAA": { allow: true, requireMention: true },
      },
    },
  },
}
```

- Service account JSON: inline (`serviceAccount`) or file-based (`serviceAccountFile`)
- Env fallbacks: `GOOGLE_CHAT_SERVICE_ACCOUNT` or `GOOGLE_CHAT_SERVICE_ACCOUNT_FILE`
- Delivery targets: `spaces/<spaceId>` or `users/<userId>`

---

## Signal

```json5
{
  channels: {
    signal: {
      enabled: true,
      account: "+15555550123",
      dmPolicy: "pairing",
      allowFrom: ["+15551234567", "uuid:123e4567-e89b-12d3-a456-426614174000"],
      reactionNotifications: "own",
      historyLimit: 50,
    },
  },
}
```

---

## Multi-Account (All Channels)

```json5
{
  channels: {
    telegram: {
      accounts: {
        default: {
          name: "Primary bot",
          botToken: "123456:ABC...",
        },
        alerts: {
          name: "Alerts bot",
          botToken: "987654:XYZ...",
        },
      },
    },
  },
}
```

- `default` is used when `accountId` is omitted
- Env tokens only apply to the **default** account
- Use `bindings[].match.accountId` to route each account to a different agent
- Run `openclaw doctor --fix` to repair mixed single/multi-account shapes

---

## Commands (Chat Command Handling)

```json5
{
  commands: {
    native: "auto",                  // register native commands when supported
    text: true,                      // parse /commands in chat messages
    bash: false,                     // allow ! (alias: /bash)
    bashForegroundMs: 2000,
    config: false,                   // allow /config
    debug: false,                    // allow /debug
    restart: false,                  // allow /restart
    allowFrom: {
      "*": ["user1"],
      discord: ["user:123"],
    },
    useAccessGroups: true,
  },
}
```

- `native: "auto"`: turns on native commands for Discord/Telegram, leaves Slack off
- `bash: true`: requires `tools.elevated.enabled` and sender in `tools.elevated.allowFrom.<channel>`
- `config: true`: persistent `/config set|unset` writes require `operator.admin`
- `allowFrom` is per-provider; when set, it is the **only** authorization source

---

## Agent Defaults

```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",
      repoRoot: "~/Projects/myapp",      // auto-detected if unset
      skills: ["github", "weather"],      // default skill allowlist
      skipBootstrap: false,
      model: {
        primary: "anthropic/claude-opus-4-6",
        fallbacks: ["openai/gpt-5.4"],
      },
      models: {
        "anthropic/claude-opus-4-6": {
          params: {
            cacheRetention: "long",
            thinking: "adaptive",
            fastMode: false,
          }
        }
      }
    },
    list: [
      {
        id: "main",
        default: true,
        skills: ["github"],            // replaces defaults (not merged)
      },
      {
        id: "work",
        workspace: "~/work-workspace",
        model: { primary: "openai/gpt-5.4" },
      },
    ],
  },
}
```

- `skills: []` — no skills for that agent
- Omit `skills` — inherit defaults
- Non-empty `skills` list is final; does not merge with defaults

---

## Group Chat Mention Gating

```json5
{
  messages: {
    groupChat: { historyLimit: 50 },
  },
  agents: {
    list: [
      {
        id: "main",
        groupChat: {
          mentionPatterns: ["@openclaw", "openclaw"],
        }
      }
    ],
  },
}
```

Mention types:
- **Metadata mentions**: native platform @-mentions
- **Text patterns**: safe regex patterns in `mentionPatterns`

---

## Session Configuration

```json5
{
  session: {
    dmScope: "per-channel-peer",    // per-channel-peer | per-channel | per-agent
    maintenance: {
      mode: "warn",                  // warn | enforce
      maxAge: "30d",
      maxCount: 500,
    },
  },
}
```

---

## See Also

- [Gateway Configuration](gateway-configuration.md) — task-oriented overview, hot reload, RPC
- [Environment Variables](environment-variables.md) — all env var references
- [Channel Configuration](../01-getting-started/channel-configuration.md) — per-channel setup examples
