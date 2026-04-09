# Error Codes Reference

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/gateway/security
- https://docs.openclaw.ai/nodes

## Overview

OpenClaw uses structured error codes across its Gateway, authentication, tools, and node systems. This reference catalogs all known error codes with causes and resolution steps.

---

## HTTP Status Codes

| Status | When Raised | Resolution |
|--------|-------------|-----------|
| `401` | Missing or invalid authentication token | Verify `gateway.auth.token` in config; re-enter token in client |
| `403` | Valid token but insufficient permissions | Check scopes; review `gateway.auth.mode` config |
| `404` | Endpoint not found | Check API path; verify Gateway version supports the endpoint |
| `429` | Rate limit exceeded (provider-side) | Wait for cooldown; add fallback models; check provider quota |
| `500` | Internal Gateway error | Check Gateway logs (`openclaw logs --follow`); restart if persistent |
| `503` | Gateway starting up or overloaded | Wait for startup; reduce concurrent request load |

---

## Gateway Auth Error Codes

These codes appear in WebSocket frames and Gateway logs when authentication fails:

| Code | Meaning | Resolution |
|------|---------|-----------|
| `AUTH_TOKEN_MISSING` | Required auth token not sent in connection request | Paste token in client; check `gateway.auth.token` config |
| `AUTH_TOKEN_MISMATCH` | Auth token sent but doesn't match configured secret | Update client with correct token; run `openclaw doctor --generate-gateway-token` to rotate |
| `AUTH_DEVICE_TOKEN_MISMATCH` | Cached device-level token is stale or revoked | Rotate token; delete and re-pair device |
| `PAIRING_REQUIRED` | Device recognized but not yet approved by owner | Run `openclaw devices approve <requestId>` or approve in Control UI |
| `device identity required` | Missing device identity in secure context | Enable HTTPS or configure device auth properly |
| `origin not allowed` | Browser origin not in Control UI allowlist | Add origin to `gateway.controlUi.allowedOrigins` |
| `too many failed authentication attempts` | Repeated auth failures triggered rate limiting | Wait for lockout to expire; check token configuration |

---

## Provider / Model Error Codes

### Anthropic

| Error | Cause | Resolution |
|-------|-------|-----------|
| `HTTP 429: rate_limit_error` | Anthropic quota exhausted | Check console.anthropic.com usage; upgrade plan or wait for reset |
| `Extra usage is required for long context requests` | Credential not eligible for 1M context beta | Disable `context1m`; use eligible credential; configure fallback without `context1m` |
| `context too large` | Session history exceeds context window | Run `/compact` or `/new` to reset session |
| `LLM request rejected: messages.content.tool_use.input field required` | Stale session history with malformed tool call | Run `/new` to start fresh session |

### General Provider Errors

| Error | Cause | Resolution |
|-------|-------|-----------|
| `FallbackSummaryError` | All models in fallback chain failed | Check provider credentials; add more fallback models; check network |
| `Provider unavailable` | Provider endpoint unreachable | Check network; verify `baseUrl` in config; check provider status page |
| `Model not found` | Model ID doesn't exist or deprecated | Update model ID in config; check provider's current model list |
| `Invalid API key` | API key malformed or revoked | Regenerate key at provider dashboard; update in `~/.openclaw/credentials/` |
| `Insufficient credits` | Provider account has no remaining balance | Top up provider account |

---

## Tool Execution Error Codes

### Node Errors

| Code | Context | Meaning | Resolution |
|------|---------|---------|-----------|
| `NODE_BACKGROUND_UNAVAILABLE` | iOS/Android canvas, camera | App not in foreground | Bring app to foreground before triggering node commands |
| `CAMERA_PERMISSION_REQUIRED` | Android/iOS camera | OS camera permission not granted | Grant camera permission in device Settings → Apps → OpenClaw |
| `MICROPHONE_PERMISSION_REQUIRED` | Voice/talk mode | OS microphone permission not granted | Grant microphone permission in device Settings |
| `LOCATION_PERMISSION_REQUIRED` | Location node | Location permission denied | Grant location permission; note it's opt-in/disabled by default |
| `SMS_PERMISSION_REQUIRED` | Android SMS | SMS permission not granted | Grant SMS permission; check `sms.send` is configured |
| `NOTIFICATIONS_PERMISSION_REQUIRED` | Android notifications | Notification Listener not granted | Grant Notification Listener access in Android special app permissions |

### Exec / Shell Errors

