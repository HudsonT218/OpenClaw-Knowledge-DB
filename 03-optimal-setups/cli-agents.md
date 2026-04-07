# Agents CLI (`openclaw agents`)

Manage isolated agents — each with its own workspace, auth profiles, and routing bindings.

Related: [Multi-agent patterns](../06-models/multi-agent-patterns.md) | [Agent workspace](../01-getting-started/agent-workspace.md)

---

## List Agents

```bash
openclaw agents list
openclaw agents list --bindings    # include full routing rules
openclaw agents list --json
```

Running `openclaw agents` with no subcommand is equivalent to `openclaw agents list`.

---

## Add an Agent

```bash
openclaw agents add work --workspace ~/.openclaw/workspace-work
openclaw agents add ops --workspace ~/.openclaw/workspace-ops --bind telegram:ops --non-interactive
```

Options:
- `--workspace <dir>` — agent workspace directory

---

## Set Agent Identity

```bash
openclaw agents set-identity --workspace ~/.openclaw/workspace --from-identity
openclaw agents set-identity --agent main --avatar avatars/openclaw.png
```

---

## Delete an Agent

```bash
openclaw agents delete work
```

---

## Routing Bindings

Routing bindings pin inbound channel traffic to a specific agent. Use `agents.defaults.skills` and `agents.list[].skills` in `openclaw.json` for per-agent skill visibility.

### List Bindings

```bash
openclaw agents bindings
openclaw agents bindings --agent work
openclaw agents bindings --json
```

### Add Bindings

```bash
openclaw agents bind --agent work --bind telegram:ops --bind discord:guild-a
```

Notes:
- If `accountId` is omitted (`--bind <channel>`), OpenClaw resolves it from channel defaults.
- If `--agent` is omitted, the current default agent is targeted.

### Binding Scope

| Binding form | Scope |
|---|---|
| `--bind telegram` | Channel default account only |
| `--bind telegram:ops` | Explicit account `ops` on Telegram |
| `accountId: "*"` | Channel-wide fallback (all accounts, less specific than explicit) |

If the same agent already has a matching channel binding without `accountId` and you later bind with an explicit account, OpenClaw **upgrades** the existing binding in place instead of adding a duplicate.

```bash
# Initial channel-only binding
openclaw agents bind --agent work --bind telegram

# Upgrade to account-scoped
openclaw agents bind --agent work --bind telegram:ops
# Result: scoped to telegram:ops. Add telegram:default separately if also needed.
```

### Remove Bindings

```bash
openclaw agents unbind --agent work --bind telegram:ops
openclaw agents unbind --agent work --all    # remove all
```

`--all` and `--bind` are mutually exclusive.

---

## Skills Visibility per Agent

Configure which skills are visible to each agent in `openclaw.json`:

```json5
{
  agents: {
    defaults: { skills: { allow: ["*"] } },
    list: [
      {
        id: "work",
        skills: { allow: ["calendar", "gmail"] }  // replaces, not merges
      }
    ]
  }
}
```

See [Skills config reference](skills-config-reference.md).
