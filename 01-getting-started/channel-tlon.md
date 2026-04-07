# Tlon (Urbit) Channel

**Last Updated**: 2026-04-07 (Session 22)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/tlon.md (2026-04-07)

---

## Overview

The **Tlon** plugin integrates OpenClaw with [Urbit](https://urbit.org)'s decentralized messaging platform (Tlon). It ships as a **bundled plugin** in current OpenClaw releases — most installations include it by default.

**Supported features:**

| Feature | Supported |
|---------|-----------|
| Direct messages | Yes |
| Group channels with mention-gating | Yes |
| Thread replies | Yes |
| Markdown formatting | Yes |
| Image uploads | Yes |
| Reactions | No (not yet supported) |
| Polls | No (not yet supported) |

---

## Configuration

```json5
{
  channels: {
    tlon: {
      ship: "~sampel-palnet",      // Your bot's Urbit ship ID
      url: "http://localhost:8080", // Your ship's URL
      code: "lidlut-tabwed-...",   // Login code from Urbit (dojo: +code)
      owner: "~your-ship",         // Optional: ship that receives approval notifications
    },
  },
}
```

After configuring, restart the gateway:

```bash
openclaw gateway restart
```

---

## Access Control

### DM Allowlist

Restrict who can send direct messages to the bot:

```json5
{
  channels: {
    tlon: {
      dmPolicy: "allowlist",
      dmAllowlist: ["~sampel-palnet", "~zod"],
    },
  },
}
```

### Group Channel Authorization

For group channels, you can configure per-channel access rules. When `owner` is set, unauthorized users trigger an approval notification to the owner ship — enabling an approval workflow.

---

## Private Network Hosts

By default, SSRF protections block connections to private network addresses. If your Urbit ship is hosted on localhost or an internal network:

```json5
{
  channels: {
    tlon: {
      allowPrivateNetwork: true,  // Required for localhost ships
      url: "http://localhost:8080",
    },
  },
}
```

> **Security note**: Only enable `allowPrivateNetwork` when you fully trust the ship URL. This bypasses SSRF protections.

---

## Plugin Status

Tlon ships as a **bundled plugin** in standard OpenClaw installs. To verify it's loaded:

```bash
openclaw status
```

If not present, install via:

```bash
openclaw plugins install @openclaw/plugin-tlon
```

---

## Troubleshooting

| Issue | Fix |
|-------|-----|
| Messages ignored | Check DM allowlist — sender may not be on it |
| Connection refused | Verify `url` is correct and ship is running |
| Auth failure | Rotate the login code in Urbit dojo (`+code`) and update config |
| Private ship unreachable | Set `allowPrivateNetwork: true` if ship is on localhost/LAN |
| Plugin not loading | Run `openclaw status` to check plugin state; try `openclaw plugins install @openclaw/plugin-tlon` |

---

## Related Topics

- [channel-configuration.md](channel-configuration.md) — Overview of all channel configuration
- [channel-nostr.md](channel-nostr.md) — Nostr decentralized messaging channel
