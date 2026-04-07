# Gateway Logging

**Last Updated**: 2026-04-07 (Session 17 — file logs, console output, WS log modes, redaction)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/logging.md (2026-04-07)

---

## Overview

OpenClaw has two log "surfaces":
- **Console output** — what you see in the terminal / Debug UI
- **File logs** — JSON lines written by the gateway logger

---

## File-Based Logger

Default rolling log file path (one file per day):
```
/tmp/openclaw/openclaw-YYYY-MM-DD.log
```

Date uses the gateway host's local timezone.

### Configuration

```json5
{
  logging: {
    file: "/var/log/openclaw/openclaw.log",  // override default path
    level: "debug",                           // error | warn | info | debug | trace
  },
}
```

| Field | Description |
|-------|-------------|
| `logging.file` | File log path (default: `/tmp/openclaw/openclaw-YYYY-MM-DD.log`) |
| `logging.level` | File log level (default: `info`) |

The Control UI Logs tab tails this file via the gateway (`logs.tail` RPC).

CLI equivalent:
```bash
openclaw logs --follow
```

### Verbose vs. Log Levels

- **File logs** are controlled exclusively by `logging.level`
- `--verbose` only affects **console verbosity** and WS log style; it does **not** raise the file log level
- To capture verbose-only details in file logs, set `logging.level` to `debug` or `trace`

---

## Console Output

```json5
{
  logging: {
    consoleLevel: "info",      // default
    consoleStyle: "pretty",    // pretty | compact | json
  },
}
```

| Field | Description |
|-------|-------------|
| `logging.consoleLevel` | Console log level (default: `info`) |
| `logging.consoleStyle` | Console format: `pretty` \| `compact` \| `json` (default: `pretty`) |

Console captures `console.log/info/warn/error/debug/trace` and writes them to file logs while still printing to stdout/stderr.

### Console Formatting

The console formatter is **TTY-aware** and prints consistent, prefixed lines:
- **Subsystem prefixes** on every line (e.g. `[gateway]`, `[canvas]`, `[tailscale]`)
- **Subsystem colors** (stable per subsystem) plus level coloring
- **Color when output is a TTY or the environment looks like a rich terminal** (`TERM`/`COLORTERM`/`TERM_PROGRAM`), respects `NO_COLOR`
- **Shortened subsystem prefixes**: drops leading `gateway/` + `channels/`, keeps last 2 segments (e.g. `whatsapp/outbound`)
- **WhatsApp message bodies** are logged at `debug` (use `--verbose` to see them)

---

## Tool Summary Redaction

Verbose tool summaries (e.g. `🛠️ Exec: ...`) can mask sensitive tokens before they hit the console stream. This is **tools-only** and does not alter file logs.

```json5
{
  logging: {
    redactSensitive: "tools",     // off | tools (default: tools)
    redactPatterns: [             // override default patterns
      "/Bearer [A-Za-z0-9._-]+/i",
      "MY_SECRET_PREFIX_[A-Z0-9]+"
    ],
  },
}
```

Default redaction patterns cover: common key assignments, CLI flags, JSON fields, bearer headers, PEM blocks, and popular token prefixes.

Masking behavior: keeps the first 6 + last 4 chars (length ≥ 18), otherwise `***`.

---

## Gateway WebSocket Logs

The gateway prints WebSocket protocol logs in two modes:

| Mode | Behavior |
|------|----------|
| **Normal (no `--verbose`)** | Only "interesting" RPC results: errors (`ok=false`), slow calls (≥ 50ms), parse errors |
| **Verbose (`--verbose`)** | All WS request/response traffic |

### WS Log Style Flags

```bash
# Only errors/slow (default)
openclaw gateway

# All WS traffic, paired format
openclaw gateway --verbose --ws-log compact

# All WS traffic, full metadata
openclaw gateway --verbose --ws-log full
```

| Flag | Description |
|------|-------------|
| `--ws-log auto` (default) | Optimized normal mode; compact output in verbose mode |
| `--ws-log compact` | Compact output (paired request/response) when verbose |
| `--ws-log full` | Full per-frame output when verbose |
| `--compact` | Alias for `--ws-log compact` |

---

## Tailing Logs

### CLI

```bash
openclaw logs --follow          # tail file logs
openclaw logs --follow --json   # structured JSON output
```

### Manual (shell)

```bash
tail -f /tmp/openclaw/openclaw-*.log
tail -f /tmp/openclaw/openclaw-*.log | grep -E "error|warn"
tail -f /tmp/openclaw/openclaw-*.log | grep -E "web-heartbeat|web-reconnect|web-inbound"
```

### Control UI

Open http://127.0.0.1:18789 → **Logs** tab to view and tail logs in the browser.

---

## Log Levels Summary

| Level | Use |
|-------|-----|
| `error` | Unrecoverable errors |
| `warn` | Recoverable issues, deprecation warnings |
| `info` | Normal operational messages (default) |
| `debug` | Diagnostic details including WS traffic |
| `trace` | Verbose internal execution trace |

---

## Common Patterns

### Capture Debug Logs for Troubleshooting

```json5
{
  logging: {
    level: "debug",
    consoleLevel: "debug",
    consoleStyle: "compact",
  },
}
```

### Reduce Console Noise in Production

```json5
{
  logging: {
    level: "info",
    consoleLevel: "warn",
    consoleStyle: "compact",
    redactSensitive: "tools",
  },
}
```

### JSON Console Output (for log aggregation)

```json5
{
  logging: {
    consoleStyle: "json",
    level: "info",
  },
}
```

---

## Related Topics

- [Gateway Health Checks](gateway-health-checks.md) — monitoring gateway status
- [Gateway Troubleshooting](gateway-troubleshooting.md) — runbook for common issues
- [Gateway Doctor](gateway-doctor.md) — repair and migration tool
- [Environment Variables](environment-variables.md) — OPENCLAW_* env vars
