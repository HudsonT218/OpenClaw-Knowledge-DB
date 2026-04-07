# Feishu / Lark Channel

**Last Updated**: 2026-04-07 (Session 18 — app creation, WebSocket events, access control, ACP sessions, multi-agent routing, Drive comments, config reference)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/feishu.md (2026-04-07)

---

## Overview

Feishu (known as **Lark** in international markets) is a team collaboration platform. The OpenClaw Feishu plugin connects via **WebSocket event subscriptions**, eliminating the need for a public webhook URL. Ships as a **bundled plugin** in current releases.

**Supported:** Text, rich text, images, files, audio, video, stickers (inbound); text, images, files, audio, video, interactive cards, rich text (outbound); inline replies, topic-thread replies, reactions, streaming via interactive cards, ACP sessions, multi-agent routing, Drive document comments.

---

## Bundled Plugin

Current packaged builds include the Feishu plugin — no separate install needed.

---

## Creating a Feishu App

1. Visit the Feishu Open Platform:
   - Feishu (China): https://open.feishu.cn/app
   - Lark (international): https://open.larksuite.com/app
2. Create an **enterprise app** with name, description, and icon.
3. Copy **App ID** (format: `cli_xxx`) and **App Secret** from Credentials & Basic Info.
4. In the Permissions section, batch-import the required OAuth scopes (messaging, file handling, bot).
5. Enable **bot capability** and set bot name.
6. In Event Subscription settings:
   - Enable **long connection (WebSocket)** mode.
   - Subscribe to `im.message.receive_v1`.
   - Optionally add `drive.notice.comment_add_v1` for Drive document comments.
7. Publish the app through **Version Management & Release**.

---

## Configuration

### Env Vars (default account)

```bash
export FEISHU_APP_ID="cli_xxx"
export FEISHU_APP_SECRET="xxx"
```

### Config File

```json5
{
  channels: {
    feishu: {
      enabled: true,
      dmPolicy: "pairing",
      accounts: {
        main: {
          appId: "cli_xxx",
          appSecret: "xxx",
          name: "My AI assistant",
        },
      },
    },
  },
}
```

### Lark (International)

Add `domain: "lark"`:

```json5
{
  channels: {
    feishu: {
      domain: "lark",
      accounts: {
        main: {
          appId: "cli_xxx",
          appSecret: "xxx",
        },
      },
    },
  },
}
```

---

## Access Control

### Direct Messages

| Policy | Behavior |
|--------|----------|
| `pairing` (default) | Unknown users receive approval codes |
| `allowlist` | Only specified Open IDs (`ou_xxx`) can message |
| `open` | All users permitted |
| `disabled` | Disable DM functionality |

```bash
openclaw pairing approve feishu <CODE>
openclaw pairing list feishu
```

### Group Chats

```json5
{
  channels: {
    feishu: {
      groupPolicy: "allowlist",    // open | allowlist | disabled
      groupAllowFrom: ["oc_xxx", "oc_yyy"],
      requireMention: true,        // per-group override available
    },
  },
}
```

**Group policies:**
- `open` — allow all groups; no mention required by default.
- `allowlist` — only specified group IDs (`oc_xxx`) are permitted.
- `disabled` — block all group messages.

**Sender-level gating** (per-group `allowFrom`):

```json5
{
  channels: {
    feishu: {
      groupPolicy: "allowlist",
      groupAllowFrom: ["oc_xxx"],
      groups: {
        oc_xxx: {
          allowFrom: ["ou_user1", "ou_user2"],
        },
      },
    },
  },
}
```

---

## Identifying IDs

**Group IDs** (format: `oc_xxx`):
```bash
openclaw logs --follow
# Mention bot in group → look for `chat_id` in log output
```

**User IDs** (format: `ou_xxx`):
```bash
openclaw pairing list feishu
# Or DM the bot → check logs for `open_id`
```

---

## Multi-Account

```json5
{
  channels: {
    feishu: {
      defaultAccount: "main",
      accounts: {
        main: { appId: "cli_xxx", appSecret: "xxx" },
        backup: { appId: "cli_yyy", appSecret: "yyy", enabled: false },
      },
    },
  },
}
```

---

## Streaming

