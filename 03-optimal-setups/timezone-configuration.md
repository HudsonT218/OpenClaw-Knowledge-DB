# Timezone Configuration

**Last Updated**: 2026-04-07 (Session 8 — added date-time reference section)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/timezone (primary — scraped directly)
- https://docs.openclaw.ai/date-time (date/time reference)

## Overview

OpenClaw standardizes timestamps so the model sees a **single reference time**. Timezone settings affect:
- Message envelope headers (what the model sees around each message)
- Heartbeat `activeHours` scheduling
- Cron job schedule expressions
- The system prompt's "Current Date & Time" section

---

## Message Envelope Timestamps

Every inbound message is wrapped in an envelope header:

```
[Provider ... 2026-01-05 16:26 PST] message text
```

The timestamp is **host-local by default** with minutes precision.

### Configuration

```json5
{
  agents: {
    defaults: {
      envelopeTimezone: "local",  // "utc" | "local" | "user" | IANA timezone
      envelopeTimestamp: "on",    // "on" | "off"
      envelopeElapsed: "on",      // "on" | "off"
    },
  },
}
```

| Option | Effect |
|--------|--------|
| `"local"` (default) | Host-local timezone |
| `"utc"` | UTC |
| `"user"` | Uses `agents.defaults.userTimezone` (falls back to host timezone) |
| `"America/New_York"` | Any explicit IANA timezone |
| `envelopeTimestamp: "off"` | Removes absolute timestamps from headers |
| `envelopeElapsed: "off"` | Removes elapsed time suffixes (the `+2m` style) |

### Examples

**Local (default):**
```
[Signal Alice +1555 2026-01-18 00:19 PST] hello
```

**Fixed timezone (e.g., Europe/Vienna):**
```
[Signal Alice +1555 2026-01-18 06:19 GMT+1] hello
```

**With elapsed time:**
```
[Signal Alice +1555 +2m 2026-01-18T05:19Z] follow-up
```

---

## User Timezone for the System Prompt

Set `agents.defaults.userTimezone` to tell the model the user's local time zone. If unset, OpenClaw resolves the **host timezone at runtime** (no config write).

```json5
{
  agents: {
    defaults: {
      userTimezone: "America/Chicago",
    },
  },
}
```

The system prompt includes:
- `Current Date & Time` section with local time and timezone
- `Time format: 12-hour` or `24-hour`

Control the format with `agents.defaults.timeFormat` (`auto` | `12` | `24`).

---

## Tool Payloads

Tool calls that read messages (`channels.discord.readMessages`, `channels.slack.readMessages`, etc.) return **raw provider timestamps**. OpenClaw also attaches normalized fields for consistency:

- `timestampMs` — UTC epoch milliseconds
- `timestampUtc` — ISO 8601 UTC string

Raw provider fields are preserved alongside these normalized fields.

---

## Timezone for Cron and Heartbeat

Both cron expressions and heartbeat `activeHours` use the timezone settings:

```json5
{
  agents: {
    defaults: {
      heartbeat: {
        every: "30m",
        activeHours: { start: "08:00", end: "22:00" },
        // activeHours uses userTimezone if set, else host timezone
      },
    },
  },
  cron: {
    jobs: [
      {
        schedule: "0 9 * * *",    // 9 AM in the configured timezone
        timezone: "America/New_York",  // per-job override
      },
    ],
  },
}
```

Per-cron-job timezone overrides are supported. See [cron-and-automation.md](cron-and-automation.md) for cron scheduling details.

---

## Common Configurations

### Host in UTC, User in US/East Coast

```json5
{
  agents: {
    defaults: {
      userTimezone: "America/New_York",
      envelopeTimezone: "user",   // shows Eastern time in envelopes
      timeFormat: "12",
    },
  },
}
```

### Remove Timestamps Entirely

```json5
{
  agents: {
    defaults: {
      envelopeTimestamp: "off",
      envelopeElapsed: "off",
    },
  },
}
```

### UTC Everything

```json5
{
  agents: {
    defaults: {
      envelopeTimezone: "utc",
      userTimezone: "UTC",
    },
  },
}
```

---

## Date & Time Reference

Full reference for all date/time behavior in OpenClaw.

### Default behavior summary

OpenClaw defaults to **host-local time for transport timestamps** and **user timezone only in the system prompt**. Provider timestamps are preserved so tools keep their native semantics.

### System prompt: Current Date & Time

If the user timezone is known, the system prompt includes a `Current Date & Time` section with the **timezone only** (no clock/time) — this keeps prompt caching stable:

```
Time zone: America/Chicago
```

When the agent needs the current time, it should use the `session_status` tool — the status card includes a current timestamp line.

### System event lines

Queued system events inserted into agent context are prefixed with a timestamp using the same timezone as message envelopes (default: host-local):

```
System: [2026-01-12 12:19:17 PST] Model switched.
```

### Time format detection (auto)

When `timeFormat: "auto"`, OpenClaw inspects the OS preference (macOS/Windows) and falls back to locale formatting. The detected value is **cached per process** to avoid repeated system calls.

### Tool payloads and connectors

Channel tools return **provider-native timestamps** plus normalized fields:

| Field | Type | Description |
|-------|------|-------------|
| `timestampMs` | number | Epoch milliseconds (UTC) |
| `timestampUtc` | string | ISO 8601 UTC string |

Raw provider fields are also preserved:
- **Slack**: epoch-like strings from the API
- **Discord**: UTC ISO timestamps
- **Telegram/WhatsApp**: provider-specific numeric/ISO timestamps

If you need local time from a tool payload, convert downstream using the known timezone.

---

## Related

- [heartbeat-configuration.md](heartbeat-configuration.md) — `activeHours` uses timezone for scheduling
- [cron-and-automation.md](cron-and-automation.md) — cron expressions use timezone for scheduling
- [environment-variables.md](environment-variables.md) — `TZ` environment variable affects host timezone
