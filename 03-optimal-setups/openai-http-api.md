# OpenAI-Compatible HTTP API

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/openai-http-api.md

---

## Overview

OpenClaw's Gateway can serve an OpenAI-compatible HTTP endpoint that enables any existing OpenAI client (Open WebUI, LobeChat, LibreChat, curl, SDKs) to communicate with your Gateway as if it were the OpenAI API.

This endpoint is **disabled by default**. You must enable it in config first.

### Endpoints (when enabled)

| Endpoint | Description |
|----------|-------------|
| `POST /v1/chat/completions` | Chat completions (main OpenAI compat surface) |
| `GET /v1/models` | List available agent targets |
| `GET /v1/models/{id}` | Get one agent target by id |
| `POST /v1/embeddings` | Embeddings passthrough |
| `POST /v1/responses` | OpenResponses-compatible endpoint (see [OpenResponses API](openresponses-api.md)) |

All endpoints share the same Gateway port (WS + HTTP multiplex): `http://<gateway-host>:<port>/v1/...`

---

## Enabling

```json5
{
  gateway: {
    http: {
      endpoints: {
        chatCompletions: { enabled: true },
      },
    },
  },
}
```

---

## Authentication

Uses the standard Gateway auth configuration. Three modes:

| Auth Mode | How to Authenticate |
|-----------|---------------------|
| `token` / `password` | `Authorization: Bearer <token-or-password>` |
| `trusted-proxy` | Route through configured identity-aware proxy with identity headers |
| `none` (private ingress) | No auth header required |

> **Security:** This is a **full operator-access** surface. Bearer auth here grants the same trust as owning the gateway. Keep this endpoint on loopback/tailnet/private ingress only — do **not** expose it directly to the public internet.

### Auth detail

- **`token` / `password` modes**: ignores narrower `x-openclaw-scopes`; restores full operator defaults (`operator.admin`, `operator.approvals`, `operator.pairing`, `operator.read`, `operator.talk.secrets`, `operator.write`); treats chat turns as owner-sender turns.
- **Trusted identity-bearing HTTP modes** (`trusted-proxy`, `none`): honors `x-openclaw-scopes` when present; falls back to full operator defaults when absent.

---

## Agent-First Model Contract

OpenClaw uses the OpenAI `model` field as an **agent target**, not a raw provider model ID.

| `model` value | Routes to |
|---------------|-----------|
| `openclaw` | Configured default agent |
| `openclaw/default` | Configured default agent (stable alias) |
| `openclaw/<agentId>` | Specific named agent |

### Optional request headers

| Header | Effect |
|--------|--------|
| `x-openclaw-model: <provider/model>` | Overrides the backend model for this request |
| `x-openclaw-agent-id: <agentId>` | Agent selection override (compat alias) |
| `x-openclaw-session-key: <key>` | Fully controls session routing |
| `x-openclaw-message-channel: <channel>` | Sets synthetic ingress channel context |

Compatibility aliases still accepted:
- `model: "openclaw:<agentId>"`
- `model: "agent:<agentId>"`

---

## What `/v1/models` Returns

`/v1/models` returns OpenClaw **agent target** IDs — not raw provider/model catalogs. You'll always get:
- `openclaw`
- `openclaw/default`
- `openclaw/<agentId>` for each configured agent

Sub-agents do not appear here (they are internal topology).

---

## Session Behavior

By default the endpoint is **stateless per request** — a new session key is generated per call.

If the request includes an OpenAI `user` string, the Gateway derives a **stable session key** from it, allowing repeated calls to share an agent session.

---

## Streaming

Set `stream: true` to receive Server-Sent Events (SSE):

- `Content-Type: text/event-stream`
- Each event: `data: <json>`
- Stream ends with `data: [DONE]`

---

## Open WebUI Quick Setup

For a basic Open WebUI connection:

```
Base URL:             http://127.0.0.1:18789/v1
Docker on macOS:      http://host.docker.internal:18789/v1
API key:              your Gateway bearer token
Model:                openclaw/default
```

Quick smoke test:

```bash
curl -sS http://127.0.0.1:18789/v1/models \
  -H 'Authorization: Bearer YOUR_TOKEN'
```

If that returns `openclaw/default`, most Open WebUI setups can connect with the same base URL and token.

---

## Examples

### Non-streaming chat

```bash
curl -sS http://127.0.0.1:18789/v1/chat/completions \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "openclaw/default",
    "messages": [{"role":"user","content":"hi"}]
  }'
```

### Streaming with model override

```bash
curl -N http://127.0.0.1:18789/v1/chat/completions \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  -H 'Content-Type: application/json' \
  -H 'x-openclaw-model: openai/gpt-5.4' \
  -d '{
    "model": "openclaw/research",
    "stream": true,
    "messages": [{"role":"user","content":"hi"}]
  }'
```

### List models

```bash
curl -sS http://127.0.0.1:18789/v1/models \
  -H 'Authorization: Bearer YOUR_TOKEN'
```

### Embeddings

```bash
curl -sS http://127.0.0.1:18789/v1/embeddings \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  -H 'Content-Type: application/json' \
  -H 'x-openclaw-model: openai/text-embedding-3-small' \
  -d '{
    "model": "openclaw/default",
    "input": ["alpha", "beta"]
  }'
```

---

## Key Rules

- `/v1/models` returns OpenClaw agent targets, not raw provider catalogs.
- `openclaw/default` is always present for cross-environment stability.
- Backend model overrides go in `x-openclaw-model`, not the `model` field.
- `/v1/embeddings` supports `input` as string or array of strings.
