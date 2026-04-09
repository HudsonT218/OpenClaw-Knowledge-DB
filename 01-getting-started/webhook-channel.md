# Webhook Channel

**Last Updated**: 2026-04-08
**Confidence**: Verified (config syntax, pairing behavior) + Community-reported (advanced patterns)
**Sources**:
- https://docs.openclaw.ai/channels/webhook
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/channels/pairing

## Overview

The webhook channel turns your OpenClaw gateway into an HTTP endpoint that accepts POST requests. Any system that can fire an HTTP request — CI/CD pipelines, monitoring tools, cron systems, home automation controllers, scripts — can trigger OpenClaw agents and receive responses. This makes the webhook channel the primary integration point for external automation architectures.

Unlike messaging channels (Telegram, Discord, etc.) that maintain persistent connections, the webhook channel is pull-based: external systems POST to the gateway and optionally receive a synchronous reply.

---

## When to Use the Webhook Channel

| Use Case | Example |
|----------|---------|
| CI/CD triggers | GitHub Actions calls OpenClaw to summarize a failed build |
| Monitoring alerts | Prometheus fires a webhook; agent pages you on Telegram |
| Home automation | Home Assistant fires a webhook on a door event; agent logs it |
| External scheduled scripts | A cron job outside OpenClaw POSTs a daily summary request |
| Testing | Quickly send messages to an agent from the terminal |
| Cross-service integration | Zapier/n8n/Make calls your agent as part of a workflow |

For triggering agents *from within* OpenClaw, prefer [cron jobs](../03-optimal-setups/cron-and-automation.md) or heartbeat tasks.

---

## Basic Configuration

Add a webhook account under `channels.webhook` in `~/.openclaw/openclaw.json`:

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "automation-webhook",
          path: "/webhooks/automation",       // URL path to listen on
          secret: "your-strong-secret-here",  // HMAC signature validation
          agent: "main",                      // route messages to this agent
        },
      ],
      dmPolicy: "open",  // webhook is protected by secret, not by pairing
    },
  },
}
```

After saving, restart the gateway (channel config is not hot-reloaded):

```bash
openclaw gateway restart
openclaw status
```

The webhook is now available at:
```
http://localhost:18789/webhooks/automation
```

---

## Sending a Message

### Minimal Request

```bash
curl -X POST http://localhost:18789/webhooks/automation \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-strong-secret-here" \
  -d '{"message": "Run the daily report"}'
```

### With Agent Override

```bash
curl -X POST http://localhost:18789/webhooks/automation \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-strong-secret-here" \
  -d '{"message": "Summarize the build log", "agent": "coding"}'
```

### Synchronous (Wait for Response)

By default the webhook returns `202 Accepted` immediately and processes asynchronously. Add `"wait": true` to block for the agent's reply:

```bash
curl -X POST http://localhost:18789/webhooks/automation \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-strong-secret-here" \
  -d '{"message": "What is 2+2?", "wait": true}'
```

Response (when `wait: true`):
```json
{
  "reply": "4",
  "sessionId": "sess_abc123",
  "agent": "main",
  "tokensUsed": 42
}
```

Use synchronous mode only when the calling system genuinely needs the answer before proceeding — it adds 2–10 seconds of latency.

---

## Request Payload Reference

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `message` | string | Yes | The message to send to the agent |
| `agent` | string | No | Override the target agent for this request |
| `session` | string | No | Continue an existing session by ID |
| `wait` | boolean | No | Block until agent responds (default: `false`) |
| `context` | object | No | Structured metadata passed to the agent as context |

---

## Response Codes

| Code | Meaning |
|------|---------|
| `202 Accepted` | Message queued (async default) |
| `200 OK` | Response returned (only when `wait: true`) |
| `401 Unauthorized` | Missing or invalid `X-Webhook-Secret` header |
| `404 Not Found` | Path does not match any configured webhook |
| `503 Service Unavailable` | Agent is busy or unavailable |

---

## Security: Protecting the Webhook

### Secret Header Validation

Always set a `secret` in config and send it in `X-Webhook-Secret`. Generate a strong secret:

```bash
openssl rand -hex 32
```

Inject via environment variable (never hardcode in committed config):

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "automation-webhook",
          path: "/webhooks/automation",
          secret: "$WEBHOOK_SECRET",   // interpolated from environment
          agent: "main",
        },
      ],
    },
  },
}
```

### Network Restriction

The gateway binds to `127.0.0.1` by default — the webhook is not reachable externally unless you use a reverse proxy or Tailscale. Keep it that way unless you need external access. See [network-security.md](../04-security/network-security.md).

---

## Multiple Webhook Endpoints

Define multiple accounts, each with a different path, secret, and target agent:

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "ci-webhook",
          path: "/webhooks/ci",
          secret: "$CI_WEBHOOK_SECRET",
          agent: "coding",
        },
        {
          id: "monitoring-webhook",
          path: "/webhooks/monitoring",
          secret: "$MONITORING_WEBHOOK_SECRET",
          agent: "main",
        },
        {
          id: "home-webhook",
          path: "/webhooks/home",
          secret: "$HOME_WEBHOOK_SECRET",
          agent: "home",
        },
      ],
      dmPolicy: "open",
    },
  },
}
```

---

## Passing Structured Context

The `context` field passes key/value metadata into the agent prompt alongside the message:

```bash
curl -X POST http://localhost:18789/webhooks/ci \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: $CI_WEBHOOK_SECRET" \
  -d '{
    "message": "Build failed. Analyze the error and open a GitHub issue.",
    "context": {
      "repo": "myorg/myapp",
      "branch": "main",
      "run_id": "12345",
      "error": "TypeError: Cannot read properties of undefined"
    }
  }'
```

---

## Webhook + Notification Pattern

Common pattern: webhook receives an external event, agent processes it and notifies you via a messaging channel:

```
GitHub Actions -> POST /webhooks/ci (on build failure)
    -> OpenClaw agent parses the error
        -> Agent sends Telegram: "Build #123 failed: TypeError in src/api.ts"
```

---

## Debugging

```bash
# Check webhook is registered
openclaw status

# Watch live logs for incoming webhook requests
openclaw logs --follow --grep "webhook"

# Verbose test
curl -v -X POST http://localhost:18789/webhooks/automation \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-secret" \
  -d '{"message": "ping"}'
```

| Problem | Cause | Fix |
|---------|-------|-----|
| `401 Unauthorized` | Wrong/missing secret | Check `X-Webhook-Secret` matches config |
| `404 Not Found` | Path mismatch | Check `path` exactly matches URL |
| No response | Gateway not running | `openclaw status` |
| 404 after config change | Channel not reloaded | `openclaw gateway restart` |
| Agent not acting | Wrong agent ID or agent busy | Check `agent` field |

---

## Related Topics

- [channel-configuration.md](channel-configuration.md) — All channels overview
- [../03-optimal-setups/cron-and-automation.md](../03-optimal-setups/cron-and-automation.md) — Internal scheduling
- [../04-security/network-security.md](../04-security/network-security.md) — Exposing the gateway safely
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Automation patterns
