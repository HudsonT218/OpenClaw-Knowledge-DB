# Background Exec and Process Tool

**Last Updated**: 2026-04-07 (Session 22)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/background-process.md
- https://docs.openclaw.ai/tools/exec.md (2026-04-07)

## Overview

OpenClaw runs shell commands via the `exec` tool. For long-running tasks, the `process` tool manages background sessions. Together, they support a full async exec workflow:

1. Launch a command with `exec` (foreground or backgrounded)
2. Receive a `sessionId` when it backgrounds
3. Use `process` to poll output, send input, or kill the session

---

## exec Tool

### Key Parameters

| Parameter | Description |
|-----------|-------------|
| `command` | Shell command to run (required) |
| `yieldMs` | Auto-background after this delay (default: 10000ms) |
| `background` | Background immediately if `true` |
| `timeout` | Kill process after N seconds (default: 1800) |
| `elevated` | Run outside sandbox if elevated mode is enabled |
| `pty` | Allocate a real TTY (set `true` if needed) |
| `workdir` | Working directory |
| `env` | Extra environment variables |
| `host` | Execution location: `auto`, `sandbox`, `gateway`, `node` |

### Execution Host (`host` Parameter)

The `host` parameter controls where the command runs:

| Value | Behavior |
|-------|---------|
| `auto` (default) | Runs in sandbox when active, falls back to gateway |
| `sandbox` | Forces sandbox execution |
| `gateway` | Runs directly on the gateway host |
| `node` | Runs on a paired companion node (iOS/Android/macOS/headless) |

> **Security**: Host execution (`gateway`/`node`) rejects `env.PATH` and loader overrides (`LD_*`/`DYLD_*`) to prevent binary hijacking.

### Behavior

- **Foreground runs** return output directly
- **Backgrounded runs** (explicit or after `yieldMs`) return `{ status: "running", sessionId, ... }` with a short tail of initial output
- Output is kept in memory until polled or cleared
- If `process` tool is disallowed, `exec` runs synchronously and ignores `yieldMs`/`background`
- Spawned commands receive `OPENCLAW_SHELL=exec` in their environment

### When to Background

- Use `background: true` for tasks that will clearly take longer than `yieldMs`
- Use `process poll/log` for quiet-success confirmation when automatic completion wake is unavailable
- **Don't** use `sleep` loops for reminders — use cron for future-scheduled work

### Config

```json5
{
  tools: {
    exec: {
      backgroundMs: 10000,              // auto-background threshold (ms)
      timeoutSec: 1800,                 // kill timeout (seconds)
      cleanupMs: 1800000,               // TTL for finished sessions in memory
      notifyOnExit: true,               // enqueue system event when backgrounded exec exits
      notifyOnExitEmptySuccess: false,  // also notify for clean exits with no output
      strictInlineEval: false,          // require approval for inline code execution
      safeBins: ["jq", "grep", "awk"],  // trusted stream filter binaries
      pathPrepend: "/usr/local/custom/bin",  // prepend to PATH for exec
    },
  },
}
```

### Security Enforcement Modes

For gateway/node execution, three enforcement levels apply:

| Mode | Behavior |
|------|---------|
| `deny` | Block all gateway/node exec |
| `allowlist` | Permit only approved binaries (`safeBins`) |
| `full` | Unrestricted execution |

The `ask` setting controls approval prompts: `off` (never ask), `on-miss` (ask when not in allowlist), `always` (ask every time).

### apply_patch Subtool

The `exec` tool includes `apply_patch` — an OpenAI-exclusive structured multi-file editing subtool for applying diffs across multiple files atomically. Available only on OpenAI provider routes.

**Environment overrides** (less preferred than config):
- `PI_BASH_YIELD_MS` — default yield in ms
- `PI_BASH_MAX_OUTPUT_CHARS` — in-memory output cap (chars)
- `OPENCLAW_BASH_PENDING_MAX_OUTPUT_CHARS` — pending stdout/stderr cap per stream
- `PI_BASH_JOB_TTL_MS` — TTL for finished sessions (bounded 1m–3h)

---

## process Tool

### Actions

| Action | Description |
|--------|-------------|
| `list` | Show running + finished sessions |
| `poll` | Drain new output for a session; reports exit status |
| `log` | Read aggregated output (supports `offset` + `limit`) |
| `write` | Send stdin (`data`, optional `eof`) |
| `send-keys` | Send key tokens or bytes to a PTY-backed session |
| `submit` | Send Enter/carriage return to a PTY session |
| `paste` | Send literal text (optionally with bracketed paste mode) |
| `kill` | Terminate a background session |
| `clear` | Remove a finished session from memory |
| `remove` | Kill if running, otherwise clear if finished |

### Notes

- Only backgrounded sessions appear in `list` / memory
- Sessions are **lost on gateway restart** (no disk persistence)
- Session logs only go into chat history if you call `process poll/log` (tool result gets recorded)
- `process` is scoped per agent — it only sees sessions from that agent
- `process list` includes a derived `name` (command verb + target) for quick scanning
- `process log` uses line-based `offset`/`limit`:
  - Both omitted → returns last 200 lines + paging hint
  - `offset` provided, `limit` omitted → returns from offset to end (not capped)

---

## Examples

### Run a Long Task and Poll Later

```json
{ "tool": "exec", "command": "sleep 5 && echo done", "yieldMs": 1000 }
```
→ Returns `{ status: "running", sessionId: "<id>" }`

```json
{ "tool": "process", "action": "poll", "sessionId": "<id>" }
```

### Start Immediately in Background

```json
{ "tool": "exec", "command": "npm run build", "background": true }
```

### Send stdin

```json
{ "tool": "process", "action": "write", "sessionId": "<id>", "data": "y\n" }
```

### Send PTY Keys

```json
{ "tool": "process", "action": "send-keys", "sessionId": "<id>", "keys": ["C-c"] }
```

### Submit Current Line (PTY)

```json
{ "tool": "process", "action": "submit", "sessionId": "<id>" }
```

### Paste Literal Text

```json
{ "tool": "process", "action": "paste", "sessionId": "<id>", "text": "line1\nline2\n" }
```

### Kill a Session

```json
{ "tool": "process", "action": "kill", "sessionId": "<id>" }
```

---

## Child Process Bridging

When spawning long-running child processes outside the exec/process tools (CLI respawns, gateway helpers), attach the child-process bridge helper to:
- Forward termination signals
- Detach listeners on exit/error
- Avoid orphaned processes on systemd
- Keep shutdown behavior consistent across platforms

---

## Related Topics
- [exec-tool-and-approvals.md](../04-security/exec-tool-and-approvals.md) — Exec approvals and YOLO mode
- [tools-reference.md](tools-reference.md) — All built-in tools
- [cron-and-automation.md](cron-and-automation.md) — Scheduling future work
