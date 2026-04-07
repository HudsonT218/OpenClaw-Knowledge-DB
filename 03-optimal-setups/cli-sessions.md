# CLI: `openclaw sessions`

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/sessions.md

---

## Overview

List stored conversation sessions and run maintenance (cleanup/pruning).

---

## List Sessions

```bash
openclaw sessions
openclaw sessions --agent work
openclaw sessions --all-agents
openclaw sessions --active 120
openclaw sessions --verbose
openclaw sessions --json
```

### Scope Selection

| Flag | Behavior |
|------|----------|
| (none) | Configured default agent store |
| `--agent <id>` | One configured agent store |
| `--all-agents` | Aggregate all configured agent stores |
| `--store <path>` | Explicit store path (cannot combine with `--agent` or `--all-agents`) |
| `--active <minutes>` | Filter to sessions active within N minutes |

`--all-agents` reads configured agent stores plus disk-only stores found under the default `agents/` root. Discovered stores must resolve to regular `sessions.json` files; symlinks and out-of-root paths are skipped.

### JSON Output Example

```json
{
  "path": null,
  "stores": [
    { "agentId": "main", "path": "/home/user/.openclaw/agents/main/sessions/sessions.json" },
    { "agentId": "work", "path": "/home/user/.openclaw/agents/work/sessions/sessions.json" }
  ],
  "allAgents": true,
  "count": 2,
  "sessions": [
    { "agentId": "main", "key": "agent:main:main", "model": "gpt-5" },
    { "agentId": "work", "key": "agent:work:main", "model": "claude-opus-4-6" }
  ]
}
```

---

## Session Cleanup

Run maintenance now (instead of waiting for the next write cycle):

```bash
openclaw sessions cleanup --dry-run
openclaw sessions cleanup --agent work --dry-run
openclaw sessions cleanup --all-agents --dry-run
openclaw sessions cleanup --enforce
openclaw sessions cleanup --enforce --active-key "agent:main:telegram:direct:123"
openclaw sessions cleanup --json
```

Cleanup uses `session.maintenance` settings from config.

### Cleanup Flags

| Flag | Description |
|------|-------------|
| `--dry-run` | Preview how many entries would be pruned without writing. In text mode, prints a per-session action table (Action, Key, Age, Model, Flags). |
| `--enforce` | Apply maintenance even when `session.maintenance.mode` is `warn`. |
| `--fix-missing` | Remove entries whose transcript files are missing (even if they wouldn't normally age/count out). |
| `--active-key <key>` | Protect a specific active key from disk-budget eviction. |
| `--agent <id>` | Run cleanup for one configured agent store. |
| `--all-agents` | Run cleanup for all configured agent stores. |
| `--store <path>` | Run against a specific `sessions.json` file. |
| `--json` | Print a JSON summary (with `--all-agents`, includes one summary per store). |

### Scope Note

`openclaw sessions cleanup` maintains session stores/transcripts only. It does **not** prune cron run logs (`cron/runs/<jobId>.jsonl`), which are managed by `cron.runLog.maxBytes` and `cron.runLog.keepLines` in config.

### JSON Cleanup Output Example

```json
{
  "allAgents": true,
  "mode": "warn",
  "dryRun": true,
  "stores": [
    {
      "agentId": "main",
      "storePath": "/home/user/.openclaw/agents/main/sessions/sessions.json",
      "beforeCount": 120,
      "afterCount": 45,
      "pruned": 75
    }
  ]
}
```
