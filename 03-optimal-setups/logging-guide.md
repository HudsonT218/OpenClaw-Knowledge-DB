# Logging Guide

**Last Updated**: 2026-04-07 (Session 29 — new doc from official logging reference)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/logging.md

## Overview

OpenClaw writes structured logs to a rolling daily file and optionally to the console. Log verbosity, output style, and sensitive data handling are all configurable.

---

## Log File Location

By default, logs go to:
```
/tmp/openclaw/openclaw-YYYY-MM-DD.log
```

Date is based on the gateway host's local timezone. Override with:
```json5
{
  logging: {
    file: "/path/to/openclaw.log",
  },
}
```

---

## Log Levels

Three settings control verbosity independently:

| Setting | Controls | Default |
|---------|---------|---------|
| `logging.level` | File log verbosity | `info` |
| `logging.consoleLevel` | Console output verbosity | `info` |
| `OPENCLAW_LOG_LEVEL` env var | Overrides both | — |

Supported levels: `trace` → `debug` → `info` → `warn` → `error`

**CLI override** (per-command):
```bash
openclaw gateway start --log-level debug
```

---

## Configuration

```json5
{
  logging: {
    level: "info",                      // file log level
    consoleLevel: "info",               // console output level
    consoleStyle: "pretty",             // pretty | compact | json
    file: "/tmp/openclaw/my.log",       // optional path override
    redactSensitive: "tools",           // tools | off
    redactPatterns: ["sk-.*"],          // extra regex patterns to redact
  },
}
```

---

## Console Output Styles

| Style | Description |
|-------|-------------|
| `pretty` | Colored, human-readable with timestamps (default) |
| `compact` | Tighter format; good for extended sessions in a terminal |
| `json` | Line-delimited JSON — use with log processors (e.g. Loki, Datadog) |

---

## File Log Format

File logs are stored as **JSONL** (JSON Lines) — one JSON object per line. Each entry includes structured fields:

```json
{"time":"2026-04-07T08:30:00.000Z","level":"info","subsystem":"gateway","msg":"Started on :18789"}
```

---

## Sensitive Data Redaction

Redaction applies to **console output only** — file logs are unaltered.

| Setting | Behavior |
|---------|---------|
| `logging.redactSensitive: "tools"` | Redacts API keys and tokens in tool output (default) |
| `logging.redactSensitive: "off"` | No redaction |
| `logging.redactPatterns: ["sk-.*"]` | Adds custom regex patterns; matched strings replaced |

---

## Subsystem Debug Logging

For targeted debugging, use [Diagnostics Flags](diagnostics-flags.md) to enable verbose output per subsystem:

```bash
# Via env var
OPENCLAW_DIAGNOSTICS="gateway:*,channels:whatsapp" openclaw gateway start

# Or in config
{
  diagnostics: {
    patterns: ["gateway:*", "channels:whatsapp"],
  },
}
```

Diagnostic output is written as JSONL to a separate file (see [diagnostics-flags.md](diagnostics-flags.md)).

---

## Log Rotation

Logs rotate daily by date. Old log files are **not** automatically deleted — manage disk space manually or with a tool like `logrotate` on Linux.

---

## Viewing Logs

```bash
# Tail the current log file
openclaw logs --follow

# Show last 100 lines
openclaw logs --lines 100

# Filter (pipe to grep)
openclaw logs --follow | grep "error\|warn"
```

---

## Related Topics
- [diagnostics-flags.md](diagnostics-flags.md) — Per-subsystem verbose debug output
- [debugging-guide.md](debugging-guide.md) — /debug command and dev profile isolation
- [../../02-error-fixes/common-errors.md](../../02-error-fixes/common-errors.md) — Error quick-reference
