# Role-Based Access Control and Permissions

**Last Updated**: 2026-04-08
**Confidence**: Verified (commands.useAccessGroups, operator scopes) + Community-reported (custom role patterns)
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/channels/pairing
- https://docs.openclaw.ai/concepts/agents
- https://github.com/openclaw/openclaw (config schema source)

## Overview

OpenClaw's permission model is multi-layered. At its core, access control is built on channel-level pairing and allowlists. Layered on top is a command-level access group system (`commands.useAccessGroups`), operator token scopes for device/node access, and agent-level tool restrictions. Together these form a practical RBAC system for multi-user and enterprise deployments.

For basic pairing and DM policies, see [access-control.md](access-control.md). This document focuses on the deeper permission layers.

---

## The Permission Layers

```
Layer 1: DM Policy (can this person message the bot at all?)
   ↓ pairing | allowlist | open | disabled

Layer 2: Access Groups (which commands can they run?)
   ↓ commands.useAccessGroups → per-command role requirements

Layer 3: Agent Tool Restrictions (which tools can the agent use per agent?)
   ↓ agents.list[].tools.allow / tools.deny

Layer 4: Operator Token Scopes (what can a connected device/node do via REST API?)
   ↓ operator.read | operator.write | operator.approvals | operator.talk.secrets
```

---

## Layer 2: Access Groups (`commands.useAccessGroups`)

The `commands.useAccessGroups` feature is the closest OpenClaw has to a formal RBAC system for chat commands. When enabled, in-chat slash commands can be restricted to specific user groups.

### Enabling Access Groups

```json5
{
  commands: {
    useAccessGroups: true,
    // Define which users belong to which groups
    accessGroups: {
      admins: {
        // Users allowed to run admin-only commands
        users: [
          "tg:123456789",        // Telegram user ID
          "discord:987654321",   // Discord user ID
          "slack:U01ABCDEF",     // Slack user ID
        ],
      },
      trusted: {
        users: [
          "tg:111111111",
          "tg:222222222",
        ],
      },
      // "everyone" is implicit — all paired users
    },
  },
}
```

### Per-Command Access Restrictions

With `useAccessGroups: true`, you can restrict which groups can run specific commands:

```json5
{
  commands: {
    useAccessGroups: true,
    permissions: {
      "/reset":       ["admins"],           // Only admins can reset sessions
      "/new":         ["admins", "trusted"], // Admins and trusted users
      "/model":       ["admins"],           // Only admins can change models
      "/skill":       ["trusted", "admins"], // Install/remove skills: admins + trusted
      "/exec":        ["admins"],           // Shell exec: admins only
      "/status":      ["everyone"],         // Status: anyone
      "/help":        ["everyone"],         // Help: anyone
    },
  },
}
```

### Default Behavior Without Access Groups

When `useAccessGroups: false` (default), all paired users can run all in-chat commands. For single-user deployments this is fine. For shared or family setups, enabling access groups prevents guests from accidentally running `/reset` or changing model settings.

---

## Built-In Role Tiers

OpenClaw has three implicit role tiers, formalized by how credentials and access work:

### Owner (Implicit — Whoever Controls the Bot Token)

The **owner** is whoever controls the bot's API credentials and runs `openclaw onboard`. There is no formal "owner" flag — instead, ownership is asserted by:
- Direct `openclaw` CLI access
- Access to `~/.openclaw/credentials/`
- Ability to modify `openclaw.json`

The owner can approve/reject pairing requests, modify allowlists, change bot tokens, and restart the gateway.

### Paired Users

Anyone who has been approved via the pairing flow (`openclaw pairing approve <CODE>`) or who is in the `allowFrom` list. Paired users can:
- Message the bot and receive responses
- Run in-chat slash commands (subject to `commands.useAccessGroups` restrictions)

### Anonymous / Unpaired Users

