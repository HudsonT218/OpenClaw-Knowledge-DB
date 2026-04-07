# Retry Policy

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/retry.md

---

## Overview

OpenClaw retries per HTTP request, not per multi-step flow. This preserves ordering by retrying only the current step and avoids duplicating non-idempotent operations.

---

## Defaults

| Setting | Default |
|---------|---------|
| Attempts | 3 |
| Max delay cap | 30,000 ms |
| Jitter | 0.1 (10%) |
| Telegram min delay | 400 ms |
| Discord min delay | 500 ms |

---

## Per-Channel Behavior

### Discord

- Retries **only** on rate-limit errors (HTTP 429)
- Uses Discord `retry_after` when available, otherwise exponential backoff

### Telegram

- Retries on transient errors: 429, timeout, connect/reset/closed, temporarily unavailable
- Uses `retry_after` when available, otherwise exponential backoff
- Markdown parse errors are **not** retried; they fall back to plain text

---

## Configuration

Set retry policy per provider in `~/.openclaw/openclaw.json`:

```json5
{
  channels: {
    telegram: {
      retry: {
        attempts: 3,
        minDelayMs: 400,
        maxDelayMs: 30000,
        jitter: 0.1,
      },
    },
    discord: {
      retry: {
        attempts: 3,
        minDelayMs: 500,
        maxDelayMs: 30000,
        jitter: 0.1,
      },
    },
  },
}
```

---

## Notes

- Retries apply per request: message send, media upload, reaction, poll, sticker
- Composite flows do not retry completed steps
- Retries are transparent to the user (typing indicators remain active during retries)

---

## Related Documents

- [Streaming Guide](streaming-guide.md)
- [Channel Configuration](../01-getting-started/channel-configuration.md)
- [Messages Guide](messages-guide.md)
