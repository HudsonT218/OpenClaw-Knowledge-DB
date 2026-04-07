# Logging Guide

**Last Updated**: 2026-04-07 (Session 38 — expanded with OpenTelemetry/OTLP export, diagnostics events, CLI options, and JSON output modes)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/logging.md (2026-04-07 — re-scraped, significant new content on OTel/diagnostics)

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

## CLI: Viewing Logs

```bash
# Live tail via RPC (recommended)
openclaw logs --follow

# With local time rendering
openclaw logs --follow --local-time

# JSON output (one event per line)
openclaw logs --follow --json

# Plain text (force non-TTY format)
openclaw logs --follow --plain

# Filter channel activity
openclaw channels logs --channel whatsapp
```

### `openclaw logs` Output Modes (JSON)

In JSON mode (`--json`), the CLI emits `type`-tagged objects:

| Type | Description |
|------|-------------|
| `meta` | Stream metadata (file, cursor, size) |
| `log` | Parsed log entry |
| `notice` | Truncation / rotation hints |
| `raw` | Unparsed log line |

> If the Gateway is unreachable, the CLI prints a hint to run `openclaw doctor`. If the local loopback Gateway asks for pairing, `openclaw logs` falls back to the local log file automatically.

---

## Gateway WebSocket Log Verbosity

`openclaw gateway` has WebSocket protocol logging for RPC traffic:

```bash
# Default: only interesting results (errors, parse errors, slow calls)
openclaw gateway

# Compact verbose output
openclaw gateway --verbose --ws-log compact

# Full verbose output
openclaw gateway --verbose --ws-log full
```

---

## Diagnostics and OpenTelemetry (OTLP)

Diagnostics are structured, machine-readable events for model runs and message-flow telemetry. They do **not** replace logs; they feed metrics, traces, and other exporters.

### Diagnostic Event Catalog

**Model usage:**
- `model.usage` — tokens, cost, duration, context, provider/model/channel, session IDs

**Message flow:**
- `webhook.received` — webhook ingress per channel
- `webhook.processed` — webhook handled + duration
- `webhook.error` — webhook handler errors
- `message.queued` — message enqueued for processing
- `message.processed` — outcome + duration + optional error

**Queue + session:**
- `queue.lane.enqueue` / `queue.lane.dequeue` — queue depth + wait time
- `session.state` — session state transition + reason
- `session.stuck` — session stuck warning + age
- `run.attempt` — run retry/attempt metadata
- `diagnostic.heartbeat` — aggregate counters

### Enable Diagnostics (No Exporter)

```json5
{
  diagnostics: {
    enabled: true,
  },
}
```

### Export to OpenTelemetry (OTLP/HTTP)

Requires the `diagnostics-otel` plugin. Works with any OpenTelemetry collector/backend that accepts OTLP/HTTP.

```bash
openclaw plugins enable diagnostics-otel
```

Or in config:
```json5
{
  plugins: {
    allow: ["diagnostics-otel"],
    entries: {
      "diagnostics-otel": {
        enabled: true,
      },
    },
  },
  diagnostics: {
    enabled: true,
    otel: {
      enabled: true,
      endpoint: "http://otel-collector:4318",
      protocol: "http/protobuf",   // only supported protocol currently
      serviceName: "openclaw-gateway",
      traces: true,
      metrics: true,
      logs: true,
      sampleRate: 0.2,             // root span sampling rate (0.0–1.0)
      flushIntervalMs: 60000,      // min 1000ms
    },
  },
}
```

Environment variables also supported: `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_SERVICE_NAME`, `OTEL_EXPORTER_OTLP_PROTOCOL`.

### Exported Metrics

**Model usage:**
| Metric | Type | Attributes |
|--------|------|-----------|
| `openclaw.tokens` | counter | `openclaw.token`, `openclaw.channel`, `openclaw.provider`, `openclaw.model` |
| `openclaw.cost.usd` | counter | `openclaw.channel`, `openclaw.provider`, `openclaw.model` |
| `openclaw.run.duration_ms` | histogram | channel, provider, model |
| `openclaw.context.tokens` | histogram | context, channel, provider, model |

**Message flow:**
| Metric | Type |
|--------|------|
| `openclaw.webhook.received` | counter |
| `openclaw.webhook.error` | counter |
| `openclaw.webhook.duration_ms` | histogram |
| `openclaw.message.queued` | counter |
| `openclaw.message.processed` | counter |
| `openclaw.message.duration_ms` | histogram |

**Queues + sessions:**
| Metric | Type |
|--------|------|
| `openclaw.queue.lane.enqueue` / `.dequeue` | counter |
| `openclaw.queue.depth` | histogram |
| `openclaw.queue.wait_ms` | histogram |
| `openclaw.session.state` | counter |
| `openclaw.session.stuck` / `.stuck_age_ms` | counter / histogram |
| `openclaw.run.attempt` | counter |

### Exported Spans

| Span | Key Attributes |
|------|---------------|
| `openclaw.model.usage` | channel, provider, model, sessionKey, sessionId, tokens.* |
| `openclaw.webhook.processed` | channel, webhook, chatId |
| `openclaw.webhook.error` | channel, webhook, chatId, error |
| `openclaw.message.processed` | channel, outcome, chatId, messageId, sessionKey, sessionId, reason |
| `openclaw.session.stuck` | state, ageMs, queueDepth, sessionKey, sessionId |

---

## Related Topics
- [diagnostics-flags.md](diagnostics-flags.md) — Per-subsystem verbose debug output
- [gateway-logging.md](gateway-logging.md) — WS log styles, subsystem prefixes, console capture
- [debugging-guide.md](debugging-guide.md) — /debug command and dev profile isolation
- [../../02-error-fixes/common-errors.md](../../02-error-fixes/common-errors.md) — Error quick-reference
