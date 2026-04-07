# Nostr Channel

**Last Updated**: 2026-04-07 (Session 18 — full Nostr channel doc: keypair setup, relays, NIP support, access control, profile metadata)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/nostr.md (2026-04-07)

---

## Overview

Nostr is a decentralized social networking protocol. The OpenClaw Nostr channel enables encrypted direct messages (DMs) via NIP-04. It ships as a **bundled plugin** (disabled by default until configured).

**Supported:** Encrypted DMs (NIP-04), NIP-01 profile metadata.
**Not supported:** Group chats, media attachments.
**Planned:** NIP-17 gift-wrapped DMs, NIP-44 versioned encryption.

---

## Bundled Plugin

Current OpenClaw releases ship Nostr as a bundled plugin — no separate install needed.

For older or custom installs:

```bash
openclaw plugins install @openclaw/nostr
```

Local checkout (dev workflows):

```bash
openclaw plugins install --link <path-to-local-nostr-plugin>
```

Restart the gateway after installing or enabling plugins.

---

## Quick Setup

1. Generate a Nostr keypair (if needed):
   ```bash
   # Using nak
   nak key generate
   ```

2. Add to config:
   ```json5
   {
     channels: {
       nostr: {
         privateKey: "${NOSTR_PRIVATE_KEY}",
       },
     },
   }
   ```

3. Export the key:
   ```bash
   export NOSTR_PRIVATE_KEY="nsec1..."
   ```

4. Restart the gateway.

### Non-interactive setup (CLI)

```bash
openclaw channels add --channel nostr --private-key "$NOSTR_PRIVATE_KEY"
openclaw channels add --channel nostr --private-key "$NOSTR_PRIVATE_KEY" --relay-urls "wss://relay.damus.io,wss://relay.primal.net"
```

Use `--use-env` to keep `NOSTR_PRIVATE_KEY` in the environment instead of writing the key to config.

---

## Key Formats

| Format | Used For |
|--------|----------|
| `nsec...` | Private key (Bech32 encoded) |
| 64-char hex | Private key (raw hex) |
| `npub...` | Public key in `allowFrom` |
| hex pubkey | Public key in `allowFrom` |

---

## Relays

Default relays: `relay.damus.io` and `nos.lol`.

```json5
{
  channels: {
    nostr: {
      privateKey: "${NOSTR_PRIVATE_KEY}",
      relays: ["wss://relay.damus.io", "wss://relay.primal.net", "wss://nostr.wine"],
    },
  },
}
```

**Tips:**
- Use 2–3 relays for redundancy.
- Avoid too many relays (latency, duplication; messages are deduplicated by event ID).
- Paid relays can improve reliability.
- Local relays work for testing: `ws://localhost:7777`.

---

## Profile Metadata (NIP-01)

Profile data is published as a NIP-01 `kind:0` event. Manage from the Control UI (Channels → Nostr → Profile) or set directly in config:

```json5
{
  channels: {
    nostr: {
      privateKey: "${NOSTR_PRIVATE_KEY}",
      profile: {
        name: "openclaw",
        displayName: "OpenClaw",
        about: "Personal assistant DM bot",
        picture: "https://example.com/avatar.png",
        banner: "https://example.com/banner.png",
        website: "https://example.com",
        nip05: "openclaw@example.com",
        lud16: "openclaw@example.com",
      },
    },
  },
}
```

**Notes:**
- Profile URLs must use `https://`.
- Importing from relays merges fields and preserves local overrides.

---

## Access Control

### DM Policies

| Policy | Behavior |
|--------|----------|
| `pairing` (default) | Unknown senders get a pairing code; messages ignored until approved |
| `allowlist` | Only pubkeys in `allowFrom` can DM |
| `open` | Public inbound DMs (requires `allowFrom: ["*"]`) |
| `disabled` | Ignore all inbound DMs |

**Enforcement notes:**
- Inbound event signatures are verified before sender policy and NIP-04 decryption — forged events are rejected early.
- Pairing replies are sent without processing the original DM body.
- Inbound DMs are rate-limited and oversized payloads are dropped before decryption.

### Allowlist Example

```json5
{
  channels: {
    nostr: {
      privateKey: "${NOSTR_PRIVATE_KEY}",
      dmPolicy: "allowlist",
      allowFrom: ["npub1abc...", "npub1xyz..."],
    },
  },
}
```

---

## Protocol Support

| NIP | Status | Description |
|-----|--------|-------------|
| NIP-01 | Supported | Basic event format + profile metadata |
| NIP-04 | Supported | Encrypted DMs (`kind:4`) |
| NIP-17 | Planned | Gift-wrapped DMs |
| NIP-44 | Planned | Versioned encryption |

---

## Testing

### Local Relay (strfry)

```bash
docker run -p 7777:7777 ghcr.io/hoytech/strfry
```

```json5
{
  channels: {
    nostr: {
      privateKey: "${NOSTR_PRIVATE_KEY}",
      relays: ["ws://localhost:7777"],
    },
  },
}
```

### Manual Test

1. Note the bot pubkey (npub) from logs.
2. Open a Nostr client (Damus, Amethyst, etc.).
3. DM the bot pubkey.
4. Verify the response.

---

## Troubleshooting

| Symptom | Check |
|---------|-------|
| Not receiving messages | Verify private key is valid; relay URLs are reachable (`wss://` required); `enabled` is not `false` |
| Not sending responses | Check relay accepts writes; verify outbound connectivity; watch for relay rate limits |
| Duplicate responses | Expected with multiple relays — messages deduplicated by event ID, only first delivery triggers response |

```bash
openclaw logs --follow
openclaw channels status --probe
```

---

## Security

- **Never commit private keys** — use environment variables.
- Use `allowlist` policy for production bots.
- Signatures are verified before sender policy, and sender policy is enforced before decrypt, so forged events are rejected early and unknown senders cannot force full crypto work.

---

## Current Limitations (MVP)

- Direct messages only (no group chats).
- No media attachments.
- NIP-04 only (NIP-17 gift-wrap planned).

---

## Configuration Reference

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `channels.nostr.enabled` | boolean | `true` | Enable/disable channel |
| `channels.nostr.privateKey` | string | required | Private key in `nsec` or hex format |
| `channels.nostr.relays` | string[] | `['wss://relay.damus.io', 'wss://nos.lol']` | Relay URLs (WebSocket) |
| `channels.nostr.dmPolicy` | string | `pairing` | DM access policy |
| `channels.nostr.allowFrom` | string[] | `[]` | Allowed sender pubkeys (`npub` or hex) |
| `channels.nostr.name` | string | — | Display name |
| `channels.nostr.profile` | object | — | NIP-01 profile metadata |

---

## Related

- [channel-configuration.md](channel-configuration.md) — all channels overview
- [gateway-pairing.md](../03-optimal-setups/gateway-pairing.md) — DM authentication and pairing flow
- [access-control.md](../04-security/access-control.md) — access model and hardening
