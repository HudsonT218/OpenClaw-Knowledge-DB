# Tools Invoke API

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/tools-invoke-http-api.md

---

## Overview

The Tools Invoke API is a simple HTTP endpoint that lets you directly invoke a single Gateway tool by name. Unlike the chat completions endpoints which run full agent loops, this hits a specific tool immediately and returns the result.

- **Always enabled** (no config flag needed)
- **Endpoint:** `POST /tools/invoke` (same port as Gateway)
- Default max payload: **2 MB**

---

## Authentication

Same auth paths as other Gateway HTTP endpoints:

| Auth Mode | How to Authenticate |
|-----------|---------------------|
| `token` / `password` | `Authorization: Bearer <token-or-password>` |
| `trusted-proxy` | Identity-aware proxy headers |
| `none` (private ingress) | No auth header required |

> **Security:** Full operator-access surface. Bearer auth here is treated as owner/operator trust for the whole gateway. Keep on loopback/tailnet/private ingress only.

For shared-secret auth (`token` / `password`): restores full operator defaults, ignores narrower `x-openclaw-scopes`.

For trusted identity-bearing HTTP modes: honors `x-openclaw-scopes` when present; falls back to full operator defaults when absent.

---

## Request Body

```json
{
  "tool": "sessions_list",
  "action": "json",
  "args": {},
  "sessionKey": "main",
  "dryRun": false
}
```

| Field | Required | Description |
|-------|----------|-------------|
| `tool` | Yes | Tool name to invoke |
| `action` | No | Mapped into args if the tool schema supports `action` and args omitted it |
| `args` | No | Tool-specific arguments (object) |
| `sessionKey` | No | Target session key. Defaults to `"main"` (honors `session.mainKey`) |
| `dryRun` | No | Reserved for future use; currently ignored |

---

## Responses

| Status | Body | Meaning |
|--------|------|---------|
| `200` | `{ ok: true, result }` | Success |
| `400` | `{ ok: false, error: { type, message } }` | Invalid request or tool input error |
| `401` | — | Unauthorized |
| `429` | — | Auth rate-limited (`Retry-After` set) |
| `404` | — | Tool not available (not found or not allowlisted by policy) |
| `405` | — | Method not allowed |
| `500` | `{ ok: false, error: { type, message } }` | Unexpected tool execution error (sanitized message) |

---

## Policy & Routing Behavior

Tool availability is filtered through the same 8-layer policy chain used by Gateway agents:

1. `tools.profile` / `tools.byProvider.profile`
2. `tools.allow` / `tools.byProvider.allow`
3. `agents.<id>.tools.allow` / `agents.<id>.tools.byProvider.allow`
4. Group policies (if session key maps to a group/channel)
5. Subagent policy (when invoking with a subagent session key)

If a tool is **not allowed by policy**, the endpoint returns **404**.

> Exec approvals are operator guardrails, not an additional auth boundary here. If a tool is reachable via Gateway auth + tool policy, `/tools/invoke` does not add an extra per-call approval prompt.

---

## Default HTTP Deny List

The following tools are blocked by default for HTTP invocation even if session policy allows them (RCE protection):

| Tool | Reason |
|------|--------|
| `exec` | Direct command execution (RCE surface) |
| `spawn` | Arbitrary child process creation |
| `shell` | Shell command execution |
| `fs_write` | Arbitrary file mutation |
| `fs_delete` | Arbitrary file deletion |
| `fs_move` | Arbitrary file move/rename |
| `apply_patch` | Can rewrite arbitrary files |
| `sessions_spawn` | Remote session/agent spawning |
| `sessions_send` | Cross-session message injection |
| `cron` | Persistent automation control plane |
| `gateway` | Gateway reconfiguration |
| `nodes` | Node command relay (can reach `system.run` on paired hosts) |
| `whatsapp_login` | Requires terminal QR scan; hangs on HTTP |

### Customizing the deny list

```json5
{
  gateway: {
    tools: {
      deny: ["browser"],       // Add more tools to block
      allow: ["gateway"],      // Remove tools from the default deny list
    },
  },
}
```

---

## Optional Headers

To help group policies resolve context:

| Header | Effect |
|--------|--------|
| `x-openclaw-message-channel: <channel>` | Set channel context (e.g. `slack`, `telegram`) |
| `x-openclaw-account-id: <accountId>` | When multiple accounts exist |

---

## Example

```bash
curl -sS http://127.0.0.1:18789/tools/invoke \
  -H 'Authorization: Bearer secret' \
  -H 'Content-Type: application/json' \
  -d '{
    "tool": "sessions_list",
    "action": "json",
    "args": {}
  }'
```

---

## Use Cases

- **Automation scripts**: invoke specific tools (e.g., `sessions_history`, `memory_search`) from external systems
- **Monitoring**: call `sessions_list` or `system.status` from a dashboard
- **Testing**: verify tool availability and policy config
- **CI/CD integration**: trigger tasks or check status from pipelines

---

## Related

- [OpenAI HTTP API](openai-http-api.md) — chat completions endpoint
- [OpenResponses API](openresponses-api.md) — item-based agent invocation
- [Exec Tool and Approvals](../04-security/exec-tool-and-approvals.md) — exec tool security model
