# Nextcloud Talk Channel

**Last Updated**: 2026-04-07 (Session 18 — webhook bot setup, room config, access control, capabilities, config reference)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/nextcloud-talk.md (2026-04-07)

---

## Overview

Nextcloud Talk connects to OpenClaw as a **webhook bot**. Direct messages, rooms, reactions, and markdown formatting are supported. Ships as a **bundled plugin** in current releases.

**Supported:** Direct messages, rooms, reactions, markdown.
**Not supported:** Media uploads (sent as URLs instead), threads, native commands.

> **Important:** Bots cannot initiate DMs. The user must message the bot first.

---

## Bundled Plugin

Current packaged builds include the Nextcloud Talk plugin. For older or custom installs:

```bash
openclaw plugins install @openclaw/nextcloud-talk
# or from a local git checkout:
openclaw plugins install ./path/to/local/nextcloud-talk-plugin
```

---

## Quick Setup

1. Ensure the Nextcloud Talk plugin is available.

2. On your Nextcloud server, create a bot:
   ```bash
   ./occ talk:bot:install "OpenClaw" "<shared-secret>" "<webhook-url>" --feature reaction
   ```

3. Enable the bot in the target room's settings.

4. Configure OpenClaw (minimal config):
   ```json5
   {
     channels: {
       "nextcloud-talk": {
         enabled: true,
         baseUrl: "https://cloud.example.com",
         botSecret: "shared-secret",
         dmPolicy: "pairing",
       },
     },
   }
   ```
   Or via env (default account only):
   ```bash
   export NEXTCLOUD_TALK_BOT_SECRET="shared-secret"
   ```

5. Restart the gateway.

---

## Key Notes

- **Webhook URL** must be reachable by the Nextcloud server. Set `webhookPublicUrl` if behind a proxy.
- **Media:** uploads are not supported by the bot API — media is sent as URLs.
- **DM detection:** the webhook payload does not distinguish DMs vs rooms. Set `apiUser` + `apiPassword` to enable room-type lookups (otherwise DMs are treated as rooms).

---

## Access Control

### DMs

- Default: `dmPolicy = "pairing"`. Unknown senders get a pairing code; messages are ignored until approved.
- Approve via:
  ```bash
  openclaw pairing list nextcloud-talk
  openclaw pairing approve nextcloud-talk <CODE>
  ```
- `allowFrom` matches Nextcloud **user IDs only** (display names are ignored).
- Public DMs: `dmPolicy="open"` + `allowFrom=["*"]`.

### Rooms

- Default: `groupPolicy = "allowlist"` (mention-gated).
- Add rooms to the allowlist:
  ```json5
  {
    channels: {
      "nextcloud-talk": {
        rooms: {
          "room-token": { requireMention: true },
        },
      },
    },
  }
  ```
- To block all rooms: keep the allowlist empty or set `groupPolicy="disabled"`.

---

## Capabilities

| Feature | Status |
|---------|--------|
| Direct messages | Supported |
| Rooms | Supported |
| Threads | Not supported |
| Media uploads | Not supported (URL-only) |
| Reactions | Supported |
| Markdown | Supported |
| Native commands | Not supported |
| Streaming | Configurable (see `blockStreaming`) |

---

## Webhook Config Details

```json5
{
  channels: {
    "nextcloud-talk": {
      baseUrl: "https://cloud.example.com",
      botSecret: "shared-secret",
      webhookPort: 8788,           // default
      webhookHost: "0.0.0.0",      // default
      webhookPath: "/nextcloud-talk-webhook",  // default
      webhookPublicUrl: "https://gateway-host/nextcloud-talk-webhook",  // if behind proxy
    },
  },
}
```

---

## Chunking and Streaming

- Text is chunked to `textChunkLimit` chars (default: channel standard).
- `chunkMode`: `"length"` (default) or `"newline"` to split on blank lines before length chunking.
- `blockStreaming: true` to disable streaming for this channel.

---

## Configuration Reference

| Field | Description |
|-------|-------------|
| `channels.nextcloud-talk.enabled` | Enable/disable channel startup |
| `channels.nextcloud-talk.baseUrl` | Nextcloud instance URL |
| `channels.nextcloud-talk.botSecret` | Bot shared secret (from `occ talk:bot:install`) |
| `channels.nextcloud-talk.botSecretFile` | Regular-file secret path (symlinks rejected) |
| `channels.nextcloud-talk.apiUser` | API user for room-type lookups (DM detection) |
| `channels.nextcloud-talk.apiPassword` | API/app password for room lookups |
| `channels.nextcloud-talk.apiPasswordFile` | API password file path |
| `channels.nextcloud-talk.webhookPort` | Webhook listener port (default: `8788`) |
| `channels.nextcloud-talk.webhookHost` | Webhook host (default: `0.0.0.0`) |
| `channels.nextcloud-talk.webhookPath` | Webhook path (default: `/nextcloud-talk-webhook`) |
| `channels.nextcloud-talk.webhookPublicUrl` | Externally reachable webhook URL (for proxied setups) |
| `channels.nextcloud-talk.dmPolicy` | `pairing \| allowlist \| open \| disabled` |
| `channels.nextcloud-talk.allowFrom` | DM allowlist (Nextcloud user IDs); `open` requires `"*"` |
| `channels.nextcloud-talk.groupPolicy` | `allowlist \| open \| disabled` |
| `channels.nextcloud-talk.groupAllowFrom` | Group allowlist (user IDs) |
| `channels.nextcloud-talk.rooms` | Per-room settings and allowlist (keyed by room token) |
| `channels.nextcloud-talk.historyLimit` | Group history limit (0 disables) |
| `channels.nextcloud-talk.dmHistoryLimit` | DM history limit (0 disables) |
| `channels.nextcloud-talk.dms` | Per-DM overrides (e.g., `historyLimit`) |
| `channels.nextcloud-talk.textChunkLimit` | Outbound text chunk size (chars) |
| `channels.nextcloud-talk.chunkMode` | `length` (default) or `newline` |
| `channels.nextcloud-talk.blockStreaming` | Disable block streaming for this channel |
| `channels.nextcloud-talk.blockStreamingCoalesce` | Block streaming coalesce tuning |
| `channels.nextcloud-talk.mediaMaxMb` | Inbound media cap (MB) |

---

## Related

- [channel-configuration.md](channel-configuration.md) — all channels overview
- [gateway-pairing.md](../03-optimal-setups/gateway-pairing.md) — DM authentication and pairing flow
- [access-control.md](../04-security/access-control.md) — access model and hardening
