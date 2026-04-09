# Advanced Webhook Patterns

**Last Updated**: 2026-04-08
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/channels/webhook
- https://docs.openclaw.ai/plugins/webhooks
- https://docs.openclaw.ai/gateway/configuration

## Overview

The webhooks plugin extends the basic webhook channel with TaskFlow integration, enabling complex multi-step workflows triggered by external HTTP requests. This page covers advanced patterns beyond basic webhook configuration — security hardening, retry logic, payload transformation, debugging, and TaskFlow-based orchestration.

---

## Webhooks Plugin vs. Webhook Channel

OpenClaw has two distinct webhook mechanisms. Understand which to use:

| Aspect | Webhook Channel | Webhooks Plugin |
|--------|----------------|----------------|
| Config location | `channels.webhook` | `plugins.entries.webhooks` |
| Purpose | Send a message to an agent | Trigger and manage TaskFlows |
| Response | Agent chat reply | TaskFlow state management |
| Actions supported | `message` field | 13 TaskFlow actions |
| Authentication | `X-Webhook-Secret` header | Bearer token or `x-openclaw-webhook-secret` |
| Best for | Simple triggers, monitoring alerts | Multi-step orchestration, external workflow control |

Use the **webhook channel** for simple "fire and forget" triggers. Use the **webhooks plugin** when you need to create, run, inspect, and resolve multi-step TaskFlows from external systems.

---

## Advanced Webhook Channel Patterns

### HMAC Signature Validation (Stronger Security)

The basic `X-Webhook-Secret` header is a simple shared secret. For higher security (GitHub-style), validate using HMAC-SHA256 of the request body.

Implement via a custom hook or pre-processing middleware. Example with nginx:

```nginx
# Validate HMAC signature before forwarding to Gateway
location /webhooks/ {
    # Check X-Hub-Signature-256 header
    if ($http_x_hub_signature_256 = "") {
        return 403;
    }
    proxy_pass http://127.0.0.1:18789;
}
```

Then verify in an OpenClaw pre-processing hook:

```typescript
api.registerHook("message:preprocessed", async (event) => {
  if (event.sourceChannel === "webhook") {
    const sig = event.headers["x-hub-signature-256"];
    const body = event.rawBody;
    const expected = "sha256=" + createHmac("sha256", process.env.WEBHOOK_SECRET)
      .update(body).digest("hex");
    if (sig !== expected) {
      return { block: true, reason: "HMAC signature mismatch" };
    }
  }
  return { block: false };
});
```

### Retry Logic (Caller-Side)

OpenClaw's webhook endpoint does not retry failed requests — the caller is responsible for retries. Common retry configurations for popular tools:

**GitHub Actions:**
```yaml
- name: Notify OpenClaw (with retry)
  uses: nick-fields/retry@v3
  with:
    timeout_minutes: 2
    max_attempts: 3
    retry_wait_seconds: 10
    command: |
      curl -f -X POST ${{ secrets.OPENCLAW_WEBHOOK_URL }} \
        -H "X-Webhook-Secret: ${{ secrets.WEBHOOK_SECRET }}" \
        -H "Content-Type: application/json" \
        -d '{"message": "Build ${{ job.status }}: ${{ github.sha }}"}'
```

**n8n:** Enable "Retry on Failure" in the HTTP Request node — set 3 retries, 30-second interval.

**Zapier:** Use the "Delay" + "Filter" pattern to retry failed webhooks.

### Idempotent Webhook Design

Prevent duplicate agent actions when webhooks are retried:

```bash
# Include a unique event ID in the payload
curl -X POST http://localhost:18789/webhooks/automation \
  -H "X-Webhook-Secret: $SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "message": "Process deployment event",
    "context": {
      "event_id": "deploy-abc123",
      "repo": "myorg/myapp",
      "sha": "abc123"
    }
  }'
```

In AGENTS.md or a skill:
```markdown
## Idempotency Rule
Before acting on any webhook event, check your MEMORY.md to see if 
you've already processed this `event_id`. If yes, skip with "already processed". 
If no, process it and log the event_id to MEMORY.md.
```

