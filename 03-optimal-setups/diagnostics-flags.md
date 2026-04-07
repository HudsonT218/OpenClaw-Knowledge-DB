# Diagnostics Flags

**Last Updated**: 2026-04-07 (Session 28)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/diagnostics/flags.md

---

## Overview

Diagnostics flags enable targeted debug logging for specific subsystems without global verbosity. They are case-insensitive, opt-in strings with no performance impact unless explicitly checked by a subsystem.

---

## Configuration

### Via Config File

Requires gateway restart after changes:

```json5
{
  diagnostics: {
    flags: ["telegram.http", "gateway.*"]
  }
}
```

### Via Environment Variable

Takes effect immediately, no restart required:

```bash
export OPENCLAW_DIAGNOSTICS=telegram.http,telegram.payload
```

Disable all flags:

```bash
OPENCLAW_DIAGNOSTICS=0
```

---

## Pattern Matching

| Pattern | Matches |
|---------|---------|
| `telegram.http` | Only Telegram HTTP debug |
| `telegram.*` | All Telegram subsystem flags |
| `gateway.*` | All gateway subsystem flags |
| `*` | All diagnostics (global enable) |

---

## Log Output

**Default location**: `/tmp/openclaw/openclaw-YYYY-MM-DD.log`
**Format**: JSONL (one JSON object per line)
**Redaction**: Controlled by `logging.redactSensitive` setting

### Querying Logs

```bash
# Search for specific errors
rg "telegram http error" /tmp/openclaw/openclaw-*.log

# Live tail with filter
tail -f /tmp/openclaw/openclaw-$(date +%F).log | rg "telegram http error"

# All entries for a subsystem
rg '"flag":"telegram' /tmp/openclaw/openclaw-*.log
```

---

## Important Notes

- Minimum logging level must be `info` or lower; higher settings suppress diagnostics output
- Safe to leave enabled — only affects targeted subsystem log volume (no global overhead)
- Complements `/logging` gateway configuration

---

## Minimum Log Level Config

```json5
{
  logging: {
    level: "info"    // or "debug" for more verbose output
  }
}
```

---

## Related Docs

- [debugging-guide.md](debugging-guide.md) — Full debugging workflow
- [gateway-logging.md](gateway-logging.md) — Gateway log configuration
- [gateway-troubleshooting.md](gateway-troubleshooting.md) — Troubleshooting reference