Anyone who messages the bot but has not been paired. Subject to `dmPolicy`:
- `pairing`: Gets a code, message held until approved
- `allowlist`: Message rejected silently or with a notice
- `open`: Message accepted immediately (not recommended)
- `disabled`: Message ignored entirely

---

## Layer 3: Agent Tool Restrictions

Per-agent tool allow/deny lists let you restrict which tools a given agent can invoke. This is useful for shared agents where you want to limit capabilities.

### Tool Deny List (Restricting Shared Agents)

```json5
{
  agents: {
    list: [
      {
        id: "family-bot",
        tools: {
          // Remove dangerous tools for a shared family bot
          deny: ["exec", "shell", "file_write", "file_delete", "browser"],
          // These tools are blocked even if a skill tries to use them
        },
      },
      {
        id: "work-bot",
        tools: {
          // Allow only specific tools for a focused work agent
          allow: ["file_read", "file_write", "search_web", "calendar"],
          // All other tools are denied
        },
      },
    ],
  },
}
```

### Tool Profiles

The `tools.profile` setting provides a shorthand for common tool sets:

| Profile | Included Tools |
|---------|---------------|
| `"messaging"` | Basic chat tools only (no file/shell access) |
| `"coding"` | File read/write, exec, shell, search |
| `"browsing"` | Web search, browser, file read |
| `"full"` | All available tools |

```json5
{
  tools: {
    profile: "coding",   // Default profile for all agents
  },
  agents: {
    list: [
      {
        id: "public-bot",
        tools: { profile: "messaging" },  // Override for this agent
      },
    ],
  },
}
```

**Note**: After upgrading to v2026.3.2+, `tools.profile` may reset to `"messaging"`. Check with `openclaw config get tools.profile` after any upgrade.

---

## Layer 4: Operator Token Scopes

When a node (mobile app, external service) connects to the Gateway, it receives an operator token with defined scopes. These scopes govern what the node can do via the REST API.

### Available Scopes

| Scope | Permissions Granted |
|-------|-------------------|
| `operator.read` | Read agent state, session list, session history, config (non-secret) |
| `operator.write` | Send messages to agents, trigger agent runs, update non-sensitive config |
| `operator.approvals` | Approve/reject pairing requests, manage allowlists |
| `operator.talk.secrets` | Access and manage stored secrets (API keys, tokens) |

### How Scopes Are Assigned

Scopes are assigned during the bootstrap/pairing handshake. The operator token received by a paired device includes only the scopes appropriate for its role:

```
Standard node device (iOS/Android app):
  → Receives: operator.read + operator.write
  → Does NOT receive: operator.approvals, operator.talk.secrets

Admin device (explicitly granted):
  → Receives: all 4 scopes
```

There is no in-UI scope editor — scope assignment is controlled at the bootstrap level. To change a device's scopes, revoke and re-pair it.

### Gateway Token (Admin API Access)

The `gateway.token` config sets the static bearer token for direct Gateway API access (e.g., CI/CD, external automation):

```json5
{
  gateway: {
    token: "${env:OPENCLAW_GATEWAY_TOKEN}",
  },
}
```

This static token has full API access. Protect it like a root password. See [api-reference.md](../09-faq/api-reference.md) for the full REST API.

---

## Per-Agent User Binding (Multi-User Isolation)

For strict per-user isolation (enterprise or family setups where each person has their own agent):

```json5
{
  channels: {
    telegram: {
      accounts: [
        { id: "alice-bot", botToken: "${env:ALICE_BOT_TOKEN}" },
        { id: "bob-bot",   botToken: "${env:BOB_BOT_TOKEN}" },
      ],
    },
  },
  agents: {
    list: [
      {
        id: "alice",
        bindings: [{ channel: "telegram", account: "alice-bot" }],
        // Alice's Telegram ID approved via pairing on alice-bot
        workspace: "workspace-alice",
      },
      {
        id: "bob",
        bindings: [{ channel: "telegram", account: "bob-bot" }],
        workspace: "workspace-bob",
      },
    ],
  },
}
```