### Payload Transformation

The `context` field in webhook payloads passes arbitrary structured data to the agent. Use it to pre-transform payloads from external systems before the agent sees them:

```python
# Transform Datadog alert payload before forwarding
import json, hmac, hashlib, requests

def forward_datadog_alert(datadog_payload):
    # Transform Datadog format to OpenClaw-friendly format
    message = f"Datadog alert: {datadog_payload['title']}"
    context = {
        "severity": datadog_payload["priority"],
        "metric": datadog_payload["query"],
        "value": datadog_payload["current_value"],
        "threshold": datadog_payload["threshold"],
        "link": datadog_payload["url"],
    }
    
    payload = json.dumps({"message": message, "context": context})
    sig = hmac.new(SECRET.encode(), payload.encode(), hashlib.sha256).hexdigest()
    
    requests.post(
        "http://localhost:18789/webhooks/monitoring",
        headers={
            "Content-Type": "application/json",
            "X-Webhook-Secret": SECRET,
        },
        data=payload,
    )
```

---

## Webhooks Plugin: TaskFlow Integration

The webhooks plugin exposes TaskFlow management via HTTP, allowing external CI/CD systems, orchestrators, and services to drive complex multi-step agent workflows.

### Configuration

```json5
{
  plugins: {
    entries: {
      webhooks: {
        enabled: true,
        config: {
          routes: [
            {
              id: "ci-pipeline",
              sessionKey: "coding-agent",
              secret: "$CI_WEBHOOK_SECRET",
              path: "/webhooks/ci",
              description: "CI/CD pipeline webhook for coding agent",
            },
            {
              id: "data-pipeline",
              sessionKey: "data-agent",
              secret: "$DATA_WEBHOOK_SECRET",
              path: "/webhooks/data",
            },
          ],
        },
      },
    },
  },
}
```

### SecretRef for Credentials

Instead of plain secret strings, use SecretRef for secure credential handling:

```json5
{
  id: "ci-pipeline",
  sessionKey: "coding-agent",
  secret: {
    type: "env",
    name: "CI_WEBHOOK_SECRET",
  },
  // or from a file:
  secret: {
    type: "file",
    path: "/run/secrets/webhook-secret",
  },
}
```

### Supported Actions

All 13 actions use `POST` with JSON body and Bearer token (or `x-openclaw-webhook-secret` header):

| Action | Purpose |
|--------|---------|
| `create_flow` | Create a new TaskFlow |
| `run_task` | Execute a specific task within a flow |
| `get_flow` | Get current flow state |
| `list_flows` | List all flows for this route |
| `resolve_flow` | Mark flow as completed successfully |
| `resume_flow` | Resume a paused flow |
| `finish_flow` | Finish with result |
| `fail_flow` | Mark flow as failed |
| `cancel_flow` | Cancel a running flow |
| `pause_flow` | Pause execution |
| `get_task` | Get task details |
| `list_tasks` | List tasks in a flow |
| `update_task` | Update task state/data |

### Example: CI/CD Pipeline Webhook Flow

```bash
# 1. External CI creates a TaskFlow
FLOW_ID=$(curl -s -X POST http://localhost:18789/webhooks/ci \
  -H "Authorization: Bearer $CI_WEBHOOK_SECRET" \
  -H "Content-Type: application/json" \
  -d '{
    "action": "create_flow",
    "name": "Deploy Pipeline",
    "data": {
      "repo": "myorg/myapp",
      "branch": "main",
      "commit": "abc123"
    }
  }' | jq -r '.result.flowId')

# 2. Run the analysis task
curl -X POST http://localhost:18789/webhooks/ci \
  -H "Authorization: Bearer $CI_WEBHOOK_SECRET" \
  -H "Content-Type: application/json" \
  -d "{
    \"action\": \"run_task\",
    \"flowId\": \"$FLOW_ID\",
    \"task\": \"analyze_test_failures\"
  }"

# 3. Poll for completion
while true; do
  STATUS=$(curl -s -X POST http://localhost:18789/webhooks/ci \
    -H "Authorization: Bearer $CI_WEBHOOK_SECRET" \
    -H "Content-Type: application/json" \
    -d "{\"action\": \"get_flow\", \"flowId\": \"$FLOW_ID\"}" \
    | jq -r '.result.status')
  
  [ "$STATUS" = "completed" ] && break
  [ "$STATUS" = "failed" ] && exit 1
  sleep 5
done
```

