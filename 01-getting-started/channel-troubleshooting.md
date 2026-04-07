# Channel Troubleshooting

**Last Updated**: 2026-04-07 (Session 30)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/troubleshooting.md

## Overview

This guide covers troubleshooting common channel connection and message-delivery problems across all platforms.

---

## Recommended Diagnostic Sequence

Run these commands first before diving into platform-specific fixes:

```bash
openclaw status
openclaw gateway status
openclaw logs --follow
openclaw doctor
openclaw channels status --probe
```

`openclaw doctor` automatically detects common misconfiguration issues and suggests fixes. `--probe` in `channels status` actively tests connectivity to each platform.

---

## WhatsApp

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Agent ignores DMs from new users | Pairing policy active | Run `openclaw pairing approve whatsapp <CODE>` |
| Agent ignores group messages | Mention mode active | Use `@openclaw` or `/activation always` |
| Frequent disconnects / reconnect loops | Expired or revoked session credentials | Delete and regenerate WhatsApp session: `openclaw channels reset whatsapp` |
| QR code expired before scan | Slow connection | Rerun `openclaw channels connect whatsapp` |

---

## Telegram

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Bot fails to start | Too many registered commands (>100 BotFather commands) | Remove unused commands via BotFather |
| Bot ignores group messages | Privacy mode enabled | Disable via BotFather → Bot Settings → Group Privacy → Turn off |
| Network errors at startup | DNS/routing to Telegram API blocked | Check firewall; set `HTTPS_PROXY` or use a proxy config |
| Bot doesn't reply to groups | Group not in allowlist | Add the group chat ID to `channels.telegram.groups.allowFrom` |

---

## Discord

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Agent doesn't reply in servers | Missing MESSAGE_CONTENT intent | Enable in Discord Developer Portal → Bot → Privileged Gateway Intents |
| Ignores messages in channels | Mention gating | Either @-mention the bot or set `activation: "always"` |
| Can't DM the bot | DM pairing not approved | User needs to send DM and get pairing code approved |
| Bot offline in server | Gateway not running | Check `openclaw gateway status` and logs |

---

## Slack

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Socket connection fails at startup | Invalid bot token or missing scopes | Regenerate token in Slack App dashboard; verify `channels:read`, `chat:write`, `app_mentions:read` scopes |
| Bot ignores specific channels | Channel not in policy allowlist | Add channel ID to `channels.slack.allowFrom` |
| Replies go to wrong workspace | Multiple workspace tokens | Verify `SLACK_BOT_TOKEN` matches the target workspace |

---

## iMessage / BlueBubbles

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Webhook not receiving messages | Incorrect webhook URL in BlueBubbles | Set webhook URL to `http://gateway-host:18789/channel/bluebubbles` |
| Permission denied errors | macOS privacy settings | Grant Full Disk Access to BlueBubbles server in System Settings |
| Messages delivered but no replies | Agent not connected | Check OpenClaw gateway is running: `openclaw gateway status` |

---

## Signal

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| signal-cli daemon not connecting | signal-cli not running or wrong path | Verify `signal-cli --config ~/.signal daemon` is active |
| Agent ignores group messages | Group not in allowlist | Add group ID to `channels.signal.groups.allowFrom` |
| Registration expired | Signal number needs re-verification | Re-register via `signal-cli register` |

---

## QQ Bot

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Auth failures | Expired appId/appSecret | Regenerate in QQ Developer Console |
| Voice messages not handled | STT provider not configured | Add a speech-to-text provider (e.g., Deepgram) |

---

## Matrix

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Cannot join room | Bot account not invited | Invite the bot's Matrix ID to the room |
| Messages not decrypted | E2EE key backup needed | Run key backup/restore via `openclaw channels configure matrix` |
| Room history missing after restore | Session lost | Restore from backup: `openclaw backup restore` |

---

## General Diagnostic Commands

```bash
# Channel-specific status
openclaw channels status

# Tail logs for a specific channel
openclaw logs --follow --filter telegram

# Force channel reconnect
openclaw channels reconnect <channel>

# Reset channel session (last resort)
openclaw channels reset <channel>

# Full system health check
openclaw doctor --fix
```

---

## Related

- [channel-configuration.md](channel-configuration.md) — Channel setup reference
- [channel-pairing.md](channel-pairing.md) — Pairing and approval system
- [gateway-troubleshooting.md](../03-optimal-setups/gateway-troubleshooting.md) — Gateway-level issues
- [02-error-fixes/connection-errors.md](../02-error-fixes/connection-errors.md) — Connection error catalog
