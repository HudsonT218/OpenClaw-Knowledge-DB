# Channel Group Access Policies

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/groups.md

## Overview

OpenClaw can respond in group conversations on messaging platforms (Discord, Slack, WhatsApp, Telegram, etc.) using your existing account — there is no separate bot user. Group access is **restricted by default** and requires explicit configuration to enable.

---

## Key Distinction

> **DM pairing approval is NOT the same as group authorization.**

Group commands require explicit group sender authorization separately from any DM pairing setup. A user who has paired with you via DM still needs to be in an authorized group (or the group needs to be open) for group responses to work.

---

## Three Access Control Mechanisms

### 1. Group Policy (`groupPolicy`)

Controls whether group conversations are enabled at all:

| Value | Behavior |
|-------|---------|
| `"open"` | Any group can trigger responses (subject to mention gating) |
| `"allowlist"` | Only groups in `groupAllowFrom` can trigger responses |
| `"disabled"` | No group responses at all |

### 2. Allowlists

Specifies which groups or senders can trigger responses:
- `groupAllowFrom`: list of allowed group IDs or sender IDs
- Channel-specific config may have its own allowlist fields

### 3. Mention Gating

By default, group messages require an **@mention** to activate the agent. This is a safeguard against the agent responding to every group message.

- **Default**: mention required
- **To disable per group**: explicitly set mention gating off in the group's config

---

## Default Behavior

- Groups start **restricted**
- Replies require a @mention unless explicitly disabled
- Allowlisted senders can trigger the agent by mentioning it
- Without any allowlist, groups are effectively disabled (unless policy is `"open"`)

---

## Per-Group Customization

Individual groups can have:
- **Mention requirement**: override global mention gating
- **Tool restrictions**: limit which tools are available in this group
- **Context visibility**: control what conversation context is shared

---

## Configuration Examples

```json
// Simple: open to all groups, mention required
{
  "channels": {
    "telegram": {
      "groupPolicy": "open"
    }
  }
}
```

```json
// Allowlist specific groups, no mention needed
{
  "channels": {
    "discord": {
      "groupPolicy": "allowlist",
      "groupAllowFrom": ["guild:123456789/channel:987654321"],
      "requireMention": false
    }
  }
}
```

---

## Related

- [channel-group-messages.md](channel-group-messages.md) — Group message activation modes (mention vs always)
- [channel-configuration.md](channel-configuration.md) — Full channel configuration reference
- [channel-pairing.md](channel-pairing.md) — DM pairing (separate from group auth)
- [channel-routing.md](channel-routing.md) — Session routing for group messages
