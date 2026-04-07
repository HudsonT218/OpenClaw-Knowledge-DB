# Date and Time Configuration

**Last Updated**: 2026-04-07 (Session 38)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/date-time.md (2026-04-07 — scraped directly)

## Overview

OpenClaw defaults to **host-local time for transport timestamps** and **user timezone only in the system prompt**. Provider timestamps are preserved so tools keep their native semantics. The current time is always available via the `session_status` tool.

---

## Message Envelopes (Local by Default)

Inbound messages are wrapped with a timestamp (minute precision):

```
[WhatsApp +1555 2026-01-18 00:19 PST] hello
```

This envelope timestamp is **host-local by default**, regardless of the provider timezone.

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

| Setting | Values | Description |
|---------|--------|-------------|
| `envelopeTimezone` | `"local"` (default) | Uses host timezone |
| | `"utc"` | Uses UTC |
| | `"user"` | Uses `agents.defaults.userTimezone` (falls back to host) |
| | IANA string | Fixed zone, e.g. `"America/Chicago"` |
| `envelopeTimestamp` | `"on"` / `"off"` | Show/hide absolute timestamps in envelopes |
| `envelopeElapsed` | `"on"` / `"off"` | Show/hide elapsed time suffixes (e.g. `+2m`) |

### Examples

**Local (default):**
```
[WhatsApp +1555 2026-01-18 00:19 PST] hello
```

**User timezone:**
```
[WhatsApp +1555 2026-01-18 00:19 CST] hello
```

**With elapsed time enabled:**
```
[WhatsApp +1555 +30s 2026-01-18T05:19Z] follow-up
```

---

## System Prompt: Current Date & Time

If the user timezone is known, the system prompt includes a **Current Date & Time** section with the **time zone only** (no clock time) to keep prompt caching stable:

```
Time zone: America/Chicago
```

When the agent needs the current time, it uses the `session_status` tool — the status card includes a current timestamp.

### Setting the User Timezone

```json5
{
  agents: {
    defaults: {
      userTimezone: "America/Chicago",  // IANA timezone string
      timeFormat: "auto",               // "auto" | "12" | "24"
    },
  },
}
```

| Setting | Description |
|---------|-------------|
| `userTimezone` | Sets user-local timezone for prompt context |
| `timeFormat` | Controls 12h/24h display in the prompt. `auto` follows OS prefs (macOS/Windows) |

**Note**: The `auto` time format value is cached per process to avoid repeated system calls.

---

## System Event Lines (Local by Default)

Queued system events inserted into agent context are prefixed with the same timezone selection as message envelopes:

```
System: [2026-01-12 12:19:17 PST] Model switched.
```

---

## Tool Payloads (Provider-Native Timestamps)

Channel tools return **provider-native timestamps** with added normalized fields:

| Field | Type | Description |
|-------|------|-------------|
| `timestampMs` | number | Epoch milliseconds (UTC) |
| `timestampUtc` | string | ISO 8601 UTC string |

Raw provider fields are preserved:
- **Slack**: epoch-like strings from the API
- **Discord**: UTC ISO timestamps
- **Telegram/WhatsApp**: provider-specific numeric/ISO timestamps

If you need local time from tool payloads, convert downstream using the known timezone.

---

## Related Topics
- [timezone-configuration.md](timezone-configuration.md) — Per-agent timezone config (`agents.defaults.timezone`)
- [system-prompt-guide.md](system-prompt-guide.md) — How the system prompt is built
- [../05-memory-optimization/session-history-management.md](../05-memory-optimization/session-history-management.md) — Session history and context
