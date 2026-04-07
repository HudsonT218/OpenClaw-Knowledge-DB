# CLI: `openclaw qr` and `openclaw message`

**Last Updated**: 2026-04-07 (Session 33)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/qr.md (2026-04-07)
- https://docs.openclaw.ai/cli/message.md (2026-04-07)

---

## `openclaw qr` — Generate Mobile Pairing Codes

The `qr` command generates QR codes and setup codes from your current Gateway configuration for pairing mobile and companion apps.

### Basic Usage

```bash
openclaw qr                          # Render ASCII QR code in terminal
openclaw qr --setup-code-only        # Print only the setup code (no QR)
openclaw qr --json                   # Structured JSON output
openclaw qr --remote                 # Use gateway.remote.url for payload
openclaw qr --url wss://gw.example/ws  # Override gateway URL in payload
```

### Flags

| Flag | Description |
|------|-------------|
| `--remote` | Uses `gateway.remote.url`; falls back to Tailscale serve/funnel modes |
| `--url <url>` | Replaces the gateway URL in the QR payload |
| `--public-url <url>` | Replaces the public URL in the payload |
| `--token <token>` | Override auth credentials (mutually exclusive with `--password`) |
| `--password <password>` | Override auth credentials (mutually exclusive with `--token`) |
| `--setup-code-only` | Output only the setup code string |
| `--no-ascii` | Disable ASCII QR rendering |
| `--json` | Return structured JSON output |

### JSON Output Fields

```json
{
  "setupCode": "ABCD-1234",
  "gatewayUrl": "wss://...",
  "auth": { "type": "token", ... },
  "urlSource": "config | remote | tailscale"
}
```

### Security: Bootstrap Tokens

The QR code setup code embeds a **short-lived `bootstrapToken`** — not the gateway's shared credentials. Bootstrap tokens carry role-specific scopes; operator tokens are restricted to the bootstrap allowlist covering:
- `approvals` (read + write)
- `secrets` (read)
- `writing`

**URL requirements**: `wss://` URLs are required for Tailscale/public connections. Unencrypted `ws://` is only acceptable on private local networks.

### Device Approval Flow

After a device scans the QR code, it must be approved:

```bash
openclaw devices list
openclaw devices approve <requestId>
openclaw devices reject <requestId>
```

---

## `openclaw message` — Send Messages and Actions

The `message` command sends messages, media, and performs channel-specific actions across supported platforms.

### Supported Channels

Discord, Slack, Telegram, WhatsApp, Signal, Matrix, Microsoft Teams, Google Chat, Mattermost, iMessage.

### Command Structure

```bash
openclaw message <subcommand> [flags]
```

The `--channel` flag specifies the target platform. When only one channel is configured, it becomes the default.

### Core Subcommands

**Send & Media:**
```bash
openclaw message send --channel telegram --target @username --message "Hello"
openclaw message send --channel discord --target 123456 --media ./image.png
openclaw message send --channel telegram --target -100123 --poll --options "Yes,No,Maybe"
```

**Reactions & Edits:**
```bash
openclaw message react --channel slack --target C012345 --message-id ... --emoji 👍
openclaw message edit  --channel telegram --target 123 --message-id ... --message "Updated"
openclaw message delete --channel discord --target 456 --message-id ...
openclaw message pin   --channel slack --target C012345 --message-id ...
```

**Read History:**
```bash
openclaw message history --channel matrix --target !room:server.org --limit 20
```

**Discord-Specific Actions:**
```bash
openclaw message thread create --channel discord --target 123 --name "Discussion"
openclaw message emoji upload   --channel discord --guild 456 --name "coolface" --media ./emoji.png
openclaw message role add       --channel discord --guild 456 --user 789 --role 101
openclaw message moderate ban   --channel discord --guild 456 --user 789
```

### Common Flags

| Flag | Description |
|------|-------------|
| `--channel <name>` | Target platform (required when multiple channels configured) |
| `--target <id>` | Destination: channel ID, user ID, phone number, etc. |
| `--message <text>` | Message content |
| `--media <path/url>` | File attachment |
| `--dry-run` | Preview action without sending |
| `--json` | Structured output |
| `--account <id>` | Select specific account (multi-account setups) |

### Target Format by Platform

| Channel | Target Format |
|---------|--------------|
| Discord | Channel ID or user ID (numeric) |
| Slack | Channel identifier (e.g., `C012345`) or user ID |
| Telegram | Chat ID (numeric) or `@username` |
| Signal | Phone number (`+1555...`) or group identifier |
| WhatsApp | Phone number with country code |
| Matrix | Room ID (`!room:server.org`) |
| MS Teams | Channel or user identifier |
| iMessage | Phone number or Apple ID email |

### Broadcast to Multiple Targets

```bash
openclaw message send \
  --channel telegram --target 111 \
  --channel discord  --target 222 \
  --message "Broadcast announcement"
```

### Platform Polls

```bash
# Telegram poll with time limit
openclaw message send --channel telegram --target -100123 \
  --poll --options "Option A,Option B,Option C" --open-period 3600

# Teams Adaptive Card
openclaw message send --channel msteams --target channel-id \
  --card '{"type":"AdaptiveCard",...}'
```

---

## Related

- [Channels Configuration](../01-getting-started/channel-configuration.md)
- [CLI: Setup & Misc](cli-setup-misc.md)
- [CLI: Agents](cli-agents.md)
- [Channel Pairing](../01-getting-started/channel-pairing.md)
