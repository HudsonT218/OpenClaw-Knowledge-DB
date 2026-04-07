# CLI: `openclaw nodes`

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/nodes.md

---

## Overview

Manage paired nodes (devices) and invoke node capabilities.

Related:
- [Nodes Guide](../01-getting-started/nodes-guide.md)
- Node capabilities: camera, screen recording, location, canvas, notifications

---

## Common Commands

```bash
openclaw nodes list
openclaw nodes list --connected
openclaw nodes list --last-connected 24h
openclaw nodes pending
openclaw nodes approve <requestId>
openclaw nodes reject <requestId>
openclaw nodes rename --node <id|name|ip> --name <displayName>
openclaw nodes status
openclaw nodes status --connected
openclaw nodes status --last-connected 24h
```

### `nodes list` / `nodes status`

`nodes list` prints pending/paired tables. Paired rows include the most recent connect age (Last Connect).

- `--connected`: only show currently-connected nodes
- `--last-connected <duration>`: filter to nodes that connected within a duration (e.g. `24h`, `7d`)

### Approval Scope Requirements

| Request type | Required scope |
|-------------|----------------|
| `openclaw nodes pending` | `pairing` only |
| Commandless request approval | `pairing` only |
| Non-exec node commands approval | `pairing` + `write` |
| `system.run` / `system.run.prepare` / `system.which` | `pairing` + `admin` |

---

## Invoke Node Capabilities

```bash
openclaw nodes invoke --node <id|name|ip> --command <command> --params <json>
```

Flags:
- `--params <json>`: JSON object string (default `{}`)
- `--invoke-timeout <ms>`: node invoke timeout (default `15000`)
- `--idempotency-key <key>`: optional idempotency key

**Note:** `system.run` and `system.run.prepare` are blocked here. For shell execution on a node, use the `exec` tool with `host=node` instead.

---

## Common Options

| Flag | Description |
|------|-------------|
| `--url <url>` | Gateway WebSocket URL |
| `--token <token>` | Gateway token |
| `--timeout <ms>` | RPC timeout |
| `--json` | JSON output |
