# Webhooks Plugin

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/webhooks.md (primary — scraped directly)

## Overview

The Webhooks plugin adds authenticated HTTP routes that bind external automation to OpenClaw TaskFlows.

Use it when you want a trusted system such as Zapier, n8n, a CI job, or an internal service to create and drive managed TaskFlows without writing a custom plugin first.

The Webhooks plugin runs **inside the Gateway process**.

---

## Configure Routes

Set config under `plugins.entries.webhooks.config`:

```json5
{
  plugins: {
    entries: {
      webhooks: {
        enabled: true,
        config: {
          routes: {
            zapier: {
              path: "/plugins/webhooks/zapier",
              sessionKey: "agent:main:main",
              secret: {
                source: "env",
                provider: "default",
                id: "OPENCLAW_WEBHOOK_SECRET",
              },
              controllerId: "webhooks/zapier",
              description: "Zapier TaskFlow bridge",
            },
          },
        },
      },
    },
  },
}
```

**Route fields:**

| Field | Required | Default | Description |
|-------|---------|---------|-------------|
| `enabled` | No | `true` | Enable/disable this route |
| `path` | No | `/plugins/webhooks/<routeId>` | HTTP path for the route |
| `sessionKey` | Yes | — | Session that owns the bound TaskFlows |
| `secret` | Yes | — | Shared secret or SecretRef |
| `controllerId` | No | — | Optional controller ID for created managed flows |
| `description` | No | — | Operator note |

**Supported `secret` inputs:**
- Plain string
- SecretRef with `source: "env" | "file" | "exec"`

If a secret-backed route cannot resolve its secret at startup, the plugin skips that route and logs a warning.

---

## Security Model

Each route is trusted to act with the TaskFlow authority of its configured `sessionKey`.

Best practices:
- Use a strong unique secret per route
- Prefer secret references over inline plaintext secrets
- Bind routes to the narrowest session that fits the workflow
- Expose only the specific webhook path you need

The plugin applies:
- Shared-secret authentication
- Request body size and timeout guards
- Fixed-window rate limiting
- In-flight request limiting
- Owner-bound TaskFlow access

---

## Request Format

Send `POST` requests with:
- `Content-Type: application/json`
- `Authorization: Bearer <secret>` or `x-openclaw-webhook-secret: <secret>`

```bash
curl -X POST https://gateway.example.com/plugins/webhooks/zapier \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_SHARED_SECRET' \
  -d '{"action":"create_flow","goal":"Review inbound queue"}'
```

---

## Supported Actions

| Action | Description |
|--------|-------------|
| `create_flow` | Creates a managed TaskFlow for the route's bound session |
| `get_flow` | Get a specific flow |
| `list_flows` | List all flows |
| `find_latest_flow` | Find the most recent flow |
| `resolve_flow` | Resolve a flow |
| `get_task_summary` | Get task summary |
| `set_waiting` | Set flow to waiting state |
| `resume_flow` | Resume a paused flow |
| `finish_flow` | Mark flow as finished |
| `fail_flow` | Mark flow as failed |
| `request_cancel` | Request flow cancellation |
| `cancel_flow` | Cancel a flow |
| `run_task` | Create a managed child task inside an existing flow |

### `create_flow` Example

```json
{
  "action": "create_flow",
  "goal": "Review inbound queue",
  "status": "queued",
  "notifyPolicy": "done_only"
}
```

### `run_task` Example

```json
{
  "action": "run_task",
  "flowId": "flow_123",
  "runtime": "acp",
  "childSessionKey": "agent:main:acp:worker",
  "task": "Inspect the next message batch"
}
```

Allowed runtimes for `run_task`: `subagent`, `acp`.

---

## Response Shape

**Success:**

```json
{
  "ok": true,
  "routeId": "zapier",
  "result": {}
}
```

**Error:**

```json
{
  "ok": false,
  "routeId": "zapier",
  "code": "not_found",
  "error": "TaskFlow not found.",
  "result": {}
}
```

The plugin intentionally scrubs owner/session metadata from webhook responses.

---

## Related

- [../03-optimal-setups/taskflow-guide.md](../03-optimal-setups/taskflow-guide.md) — Task Flow orchestration
- [../03-optimal-setups/automation-hooks.md](../03-optimal-setups/automation-hooks.md) — Hooks and webhooks overview
- [plugin-architecture.md](plugin-architecture.md) — Plugin internals
