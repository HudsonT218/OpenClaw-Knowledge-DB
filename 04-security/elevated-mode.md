# Elevated Mode

**Last Updated**: 2026-04-07 (Session 6 — scraped from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/elevated (primary — scraped directly)

## Overview

When an agent runs inside a sandbox, its `exec` commands are confined to the sandbox environment. **Elevated mode** lets the agent break out and run commands outside the sandbox instead, with configurable approval gates.

> Elevated mode only changes behavior when the agent is **sandboxed**. For unsandboxed agents, exec already runs on the host.

This is a security boundary: only trusted users on an explicit allowlist can activate elevated mode.

---

## Directives (Slash Commands)

Control elevated mode per-session with slash commands:

| Directive | What it does |
|-----------|-------------|
| `/elevated on` | Run outside the sandbox on the configured host path, keep approvals |
| `/elevated ask` | Same as `on` (alias) |
| `/elevated full` | Run outside the sandbox on the configured host path and **skip approvals** |
| `/elevated off` | Return to sandbox-confined execution |

Also available as `/elev on|off|ask|full`. Send `/elevated` with no argument to see the current level.

---

## How It Works

**Step 1 — Check availability**

Elevated must be enabled in config and the sender must be on the allowlist:

```json5
{
  tools: {
    elevated: {
      enabled: true,
      allowFrom: {
        discord: ["user-id-123"],
        whatsapp: ["+15555550123"],
      },
    },
  },
}
```

**Step 2 — Set the level**

Send a directive-only message to set the session default:
```
/elevated full
```

Or use it inline (applies to that message only):
```
/elevated on run the deployment script
```

**Step 3 — Commands run outside the sandbox**

With elevated active, `exec` calls leave the sandbox. The effective host is `gateway` by default, or `node` when the configured/session exec target is `node`.

- In `full` mode: exec approvals are **skipped**.
- In `on`/`ask` mode: configured approval rules still apply.

---

## Resolution Order

When elevated level is evaluated, priority is:

1. **Inline directive** on the message (applies only to that message)
2. **Session override** (set by sending a directive-only message)
3. **Global default** (`agents.defaults.elevatedDefault` in config)

---

## Availability and Allowlists

Multiple gates — **all must pass**:

| Gate | Config key |
|------|-----------|
| Global enable | `tools.elevated.enabled` (must be `true`) |
| Global sender allowlist | `tools.elevated.allowFrom` with per-channel lists |
| Per-agent enable | `agents.list[].tools.elevated.enabled` (can only further restrict) |
| Per-agent allowlist | `agents.list[].tools.elevated.allowFrom` (sender must match both global + per-agent) |

Discord fallback: if `tools.elevated.allowFrom.discord` is omitted, `channels.discord.allowFrom` is used as fallback.

### Allowlist Entry Formats

| Prefix | Matches |
|--------|---------|
| (none) | Sender ID, E.164, or From field |
| `name:` | Sender display name |
| `username:` | Sender username |
| `tag:` | Sender tag |
| `id:`, `from:`, `e164:` | Explicit identity targeting |

---

## What Elevated Does NOT Control

- **Tool policy**: if `exec` is denied by tool policy, elevated cannot override it
- **Host selection policy**: elevated does not turn `auto` into a free cross-host override. It uses the configured/session exec target rules, choosing `node` only when the target is already `node`.
- **Separate from `/exec`**: the `/exec` directive adjusts per-session exec defaults for authorized senders and does not require elevated mode

---

## Security Recommendations

- Keep `tools.elevated.enabled: false` (the default) unless you need it
- Use `on`/`ask` mode rather than `full` to keep approval gates active
- Restrict `allowFrom` to a minimal list of trusted sender IDs
- Consider per-agent restrictions (`agents.list[].tools.elevated.enabled: false`) to limit to specific agents
- Monitor elevated usage via `openclaw security audit`

---

## Related

- [sandboxing.md](sandboxing.md) — sandbox configuration (prerequisite for elevated mode)
- [openshell-backend.md](openshell-backend.md) — OpenShell sandbox backend
- [access-control.md](access-control.md) — pairing, allowlists, and DM policy
- [hardening-guide.md](hardening-guide.md) — full security hardening checklist
