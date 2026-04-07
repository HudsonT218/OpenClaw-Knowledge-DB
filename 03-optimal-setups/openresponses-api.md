# OpenResponses API

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/openresponses-http-api.md

---

## Overview

OpenClaw's Gateway can serve an OpenResponses-compatible `POST /v1/responses` endpoint. This is the more agent-native evolution of the OpenAI API that supports item-based input (messages, images, files, function_call_output), client-side tools, and SSE streaming.

This endpoint is **disabled by default**. Enable it in config:

```json5
{
  gateway: {
    http: {
      endpoints: {
        responses: { enabled: true },
      },
    },
  },
}
```

**Endpoint:** `POST /v1/responses` (same port as Gateway)

When enabled, the same surface also includes:
- `GET /v1/models`
- `GET /v1/models/{id}`
- `POST /v1/embeddings`
- `POST /v1/chat/completions`

---

## Authentication & Routing

Same rules as the [OpenAI Chat Completions endpoint](openai-http-api.md):

- Bearer auth (`Authorization: Bearer <token>`) for token/password modes
- Trusted proxy headers for `trusted-proxy` mode
- Agent selection via `model: "openclaw"`, `model: "openclaw/<agentId>"`, or `x-openclaw-agent-id`
- Model override: `x-openclaw-model`
- Session routing: `x-openclaw-session-key`
- Channel context: `x-openclaw-message-channel`

This is a **full operator-access** surface. Keep it on loopback/tailnet/private ingress.

---

## Session Behavior

Default: **stateless per request** (new session key per call).

If the request includes an OpenResponses `user` string, the Gateway derives a stable session key — allowing repeated calls to share an agent session.

`previous_response_id` is supported: OpenClaw reuses the earlier response session when the request stays within the same agent/user/requested-session scope.

---

## Request Shape

### Supported fields

| Field | Description |
|-------|-------------|
| `input` | String or array of item objects |
| `instructions` | Merged into the system prompt |
| `tools` | Client tool definitions (function tools) |
| `tool_choice` | Filter or require client tools |
| `stream` | Enable SSE streaming |
| `max_output_tokens` | Best-effort output limit (provider dependent) |
| `user` | Stable session routing |
| `previous_response_id` | Session continuation |

**Accepted but currently ignored:** `max_tool_calls`, `reasoning`, `metadata`, `store`, `truncation`

---

## Input Items

### `message`

Roles: `system`, `developer`, `user`, `assistant`

- `system` and `developer` are appended to the system prompt
- The most recent `user` or `function_call_output` item becomes the "current message"
- Earlier user/assistant messages are included as history

### `function_call_output` (turn-based tools)

```json
{
  "type": "function_call_output",
  "call_id": "call_123",
  "output": "{\"temperature\": \"72F\"}"
}
```

### `input_image`

Supports base64 or URL sources:

```json
{
  "type": "input_image",
  "source": { "type": "url", "url": "https://example.com/image.png" }
}
```

Allowed MIME types: `image/jpeg`, `image/png`, `image/gif`, `image/webp`, `image/heic`, `image/heif`
Max size: 10MB

### `input_file`

```json
{
  "type": "input_file",
  "source": {
    "type": "base64",
    "media_type": "text/plain",
    "data": "SGVsbG8gV29ybGQh",
    "filename": "hello.txt"
  }
}
```

Allowed MIME types: `text/plain`, `text/markdown`, `text/html`, `text/csv`, `application/json`, `application/pdf`
Max size: 5MB

> File content is decoded and added to the **system prompt** as **untrusted external content** with boundary markers like `<<<EXTERNAL_UNTRUSTED_CONTENT id="...">>>`. PDFs are parsed for text first; if little text found, pages are rasterized to images.

---

## Client-Side Function Tools

Provide tools in the request:

```json
{
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get current weather",
        "parameters": { "type": "object", "properties": { "location": { "type": "string" } } }
      }
    }
  ]
}
```

If the agent calls a tool, the response returns a `function_call` output item. Send a follow-up request with `function_call_output` to continue the turn.

---

## File & Image Limits (Config)

```json5
{
  gateway: {
    http: {
      endpoints: {
        responses: {
          enabled: true,
          maxBodyBytes: 20000000,     // 20MB
          maxUrlParts: 8,
          files: {
            allowUrl: true,
            urlAllowlist: ["cdn.example.com", "*.assets.example.com"],
            maxBytes: 5242880,         // 5MB
            maxChars: 200000,
            maxRedirects: 3,
            timeoutMs: 10000,
            pdf: { maxPages: 4, maxPixels: 4000000, minTextChars: 200 },
          },
          images: {
            allowUrl: true,
            urlAllowlist: ["images.example.com"],
            maxBytes: 10485760,        // 10MB
            maxRedirects: 3,
            timeoutMs: 10000,
          },
        },
      },
    },
  },
}
```

Security note: URL allowlists are enforced before fetch and on redirect hops. Allowlisting a hostname does not bypass private/internal IP blocking.

---

## Streaming (SSE)

Set `stream: true`. Event types emitted:

- `response.created`
- `response.in_progress`
- `response.output_item.added`
- `response.content_part.added`
- `response.output_text.delta`
- `response.output_text.done`
- `response.content_part.done`
- `response.output_item.done`
- `response.completed`
- `response.failed` (on error)

---

## Errors

```json
{ "error": { "message": "...", "type": "invalid_request_error" } }
```

| Code | Meaning |
|------|---------|
| `401` | Missing/invalid auth |
| `400` | Invalid request body |
| `405` | Wrong HTTP method |

---

## Examples

### Non-streaming

```bash
curl -sS http://127.0.0.1:18789/v1/responses \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  -H 'Content-Type: application/json' \
  -H 'x-openclaw-agent-id: main' \
  -d '{
    "model": "openclaw",
    "input": "What is 2+2?"
  }'
```

### Streaming

```bash
curl -N http://127.0.0.1:18789/v1/responses \
  -H 'Authorization: Bearer YOUR_TOKEN' \
  -H 'Content-Type: application/json' \
  -d '{
    "model": "openclaw",
    "stream": true,
    "input": "Tell me a joke"
  }'
```

---

## Related

- [OpenAI HTTP API](openai-http-api.md) — chat completions endpoint and auth details
- [Tools Invoke API](tools-invoke-api.md) — direct single-tool invocation endpoint