Streaming is enabled by default via interactive card updates during response generation:

```json5
{
  channels: {
    feishu: {
      streaming: true,
      blockStreaming: true,
    },
  },
}
```

---

## Message Limits

- Text chunk limit: **2000 characters** (default).
- Media upload cap: **30 MB** (default).

---

## ACP Session Binding

Persist ACP (Agent Communication Protocol) sessions to specific DMs or group topics:

```json5
{
  bindings: [
    {
      type: "acp",
      agentId: "codex",
      match: {
        channel: "feishu",
        accountId: "default",
        peer: { kind: "direct", id: "ou_1234567890" },
      },
    },
  ],
}
```

Inline spawn: `/acp spawn codex --thread here`

---

## Multi-Agent Routing

Route different conversations to different agents:

```json5
{
  bindings: [
    {
      agentId: "main",
      match: {
        channel: "feishu",
        peer: { kind: "direct", id: "ou_xxx" },
      },
    },
    {
      agentId: "work-assistant",
      match: {
        channel: "feishu",
        peer: { kind: "group", id: "oc_zzz" },
      },
    },
  ],
}
```

---

## Drive Document Comments

Subscribe to `drive.notice.comment_add_v1` to handle document comments. Available actions:
- `list_comments`
- `list_comment_replies`
- `add_comment`
- `reply_comment`

Use silent token `NO_REPLY` / `no_reply` to avoid duplicate sends after document edits.

---

## Performance Optimization

Reduce API quota usage when not needed:

```json5
{
  channels: {
    feishu: {
      typingIndicator: false,
      resolveSenderNames: false,
    },
  },
}
```

---

## Common Gateway Commands

```bash
openclaw gateway status      # Check gateway status
openclaw gateway restart     # Restart service
openclaw logs --follow       # Tail logs
openclaw channels status --probe  # Probe channel connectivity
```

---

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Bot unresponsive in groups | Verify group membership, `@mention` requirement, `groupPolicy` setting; check logs |
| Messages not received | Confirm app publication, `im.message.receive_v1` event subscription, long connection mode enabled, permissions complete, gateway running |
| App Secret compromised | Reset secret in Feishu Open Platform and update config |
| Send failures | Ensure `im:message:send_as_bot` permission and app publication status |

---

## Configuration Reference

| Field | Description |
|-------|-------------|
| `channels.feishu.enabled` | Enable/disable channel startup |
| `channels.feishu.domain` | `"feishu"` (default) or `"lark"` (international) |
| `channels.feishu.dmPolicy` | `pairing \| allowlist \| open \| disabled` (default: `pairing`) |
| `channels.feishu.groupPolicy` | `open \| allowlist \| disabled` (default: `allowlist`) |
| `channels.feishu.groupAllowFrom` | Allowlist of group IDs (`oc_xxx`) |
| `channels.feishu.requireMention` | Global mention requirement for groups |
| `channels.feishu.groups` | Per-group overrides (key by chat ID) |
| `channels.feishu.streaming` | Enable streaming via interactive cards |
| `channels.feishu.blockStreaming` | Disable block streaming for this channel |
| `channels.feishu.typingIndicator` | Send typing indicators (disable to reduce API quota) |
| `channels.feishu.resolveSenderNames` | Resolve sender display names (disable to reduce API quota) |
| `channels.feishu.textChunkLimit` | Outbound text chunk size (default: 2000 chars) |
| `channels.feishu.mediaMaxMb` | Media upload cap (default: 30 MB) |
| `channels.feishu.defaultAccount` | Default account ID for multi-account setups |
| `channels.feishu.accounts.<id>.appId` | Feishu App ID (`cli_xxx`) |
| `channels.feishu.accounts.<id>.appSecret` | Feishu App Secret |
| `channels.feishu.accounts.<id>.name` | Display name |
| `channels.feishu.accounts.<id>.enabled` | Enable/disable account |

---

## Related

- [channel-configuration.md](channel-configuration.md) — all channels overview
- [acp-agents.md](../06-models/acp-agents.md) — ACP agent harness and session binding
- [gateway-pairing.md](../03-optimal-setups/gateway-pairing.md) — DM authentication and pairing flow
- [access-control.md](../04-security/access-control.md) — access model and hardening
