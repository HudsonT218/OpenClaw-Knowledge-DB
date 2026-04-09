# Gateway API Reference

**Last Updated**: 2026-04-08 (Cycle 3)
**Confidence**: Verified (endpoint list, auth method) + Community-reported (port map, WebSocket details)
**Sources**:
- https://blink.new/blog/openclaw-api-guide-endpoints-integration-2026
- https://docs.openclaw.ai/gateway/api (404 as of 2026-04-08 — referenced by community)
- https://www.glbgpt.com/hub/openclaw-api-complete-guide/

## Overview

The OpenClaw Gateway exposes a local HTTP REST API and a WebSocket control plane on port 18789. External applications — scripts, integrations, other services — use this API to send messages to your agent, read conversation history, manage cron jobs, and register webhooks. All protected endpoints require a Bearer token.

---

## Port Map

| Port | Purpose |
|------|---------|
| 18789 | Primary Gateway — REST API and WebSocket |
| 18791 | Control UI (dashboard) |
| 18792 | Canvas host |
| 18800+ | Dynamic per-agent ports (assigned at runtime) |

---

## Authentication

Set a gateway token once:

```bash
openclaw config set gateway.token "your-super-secret-token"
```

Or in `openclaw.json`:

```json5
{
  gateway: {
    token: "your-super-secret-token",
  },
}
```

Include it in every protected request:

```
Authorization: Bearer your-super-secret-token
```

Security note: As of April 2026, over 17,000 OpenClaw instances are discoverable on Shodan with no authentication. Always set a token before exposing port 18789 on any network.

---

## REST Endpoints

The Gateway exposes 12 core REST endpoints across 6 categories:

### Health

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/status` | No | Health check, version, uptime |

**Response example:**
```json
{
  "status": "ok",
  "version": "2026.4.8",
  "uptime": 3847,
  "sessions": 2
}
```

### Sessions

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/sessions` | Yes | List all active sessions |
| POST | `/api/sessions` | Yes | Create a new isolated session |
| POST | `/api/sessions/main/messages` | Yes | Send message to main session |
| POST | `/api/sessions/:key/messages` | Yes | Send message to named session |
| GET | `/api/sessions/:key/history` | Yes | Read conversation history |

**Send message example:**
```bash
curl -X POST http://localhost:18789/api/sessions/main/messages \
  -H "Authorization: Bearer your-token" \
  -H "Content-Type: application/json" \
  -d '{"message": "Summarize my task queue"}'
```

**Response:**
```json
{
  "id": "msg_abc123",
  "session": "main",
  "response": "Here is your task queue summary...",
  "model": "anthropic/claude-sonnet-4-6",
  "tokens": 847
}
```

### Cron

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/cron` | Yes | List all scheduled tasks |
| POST | `/api/cron` | Yes | Create a scheduled task |
| DELETE | `/api/cron/:id` | Yes | Remove a scheduled task |

**Create task example:**
```bash
curl -X POST http://localhost:18789/api/cron \
  -H "Authorization: Bearer your-token" \
  -H "Content-Type: application/json" \
  -d '{
    "schedule": "0 9 * * 1-5",
    "message": "Check GitHub notifications",
    "session": "main"
  }'
```

### Hooks (Webhooks)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/hooks` | Yes | List registered webhooks |
| POST | `/api/hooks` | Yes | Register a new webhook |

### Skills

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/skills` | Yes | List installed skills |

---

## OpenAI-Compatible Endpoint

OpenClaw can mimic an OpenAI server, allowing tools that speak the OpenAI API to route through your agent:

```
POST /v1/chat/completions
Authorization: Bearer your-token
```

Pass your agent ID in the `model` parameter:

```json
{
  "model": "openclaw:main",
  "messages": [{"role": "user", "content": "Hello"}]
}
```

This is useful for routing Claude Code, Cursor, or other OpenAI-compatible clients through your local OpenClaw instance.

---

## WebSocket Protocol

The Gateway's WebSocket endpoint operates on port 18789 alongside the REST API. It is the primary control plane for multi-agent orchestration.

### Connection

```
ws://localhost:18789/ws
Authorization: Bearer your-token  (in header or first frame)
```

### Frame Format

**Request frame:**
```json
{ "type": "req", "id": "req_1", "method": "agent.send", "params": { "message": "..." } }
```

**Response frame:**
```json
{ "type": "res", "id": "req_1", "result": { ... } }
```

**Event frame:**
```json
{ "type": "event", "event": "agent.message", "payload": { ... }, "seq": 42, "stateVersion": 7 }
```

### Connection Rules

- The first frame sent must be a `"connect"` message, or the server issues a hard closure
- Node devices declare their role and capabilities in the connect frame:
  ```json
  { "type": "connect", "role": "node", "caps": ["exec", "read", "write"] }
  ```

### Event Types

| Event | Description |
|-------|-------------|
| `agent` | Agent state changes, task start/stop |
| `chat` | Incoming/outgoing messages |
| `presence` | User presence updates |
| `health` | Gateway health events |
| `heartbeat` | Heartbeat run results |
| `cron` | Cron task execution events |

---

## Rate Limiting

The Gateway itself does not impose request-level rate limits on the local REST API. Rate limits come from upstream LLM providers:

- Anthropic Tier 1: 50 requests/minute
- Higher tiers scale to 4,000 RPM

When a provider returns a 429, OpenClaw enters provider cooldown and routes to fallbacks (if configured). The gateway does NOT auto-switch providers on 429 without a configured `fallbacks` list.

**Recovery after false rate-limit cooldown:**
```bash
# Edit auth profiles to clear usage stats
# File: ~/.openclaw/agents/<id>/agent/auth-profiles.json
# Delete the "usageStats" section, then restart the gateway
openclaw gateway restart
```

---

## Security Hardening for API Exposure

```json5
{
  gateway: {
    token: "strong-random-secret-here",
    // Restrict Control UI origins for remote access
    controlUi: {
      allowedOrigins: ["https://openclaw.yourdomain.com"],
    },
  },
}
```

For remote access, always place the gateway behind a reverse proxy with TLS. Never expose port 18789 directly to the internet. See [network-security.md](../04-security/network-security.md) for full guidance.

---

## Related Topics

- [../04-security/network-security.md](../04-security/network-security.md) — Reverse proxy and TLS
- [../03-optimal-setups/hooks-system.md](../03-optimal-setups/hooks-system.md) — Webhook hooks
- [../03-optimal-setups/cron-and-automation.md](../03-optimal-setups/cron-and-automation.md) — Cron via API
- [../01-getting-started/docker-deployment.md](../01-getting-started/docker-deployment.md) — Docker + port exposure
