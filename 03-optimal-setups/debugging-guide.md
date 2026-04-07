# Debugging Guide

**Last Updated**: 2026-04-07 (Session 28)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/help/debugging.md

---

## Overview

OpenClaw provides multiple debugging tools: in-chat `/debug` commands, raw stream logging, dev profile isolation, and subsystem-level diagnostic flags.

---

## In-Chat Debug Commands

The `/debug` command enables temporary config overrides (requires `commands.debug: true` in config):

```bash
/debug show                                          # show current overrides
/debug set messages.responsePrefix="[openclaw]"     # apply temporary setting
/debug unset messages.responsePrefix                 # remove a specific override
/debug reset                                         # clear all overrides, restore disk config
```

Enable in config:

```json5
{
  commands: {
    debug: true
  }
}
```

---

## Gateway Watch Mode (Dev)

### Auto-rebuild on Changes

```bash
pnpm gateway:watch
```

Automatically rebuilds and restarts on changes to source files, extensions, and config files.

### Dev Profile Isolation

```bash
pnpm gateway:dev
OPENCLAW_PROFILE=dev openclaw tui
```

Isolates state in `~/.openclaw-dev` with gateway port `19001`. Safe for experimentation without affecting production state.

### Fresh Start (Wipe Dev State)

```bash
pnpm gateway:dev:reset
```

Moves config, credentials, and sessions to trash (not permanent deletion).

---

## Raw Stream Logging

Captures the raw assistant stream for deep debugging. Logs may contain full prompts, tool output, and user data — delete after debugging.

### OpenClaw Raw Stream

```bash
# Enable at startup
pnpm gateway:watch --raw-stream
pnpm gateway:watch --raw-stream --raw-stream-path ~/.openclaw/logs/raw-stream.jsonl
```

**Environment variables:**

| Variable | Effect |
|----------|--------|
| `OPENCLAW_RAW_STREAM=1` | Enable raw stream logging |
| `OPENCLAW_RAW_STREAM_PATH` | Override output file path |

Default log: `~/.openclaw/logs/raw-stream.jsonl`

### pi-mono Raw Chunks (OpenAI-Compatible)

```bash
PI_RAW_STREAM=1
PI_RAW_STREAM_PATH=~/.pi-mono/logs/raw-openai-completions.jsonl
```

Default log: `~/.pi-mono/logs/raw-openai-completions.jsonl`

---

## Diagnostic Flags

Enable targeted debug logging for specific subsystems without global verbosity:

```json5
{
  diagnostics: {
    flags: ["telegram.http", "gateway.*"]
  }
}
```

Or via environment variable (no restart required):

```bash
OPENCLAW_DIAGNOSTICS=telegram.http,telegram.payload
```

**Log location**: `/tmp/openclaw/openclaw-YYYY-MM-DD.log` (JSONL format)

See [diagnostics-flags.md](diagnostics-flags.md) for the full list of available flags.

---

## Cache Trace Logging

For debugging prompt caching behavior:

```json5
{
  diagnostics: {
    cacheTrace: {
      enabled: true,
      filePath: "~/.openclaw/logs/cache-trace.jsonl"
    }
  }
}
```

Or: `OPENCLAW_CACHE_TRACE=1`

---

## General Debugging Commands

```bash
# Health check (includes channel probes)
openclaw status --deep

# Full diagnostic report (tokens redacted)
openclaw status --all

# Run doctor with auto-fix
openclaw doctor --fix

# View recent gateway logs
openclaw logs --tail 100

# Check specific session state
openclaw sessions list
openclaw sessions show <sessionKey>
```

---

## Security Note

Raw stream and cache trace logs may contain **full prompts, tool output, and user data**. Always:
- Delete logs after debugging
- Scrub sensitive information before sharing logs with anyone
- Do not commit log files to version control

---

## Related Docs

- [diagnostics-flags.md](diagnostics-flags.md) — Subsystem diagnostic flags reference
- [gateway-troubleshooting.md](gateway-troubleshooting.md) — Gateway-specific troubleshooting
- [gateway-doctor.md](gateway-doctor.md) — Doctor command reference
- [gateway-logging.md](gateway-logging.md) — Gateway log configuration
