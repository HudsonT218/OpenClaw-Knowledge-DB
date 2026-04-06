# Connection Errors

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting
- https://docs.openclaw.ai/channels/pairing
- https://docs.openclaw.ai/help/faq

## Overview

Errors related to channel connectivity, dashboard access, device pairing, and network issues.

---

## Error: No Replies from Bot

**Symptom**: Messages sent to the bot produce no response.

**Cause**: Multiple possible — pairing pending, allowlist mismatch, mention gating, channel misconfigured.

**Diagnosis**:
```bash
openclaw status
openclaw channels status --probe
openclaw pairing list --channel <channel> [--account <id>]
openclaw config get channels
openclaw logs --follow
```

**Common log signatures**:
| Log Message | Meaning |
|-------------|---------|
| `drop guild message (mention required)` | Group message ignored until bot is mentioned |
| `pairing request` | Sender needs owner approval |
| `blocked` / `allowlist` | Sender/channel filtered by policy |

**Fix — Pairing Pending**:
```bash
openclaw pairing list telegram   # or whatsapp, discord, etc.
openclaw pairing approve telegram <CODE>
```

**Fix — Mention Required in Groups**:
Either mention the bot (`@botname`) or disable `requireMention`:
```json5
{
  channels: {
    discord: {
      requireMention: false,
    },
  },
}
```

---

## Error: Dashboard / Control UI Won't Connect

**Symptom**: Browser shows blank page or "cannot connect" when opening http://127.0.0.1:18789.

**Diagnosis**:
```bash
openclaw gateway status
openclaw status
openclaw logs --follow
openclaw doctor
openclaw gateway status --json
```

**Common signatures and fixes**:

| Error Signature | Cause | Fix |
|----------------|-------|-----|
| `device identity required` | Non-secure context or missing device auth | Use localhost; or configure HTTPS |
| `origin not allowed` | Browser Origin not in `gateway.controlUi.allowedOrigins` | Add origin to allowlist in config |
| `device nonce required` / `device nonce mismatch` | Client not completing challenge-based device auth | Use the Control UI's standard connect flow |
| `device signature invalid` / `device signature expired` | Stale timestamp in signed payload | Refresh the page and reconnect |
| `AUTH_TOKEN_MISMATCH` with `canRetryWithDeviceToken=true` | Auth token mismatch | Client can retry with cached device token |
| `too many failed authentication attempts (retry later)` | Too many bad attempts from same browser Origin | Wait for lockout to expire (per-Origin bucket) |

---

## Error: Channel Connected but Messages Not Flowing

**Symptom**: Channel shows as connected in `openclaw channels status` but messages don't get processed.

**Diagnosis**:
```bash
openclaw channels status --probe
openclaw logs --follow
```

**Common causes**:
1. Bot token expired or revoked — re-configure the channel
2. Webhook URL changed (for webhook-based channels) — update the webhook
3. Group allowlist mismatch — check `channels.<provider>.groupAllowFrom`
4. DM policy set to `disabled` — change to `pairing` or `open`

---

## Error: Node Device Pairing Fails

**Symptom**: iOS/Android/macOS node device can't connect to the Gateway.

**Diagnosis**:
```bash
openclaw pairing list
openclaw gateway status
```

**Fix — Pairing via Telegram (Recommended for iOS)**:
1. In Telegram, message your bot: `/pair`
2. Bot replies with a setup code
3. On phone: OpenClaw app → Settings → Gateway → Paste setup code
4. Back in Telegram: `/pair pending` to review, then approve

**Fix — Manual Pairing**:
```bash
openclaw pairing list           # see pending device requests
openclaw pairing approve <id>   # approve a device by ID
```

---

## Error: Browser Tool Fails

**Symptom**: Agent can't use the browser tool; errors in logs.

**Diagnosis**:
```bash
openclaw logs --follow
# Look for Chromium/Playwright errors
```

**Common causes**:
- Chromium not installed or not in PATH
- Sandbox permissions issue on Linux

**Fix**:
```bash
# Install Playwright browsers
npx playwright install chromium

# On Linux, may need:
npx playwright install-deps chromium
```

---

## Error: Remote Gateway / VPS Connection Issues

**Symptom**: CLI can't reach a Gateway running on a remote server.

**Fix**:
```bash
# Point CLI to remote gateway
export OPENCLAW_GATEWAY_URL="http://your-server:18789"
openclaw status

# Or in config
openclaw config set gateway.remoteUrl "http://your-server:18789"
```

Ensure port 18789 is open in your firewall, or use a reverse proxy with HTTPS.

---

## Pairing Code Reference

- Pairing codes are 8 characters, uppercase, no ambiguous chars (`0O1I`)
- Codes **expire after 1 hour**
- Pending DM pairing requests capped at **3 per channel** by default
- Additional requests are ignored until one expires or is approved

**Supported channels for pairing**:
`bluebubbles`, `discord`, `feishu`, `googlechat`, `imessage`, `irc`, `line`, `matrix`, `mattermost`, `msteams`, `nextcloud-talk`, `nostr`, `openclaw-weixin`, `signal`, `slack`, `synology-chat`, `telegram`, `twitch`, `whatsapp`, `zalo`, `zalouser`

---

## Related Topics
- [common-errors.md](common-errors.md) — Quick reference
- [runtime-errors.md](runtime-errors.md) — Gateway runtime errors
- [../04-security/access-control.md](../04-security/access-control.md) — Pairing and allowlist details
- [../04-security/network-security.md](../04-security/network-security.md) — Network hardening
