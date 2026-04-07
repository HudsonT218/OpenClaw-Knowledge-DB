# Channel Routing

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/channel-routing.md

---

## Overview

OpenClaw routes replies **back to the channel where a message came from**. The model does not choose a channel — routing is deterministic and configured by the host. Understanding how routing works helps you configure multi-agent setups, per-channel agents, and session isolation.

---

## Key Terms

| Term | Description |
|------|-------------|
| **Channel** | `telegram`, `whatsapp`, `discord`, `irc`, `slack`, `signal`, `imessage`, `line`, `googlechat`, etc. `webchat` is internal and not a configurable outbound channel |
| **AccountId** | Per-channel account instance (when multiple accounts are configured) |
| **AgentId** | An isolated workspace + session store ("brain") |
| **SessionKey** | The bucket key used to store context and control concurrency |

**Default account**: `channels.<channel>.defaultAccount` chooses which account is used when outbound path doesn't specify `accountId`. Set this explicitly in multi-account setups.

---

## Session Key Shapes

Session keys determine what context the agent uses and whether runs are concurrent.

### Direct Messages

DMs collapse to the agent's **main** session:
```
agent:<agentId>:<mainKey>
# Example: agent:main:main
```

### Groups / Channels

```
agent:<agentId>:<channel>:group:<id>
agent:<agentId>:<channel>:channel:<id>
```

### Threads

```
Slack/Discord:  ...:<base-key>:thread:<threadId>
Telegram topics: ...:group:<groupId>:topic:<topicId>
```

**Examples:**
```
agent:main:telegram:group:-1001234567890:topic:42
agent:main:discord:channel:123456:thread:987654
agent:work:slack:channel:C012345
```

---

## Routing Rules (How an Agent is Chosen)

OpenClaw picks **one agent** per inbound message using this priority order:

| Priority | Rule | Config |
|----------|------|--------|
| 1 | Exact peer match | `bindings` with `peer.kind` + `peer.id` |
| 2 | Parent peer match | Thread inherits parent's agent |
| 3 | Guild + roles match (Discord) | `bindings` with `guildId` + `roles` |
| 4 | Guild match (Discord) | `bindings` with `guildId` |
| 5 | Team match (Slack) | `bindings` with `teamId` |
| 6 | Account match | `accountId` on the channel binding |
| 7 | Channel match | Any account on that channel (`accountId: "*"`) |
| 8 | Default agent | `agents.list[].default`, else first entry, fallback to `main` |

When a binding has multiple match fields (`peer`, `guildId`, `teamId`, `roles`), **all provided fields must match**.

---

## Config Example

```json5
{
  agents: {
    list: [
      { id: "main", default: true, workspace: "~/.openclaw/workspace" },
      { id: "support", name: "Support", workspace: "~/.openclaw/workspace-support" },
    ],
  },
  bindings: [
    // Route Slack workspace to support agent
    { match: { channel: "slack", teamId: "T123" }, agentId: "support" },
    // Route specific Telegram group to support agent
    {
      match: { channel: "telegram", peer: { kind: "group", id: "-100123" } },
      agentId: "support",
    },
    // Everything else uses main agent (via default)
  ],
}
```

---

## Session Storage

Session stores live under the state directory (default `~/.openclaw`):

```
~/.openclaw/agents/<agentId>/sessions/sessions.json
```

JSONL transcripts live alongside `sessions.json`. Override the path via `session.store` with `{agentId}` templating.

---

## Main DM Route Pinning

When `session.dmScope` is `main`, DMs may share one main session. To prevent non-owner DMs from overwriting the main session's `lastRoute`, OpenClaw infers a **pinned owner** from `allowFrom` when:

- `allowFrom` has exactly one non-wildcard entry
- The entry can be normalized to a concrete sender ID for that channel
- The inbound DM sender does not match the pinned owner

In that mismatch case, OpenClaw still records inbound metadata but skips updating `lastRoute`.

---

## Broadcast Groups (Multiple Agents Per Peer)

Broadcast groups let you run **multiple agents** for the same peer simultaneously — for example, running a code-reviewer, security-auditor, and docs-generator in the same WhatsApp group.

```json5
{
  broadcast: {
    strategy: "parallel",
    "120363403215116621@g.us": ["alfred", "baerbel"],
    "+15555550123": ["support", "logger"],
  },
}
```

See [Broadcast Groups](broadcast-groups.md) for full details.

**Precedence:** `broadcast` takes priority over `bindings`.

---

## WebChat Behavior

WebChat attaches to the **selected agent** and defaults to the agent's main session. This lets you see cross-channel context for that agent in one place.

---

## Reply Context

Inbound replies include across all channels:
- `ReplyToId`
- `ReplyToBody`
- `ReplyToSender`
- Quoted context appended to `Body` as a `[Replying to ...]` block

---

## Related

- [Broadcast Groups](broadcast-groups.md) — run multiple agents per channel
- [Channel Configuration](channel-configuration.md) — configuring individual channels
- [Multi-Agent Patterns](../06-models/multi-agent-patterns.md) — common multi-agent setups
- [Session History Management](../05-memory-optimization/session-history-management.md) — session lifecycle