This model ensures:
- Each user's conversation history is separate (different workspace)
- Tool restrictions can be set per agent (per person)
- One person's actions cannot be seen by another
- Bot tokens are scoped to one user each

---

## Rate Limiting Per User

OpenClaw does not have built-in per-user rate limiting, but you can implement it via hooks:

```typescript
// HOOK.md or hook handler: rate limit by sender
import { defineHookEntry } from "openclaw/plugin-sdk/hooks";

const rateLimits = new Map<string, number[]>();

export default defineHookEntry({
  event: "message:received",
  handler: async (ctx) => {
    const sender = ctx.message.sender;
    const now = Date.now();
    const window = 60_000; // 1 minute
    const limit = 10;       // 10 messages per minute

    const timestamps = (rateLimits.get(sender) || []).filter(
      (t) => now - t < window
    );

    if (timestamps.length >= limit) {
      await ctx.reply(`Rate limit: ${limit} messages per minute. Wait ${Math.ceil((window - (now - timestamps[0])) / 1000)}s.`);
      return { block: true };
    }

    timestamps.push(now);
    rateLimits.set(sender, timestamps);
    return { block: false };
  },
});
```

For the rate limiting deep-dive covering provider-level and gateway-level throttling, see [rate-limiting.md](../03-optimal-setups/rate-limiting.md).

---

## Audit Logging for Access Events

All permission-relevant events are logged:

```bash
# Watch real-time permission events
openclaw logs --follow | grep -iE "pair|auth|deny|approve|scope|access"

# Typical log entries:
# [INFO] pairing: code XYZ12345 issued for tg:123456789
# [INFO] pairing: code XYZ12345 approved, sender added to allowFrom
# [WARN] command: /reset blocked for tg:111111111 (group: none, required: admins)
# [WARN] access: DM from tg:999999 rejected (dmPolicy: allowlist)
```

For full audit trail configuration, see [logging-and-audit-trails.md](logging-and-audit-trails.md).

---

## Privilege Escalation Prevention

Key protections against privilege escalation:

1. **Bootstrap token cannot be reused**: Single-use, short-lived. Compromised bootstrap token cannot re-pair another device.
2. **Scope checks are role-prefixed**: Operator-level scopes cannot satisfy node-level requests, and vice versa.
3. **Depth-2 SubAgent lockout**: SubAgents at depth 2 cannot spawn further SubAgents (enforced at ACP layer), preventing recursive privilege amplification.
4. **Config validation on startup**: `openclaw config validate` rejects unknown keys — no "hidden" escalation via config injection.
5. **No `denyFrom` bypass via group membership**: A user in `denyFrom` is blocked even if they're also in a group `allowFrom`.

---

## Access Control Checklist

For new multi-user or production deployments:

```
[ ] dmPolicy set to "pairing" (not "open") on all channels
[ ] commands.useAccessGroups: true if multiple users
[ ] Admin commands (/reset, /model, /exec) restricted to admins group
[ ] tools.deny set on shared agents to remove exec/shell/file_delete
[ ] gateway.token set via environment variable (not hard-coded)
[ ] credentials/ directory permissions: chmod 700 ~/.openclaw/credentials/
[ ] Regular pairing review: openclaw pairing list (monthly)
[ ] Operator token scopes reviewed after adding any new node devices
```

---

## Related Topics

- [access-control.md](access-control.md) — DM pairing, allowlists, and basic access control
- [hardening-guide.md](hardening-guide.md) — Full security hardening checklist
- [logging-and-audit-trails.md](logging-and-audit-trails.md) — Audit trail configuration
- [api-reference.md](../09-faq/api-reference.md) — Gateway REST API and operator token auth
- [acp-agent-client-protocol.md](../01-getting-started/acp-agent-client-protocol.md) — ACP dispatch and scope enforcement