| Code | Meaning | Resolution |
|------|---------|-----------|
| `SYSTEM_RUN_DENIED: approval required` | Command requires exec approval; approval pending | Use `openclaw approvals get` or approve in Control UI Exec Approvals panel |
| `SYSTEM_RUN_DENIED: allowlist miss` | Command not in exec allowlist | Review and update exec allowlist; or enable elevated access for trusted operators |
| `exec timeout` | Shell command exceeded `tools.exec.timeoutSec` | Increase `tools.exec.timeoutSec` in config; optimize the command |

### Browser Tool Errors

| Code / Message | Meaning | Resolution |
|---------------|---------|-----------|
| `browser tool unavailable` | Browser plugin not loaded | Add `"browser"` to `plugins.allow` in config |
| `browser not found` | Chromium binary missing | Verify Playwright install; check `browser.executablePath` config |
| `browser sandbox error` | Sandbox blocked browser launch | Check `sandbox.docker.binds` if running in Docker; may need `--privileged` |

---

## Channel-Specific Errors

| Error | Channel | Cause | Resolution |
|-------|---------|-------|-----------|
| `mention required` | Discord/Slack/Telegram groups | Group requires mention but message had none | Mention the bot (e.g., `@openclaw`) in group messages |
| `Forbidden` | Any channel | Bot lacks permissions in channel/guild | Review and add required bot permissions at channel/platform level |
| `TELEGRAM_FLOOD_WAIT` | Telegram | Telegram rate limit hit | Reduce message frequency; check `retry` config with backoff |
| `SLACK_SOCKET_LIMIT` | Slack | Exceeded 10 concurrent WebSocket connections per app | Reduce concurrent connections; use HTTP mode instead of Socket Mode |
| `QR code expired` | WhatsApp | WhatsApp Web session expired | Re-scan QR code via Control UI Channels panel |
| `WhatsApp session disconnected` | WhatsApp | Baileys connection lost | Restart WhatsApp channel; check if phone is online |

---

## Memory Errors

| Error | Cause | Resolution |
|-------|-------|-----------|
| `memory index not found` | Index not yet built | Run `openclaw memory index --force` |
| `embedding provider error` | Embedding API call failed | Check embedding provider API key; fall back to keyword search |
| `QMD timeout` | QMD sidecar not responding in time | Increase `memory.qmd.timeoutMs`; check QMD process is running; system falls back to builtin automatically |
| `memory search failed` | Backend error during search | Check backend status; rebuild index; switch backend if persistent |

---

## Gateway / Startup Errors

| Error | Cause | Resolution |
|-------|-------|-----------|
| `Unknown config key: <key>` | Config file has unrecognized field | Remove the unknown key; run `openclaw config validate` |
| `Config validation failed` | Config has invalid values | Run `openclaw config validate` for detailed errors |
| `Port 18789 already in use` | Another process is using the Gateway port | Kill existing process or change port via `gateway.port` |
| `Gateway refuses to start` | Invalid config (unknown keys cause fail-closed) | Run `openclaw config validate`; fix all errors before restarting |
| `Gateway token not configured` | No auth configured and fail-closed mode | Set `gateway.auth.token` or configure another auth method |

---

## Version-Specific Known Errors

| Version | Error | Cause | Fix |
|---------|-------|-------|-----|
| v2026.3.2 | Agent uses wrong tool profile | `tools.profile` reset to `"messaging"` | Set `tools.profile: "coding"` in config |
| v2026.4.2 | xAI provider config not found | Config moved to `plugins.entries.xai` | Move xAI config to `plugins.entries.xai` block |
| v2026.4.2 | Firecrawl not loading | Config moved to `plugins.entries.firecrawl` | Move Firecrawl config to `plugins.entries.firecrawl` block |

After any upgrade, run:
```bash
openclaw config validate
openclaw config get tools
```

---

## Diagnostic Commands

```bash
# General health check
openclaw doctor

# Gateway status
openclaw gateway status

# Follow live logs
openclaw logs --follow

# Filter logs for errors only
openclaw logs --level error

# Check channel connectivity
openclaw channels status --probe

# Check model availability
openclaw models status

# List pending devices
openclaw devices list

# Check cron job health
openclaw cron status

# Check node connectivity
openclaw nodes status

# Security audit (includes config validation)
openclaw security audit

# Validate config file
openclaw config validate

# Check specific config section
openclaw config get tools
openclaw config get agents.defaults.model
```

---

## Related Topics

- [common-errors.md](common-errors.md) — Most frequent errors by category
- [runtime-errors.md](runtime-errors.md) — Runtime and execution errors
- [connection-errors.md](connection-errors.md) — Network and channel connection errors
- [../09-faq/troubleshooting-faq.md](../09-faq/troubleshooting-faq.md) — Step-by-step troubleshooting scenarios
- [../02-error-fixes/debug-mode.md](debug-mode.md) — Enabling debug logging
