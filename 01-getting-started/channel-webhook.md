# Webhook Channel

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/webhook.md

---

## Overview

The webhook channel lets external systems POST messages to OpenClaw over HTTP. It is the primary integration surface for CI/CD pipelines, automation scripts, cron triggers, and any service that can make HTTP requests.

Unlike messaging channels, webhook sessions are stateless by default — each POST starts or continues a session identified by the `sessionId` in the request (or a derived key from the webhook path and sender).

---

## Quick Setup

```json5
{
  channels: {
    webhook: {
      enabled: true,
      accounts: [
        {
          id: "automation",
          path: "/webhooks/automation",
          secret: "your-shared-secret",
        },
      ],
    },
  },
}
```

Start the gateway: `openclaw gateway run`

Send a message:

```bash
curl -X POST https://your-gateway.com/webhooks/automation \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: your-shared-secret" \
  -d '{"message": "Run the daily summary"}'
```

---

## Account Config Reference

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "my-webhook",            // internal label
          path: "/webhooks/my-path",   // URL path (relative to gateway root)
          secret: "shared-secret",     // required for production — included as X-Webhook-Secret header
          agentId: "main",             // route to a specific agent (optional)
          dmPolicy: "open",            // webhooks are usually open (protected by secret)
          sessionId: "webhook:auto",   // fixed session ID (optional — use for stateful sessions)
        },
      ],
    },
  },
}
```

---

## Request Format

```json
POST /webhooks/my-path
Content-Type: application/json
X-Webhook-Secret: your-shared-secret

{
  "message": "Run the daily report",
  "sessionId": "optional-session-id",
  "sender": "optional-sender-id"
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `message` | Yes | The message text to deliver to the agent |
| `sessionId` | No | Session to use (creates or continues); defaults to webhook path |
| `sender` | No | Sender identity for routing/logging |

---

## Response Format

The webhook endpoint responds **synchronously** with the agent's reply:

```json
{
  "ok": true,
  "reply": "Report generated. See attached summary...",
  "sessionId": "webhook:auto",
  "runId": "run_abc123"
}
```

| Field | Description |
|-------|-------------|
| `ok` | `true` on success, `false` on error |
| `reply` | Agent's response text |
| `sessionId` | Session the run was attached to |
| `runId` | Background task run ID (for polling if async) |

---

## Signature Validation

For production webhooks, always set a `secret`. OpenClaw validates the `X-Webhook-Secret` header on each request:

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "ci-bot",
          path: "/webhooks/ci",
          secret: "${WEBHOOK_SECRET}",   // use env var for secrets
        },
      ],
    },
  },
}
```

Requests without the correct secret return **401 Unauthorized**.

---

## Multiple Webhooks

Run separate webhooks for different workflows, each routed to a different agent:

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "ci-webhook",
          path: "/webhooks/ci",
          secret: "${CI_WEBHOOK_SECRET}",
          agentId: "devops",
        },
        {
          id: "alerts-webhook",
          path: "/webhooks/alerts",
          secret: "${ALERTS_WEBHOOK_SECRET}",
          agentId: "monitoring",
        },
        {
          id: "daily-report",
          path: "/webhooks/report",
          secret: "${REPORT_WEBHOOK_SECRET}",
          agentId: "reporting",
          sessionId: "webhook:daily-report",   // persistent session
        },
      ],
    },
  },
}
```

---

## Stateful vs Stateless Sessions

### Stateless (default)

Each POST creates an independent context unless you provide the same `sessionId`:

```bash
curl -X POST /webhooks/ci \
  -H "X-Webhook-Secret: secret" \
  -d '{"message": "Build failed on main branch", "sessionId": "ci:main"}'

# Follow-up continues the session
curl -X POST /webhooks/ci \
  -H "X-Webhook-Secret: secret" \
  -d '{"message": "Here is the error log: ...", "sessionId": "ci:main"}'
```

### Persistent Session

Fix the session ID in config to always use the same context:

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "monitoring",
          path: "/webhooks/monitor",
          secret: "${SECRET}",
          sessionId: "webhook:monitoring",  // all requests share one session
        },
      ],
    },
  },
}
```

---

## Common Use Cases

### CI/CD Build Notifications

Trigger an AI summary on failed builds:

```bash
# GitHub Actions example
- name: Notify OpenClaw on failure
  if: failure()
  run: |
    curl -X POST ${{ secrets.OPENCLAW_WEBHOOK_URL }} \
      -H "Content-Type: application/json" \
      -H "X-Webhook-Secret: ${{ secrets.OPENCLAW_WEBHOOK_SECRET }}" \
      -d "{\"message\": \"Build failed on ${{ github.ref }}. Last commit: ${{ github.event.head_commit.message }}\"}"
```

### Cron-Driven Tasks

Combine with system cron to drive scheduled agent tasks:

```bash
# crontab entry — daily 8am report
0 8 * * * curl -s -X POST http://localhost:18789/webhooks/report \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: mysecret" \
  -d '{"message": "Generate daily summary"}'
```

> **Tip:** OpenClaw's built-in cron (`openclaw cron add ...`) is usually better than external cron for agent tasks — it has proper session management. Use the webhook channel for external system integrations.

### Alert Routing

Forward monitoring alerts (Grafana, PagerDuty, etc.) to the agent:

```json5
{
  channels: {
    webhook: {
      accounts: [
        {
          id: "grafana-alerts",
          path: "/webhooks/grafana",
          secret: "${GRAFANA_WEBHOOK_SECRET}",
          agentId: "monitoring",
        },
      ],
    },
  },
}
```

---

## Security Notes

- Always use a strong `secret` for production webhooks — never expose an open webhook endpoint
- Expose the gateway at a public URL only behind a reverse proxy with TLS (nginx, Caddy, Traefik)
- Use `dmPolicy: "open"` only for webhook accounts (it's appropriate here because the secret acts as the access control)
- See [Trusted Proxy Auth](../03-optimal-setups/trusted-proxy-auth.md) for reverse proxy setup

---

## Environment Variables

Webhook accounts don't have standardized env var names — use config with `${VAR_NAME}` substitution for secrets.

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| 401 Unauthorized | Wrong or missing `X-Webhook-Secret` header |
| 404 Not Found | Path in config doesn't match the URL you're POSTing to |
| No response / timeout | Gateway not running; check `openclaw status` |
| Agent not found | Verify `agentId` in webhook account config matches a configured agent |
| Response is empty | Agent returned nothing — check agent config and model availability |
| Sessions mixing | Different callers sharing a `sessionId` — use unique IDs per caller |

---

## Related Documents

- [Channel Configuration](channel-configuration.md)
- [Channel Routing](channel-routing.md)
- [Cron and Automation](../03-optimal-setups/cron-and-automation.md)
- [Trusted Proxy Auth](../03-optimal-setups/trusted-proxy-auth.md)
- [Gateway Administration](../03-optimal-setups/gateway-administration.md)
- [Tools Invoke API](../03-optimal-setups/tools-invoke-api.md)