### Request Format Reference

```json
{
  "action": "<action_name>",
  "flowId": "<flow-id>",        // required for flow-specific actions
  "taskId": "<task-id>",        // required for task-specific actions
  "name": "Flow Name",          // for create_flow
  "data": {}                    // arbitrary context data
}
```

### Authentication

Two equivalent methods:

```bash
# Option 1: Bearer token header
-H "Authorization: Bearer $WEBHOOK_SECRET"

# Option 2: Custom header
-H "x-openclaw-webhook-secret: $WEBHOOK_SECRET"
```

### Rate Limiting

The webhooks plugin implements built-in rate limiting:
- **Fixed-window rate limiting** per route
- **In-flight request limiting** to prevent queue flooding
- **Body size guards** (maximum payload size enforced)

For high-volume webhooks, batch multiple events into single requests.

---

## Debugging Webhook Issues

### Live Request Monitoring

```bash
# Watch incoming webhook requests in real time
openclaw logs --follow --grep "webhook"

# More verbose — see all gateway activity
openclaw logs --follow --level debug
```

### Test Webhook Endpoints

```bash
# Basic connectivity test
curl -v -X POST http://localhost:18789/webhooks/my-hook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: test-secret" \
  -d '{"message": "ping"}'

# Test synchronous response
curl -X POST http://localhost:18789/webhooks/my-hook \
  -H "Content-Type: application/json" \
  -H "X-Webhook-Secret: test-secret" \
  -d '{"message": "ping", "wait": true}'
```

### Webhook Debug Checklist

| Symptom | Check |
|---------|-------|
| `404 Not Found` | Path exactly matches config? Run `openclaw status` to confirm channels loaded |
| `401 Unauthorized` | Secret header value matches config? Check env var substitution |
| `202 Accepted` but no agent action | Agent ID correct? Agent idle? Check agent logs |
| `503 Service Unavailable` | Gateway running? `openclaw status` |
| No response at all | Gateway accessible? Try `curl http://localhost:18789/api/status` |
| Webhook works locally, not remotely | Gateway only bound to loopback; need reverse proxy or Tailscale |

### Config Reload After Changes

Webhook channel config is **not hot-reloaded**. After any webhook config change:

```bash
openclaw gateway restart
openclaw status  # verify webhook paths registered
```

---

## Security Hardening Summary

| Layer | Recommendation |
|-------|---------------|
| Secret strength | `openssl rand -hex 32` — minimum 32 hex chars |
| Secret storage | Environment variable (`"$WEBHOOK_SECRET"` in config), never plaintext |
| Network | Gateway on loopback; webhook only accessible via reverse proxy or Tailscale |
| HTTPS | All external webhook callers must use HTTPS to your reverse proxy |
| Rate limiting | Webhooks plugin has built-in limits; add nginx rate limiting for the webhook channel |
| Idempotency | Include event IDs; have agent check for duplicates |
| Input validation | Use `context` field for structured data; write skills that validate inputs |

---

## Related Topics

- [../01-getting-started/webhook-channel.md](../01-getting-started/webhook-channel.md) — Webhook channel basics
- [../03-optimal-setups/task-flow.md](../03-optimal-setups/task-flow.md) — TaskFlow orchestration
- [../04-security/network-security.md](../04-security/network-security.md) — Gateway network security
- [../10-tips-and-tricks/notification-systems.md](notification-systems.md) — Notification patterns
