# WhatsApp Channel

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/whatsapp.md

---

## Overview

WhatsApp is the most-used OpenClaw channel globally. It connects via the **WhatsApp Web multi-device API** (no Business API required for personal use). OpenClaw supports DMs, group chats, voice note transcription, media sending, and broadcast groups.

> **Important:** Only one WhatsApp session should run per host. The WhatsApp Web session is owned by the gateway — running two gateways on the same host with the same number will cause session conflicts.

---

## Quick Setup

1. Start the onboarding wizard:

```bash
openclaw onboard
```

2. Select **WhatsApp** when prompted
3. Scan the QR code with your phone (WhatsApp → Linked Devices → Link a Device)
4. The session is saved to disk — future starts reconnect automatically

After onboarding, add your number to `allowFrom`:

```json5
{
  channels: {
    whatsapp: {
      allowFrom: ["+15555550123"],   // E.164 format
    },
  },
}
```

---

## Minimal Config

```json5
{
  channels: {
    whatsapp: {
      allowFrom: ["+15555550123"],
    },
  },
}
```

This is the minimum required config. `dmPolicy` defaults to `"pairing"`.

---

## Full Config Example

```json5
{
  channels: {
    whatsapp: {
      dmPolicy: "pairing",
      allowFrom: ["+15555550123"],
      groupPolicy: "allowlist",
      groupAllowFrom: ["+15555550123"],
      groups: {
        "*": { requireMention: true },
      },
    },
  },
}
```

---

## Pairing

WhatsApp uses the standard OpenClaw pairing system, but the trigger command is `!pair` (not `/pair`) since WhatsApp doesn't support slash commands:

1. Message the bot: `!pair`
2. The gateway returns a pairing code
3. Accept via `openclaw pair accept <code>` or the Control UI

---

## Group Chat

### Allow specific groups

```json5
{
  channels: {
    whatsapp: {
      groupPolicy: "allowlist",
      groups: {
        "120363000000000000@g.us": {
          allow: true,
          requireMention: true,
        },
      },
    },
  },
}
```

> WhatsApp group IDs end in `@g.us`. To find one, check the gateway logs when a message arrives from a group.

### Mention patterns in groups

When `requireMention: true`, the bot only activates when the message includes `@botname` or the configured `mentionPatterns`:

```json5
{
  routing: {
    groupChat: {
      mentionPatterns: ["@openclaw", "clawd"],
    },
  },
}
```

---

## Broadcast Groups

WhatsApp supports parallel broadcast — route the same incoming message to multiple agents. See [Broadcast Groups](broadcast-groups.md) for the full guide.

---

## Voice Notes

WhatsApp voice notes are automatically transcribed. Configure the audio provider:

```json5
{
  agents: {
    defaults: {
      audio: {
        provider: "openai",
        model: "whisper-1",
      },
    },
  },
}
```

See [Audio / Voice Notes](audio-voice-notes.md) for all provider options.

---

## Media Handling

OpenClaw can send and receive:
- **Images** — sent as photos; received and described by the model
- **Documents** — PDFs, files
- **Voice notes** — sent as audio; received and transcribed
- **Location** — received as coordinates

Outbound media uses the `message` tool automatically — no extra config needed.

---

## Session Persistence

The WhatsApp Web session is stored in the gateway's data directory (`~/.openclaw/data/whatsapp/`). It persists across gateway restarts. If the session expires (e.g., phone unlinks the device), you must re-run `openclaw onboard` and re-scan the QR code.

---

## Backup and Migration

When migrating to a new machine, copy the WhatsApp session data:

```bash
# On old machine
cp -r ~/.openclaw/data/whatsapp/ /backup/

# On new machine
cp -r /backup/whatsapp/ ~/.openclaw/data/
```

See [Migration and Backup](migration-and-backup.md) for the full migration guide.

---

## Multi-Number Setup

Run two WhatsApp numbers requires two gateways with separate profiles:

```bash
# Profile 1 (default)
openclaw gateway run

# Profile 2 (separate port + data dir)
openclaw gateway run --profile work --port 18790
```

See [Multiple Gateways](../03-optimal-setups/multiple-gateways.md) for full isolation setup.

---

## Security Notes

- Always use `dmPolicy: "pairing"` — **never** `"open"` on WhatsApp
- Keep `groupPolicy: "allowlist"` unless you intend a public-facing bot
- WhatsApp uses end-to-end encryption — messages are decrypted locally by OpenClaw; the AI model receives plaintext. Treat your gateway host accordingly.

---

## Text Chunking

WhatsApp has a 4096-character message limit. OpenClaw auto-chunks long replies:

```json5
{
  channels: {
    whatsapp: {
      textChunkLimit: 4000,    // leave headroom (default)
      chunkMode: "length",     // "length" | "newline"
    },
  },
}
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| QR code scan fails | Ensure you're on WhatsApp for a personal account (not Business API) and using the latest app version |
| Session expired on restart | Re-run `openclaw onboard` and re-scan |
| Bot not responding | Verify sender is in `allowFrom` and gateway is running |
| Group messages dropped | Add group ID to `groups` config with `allow: true` |
| `!pair` not triggering pairing | Check that `dmPolicy` is not `"open"` (pairing requires pairing mode or allowlist) |
| Two gateway instances fighting | Only one gateway per WhatsApp number — use profiles to separate |

---

## Related Documents

- [Channel Configuration](channel-configuration.md)
- [Broadcast Groups](broadcast-groups.md)
- [Audio / Voice Notes](audio-voice-notes.md)
- [Access Control](../04-security/access-control.md)
- [Migration and Backup](migration-and-backup.md)
- [Multiple Gateways](../03-optimal-setups/multiple-gateways.md)
