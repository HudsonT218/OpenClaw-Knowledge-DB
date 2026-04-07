# Signal Channel

**Last Updated**: 2026-04-07 (Session 18 — full Signal channel doc: signal-cli setup, two paths, access control, reactions, delivery targets)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/channels/signal.md (2026-04-07)

---

## Overview

Signal connects to OpenClaw via `signal-cli` over HTTP JSON-RPC + SSE. It is an **external CLI integration** — the gateway does not embed libsignal; it speaks to a `signal-cli` daemon you run on the same host.

**Supported:** Direct messages, group chats, media attachments, typing indicators, read receipts, reactions.
**Not supported:** Native mention syntax (Signal has none).

---

## Prerequisites

- OpenClaw installed on your server (Linux tested on Ubuntu 24).
- `signal-cli` available on the host where the gateway runs.
- A phone number that can receive one verification SMS (for SMS registration path), **or** access to link an existing Signal account via QR.
- Browser access for Signal captcha (`signalcaptchas.org`) during registration.

---

## Quick Setup (Beginner)

1. Use a **separate Signal number** for the bot (recommended — using your personal number risks de-authenticating the main Signal app).
2. Install `signal-cli` (Java required for the JVM build; native builds available).
3. Choose one setup path:
   - **Path A (QR link):** `signal-cli link -n "OpenClaw"` and scan with Signal.
   - **Path B (SMS register):** Register a dedicated number with captcha + SMS verification.
4. Configure OpenClaw and restart the gateway.
5. Send a first DM and approve pairing: `openclaw pairing approve signal <CODE>`.

---

## Minimal Config

```json5
{
  channels: {
    signal: {
      enabled: true,
      account: "+15551234567",
      cliPath: "signal-cli",
      dmPolicy: "pairing",
      allowFrom: ["+15557654321"],
    },
  },
}
```

| Field | Description |
|-------|-------------|
| `account` | Bot phone number in E.164 format (`+15551234567`) |
| `cliPath` | Path to `signal-cli` (`signal-cli` if on `PATH`) |
| `dmPolicy` | DM access policy (`pairing` recommended) |
| `allowFrom` | Phone numbers or `uuid:<id>` values allowed to DM |

---

## Setup Path A: Link Existing Signal Account (QR)

1. Install `signal-cli` (JVM or native build).
2. Link a bot account:
   ```bash
   signal-cli link -n "OpenClaw"
   ```
   Then scan the QR in Signal on your phone.
3. Configure OpenClaw and start the gateway.

Multi-account support: use `channels.signal.accounts` with per-account config and optional `name`.

---

## Setup Path B: Register Dedicated Bot Number (SMS, Linux)

Use this path when you want a dedicated bot number instead of linking an existing Signal app account.

### Install signal-cli

```bash
VERSION=$(curl -Ls -o /dev/null -w %{url_effective} https://github.com/AsamK/signal-cli/releases/latest | sed -e 's/^.*\/v//')
curl -L -O "https://github.com/AsamK/signal-cli/releases/download/v${VERSION}/signal-cli-${VERSION}-Linux-native.tar.gz"
sudo tar xf "signal-cli-${VERSION}-Linux-native.tar.gz" -C /opt
sudo ln -sf /opt/signal-cli /usr/local/bin/
signal-cli --version
```

> For the JVM build (`signal-cli-${VERSION}.tar.gz`), install JRE 25+ first. Keep `signal-cli` updated — old releases can break as Signal server APIs change.

### Register the number

```bash
signal-cli -a +<BOT_PHONE_NUMBER> register
```

If captcha is required:

1. Open `https://signalcaptchas.org/registration/generate.html`.
2. Complete captcha, copy the `signalcaptcha://...` link target from "Open Signal".
3. Run from the same external IP as the browser session when possible.
4. Run registration immediately (captcha tokens expire quickly):

```bash
signal-cli -a +<BOT_PHONE_NUMBER> register --captcha '<SIGNALCAPTCHA_URL>'
signal-cli -a +<BOT_PHONE_NUMBER> verify <VERIFICATION_CODE>
```

### Start the gateway and pair

```bash
# If running as a user systemd service:
systemctl --user restart openclaw-gateway.service

# Verify:
openclaw doctor
openclaw channels status --probe
```

Then send a DM and approve:
```bash
openclaw pairing approve signal <PAIRING_CODE>
```

> **Warning:** Registering a phone number with `signal-cli` can de-authenticate the main Signal app session for that number. Prefer a dedicated bot number, or use QR link mode to keep your existing phone app setup.

**Upstream references:**
- `signal-cli` README: https://github.com/AsamK/signal-cli
- Captcha flow: https://github.com/AsamK/signal-cli/wiki/Registration-with-captcha
- Linking flow: https://github.com/AsamK/signal-cli/wiki/Linking-other-devices-(Provisioning)

---

## External Daemon Mode (httpUrl)

If you want to manage `signal-cli` yourself (slow JVM cold starts, container init, shared CPUs), run the daemon separately and point OpenClaw at it:

```json5
{
  channels: {
    signal: {
      httpUrl: "http://127.0.0.1:8080",
      autoStart: false,
    },
  },
}
```

This skips auto-spawn and the startup wait inside OpenClaw. For slow starts when auto-spawning, set `channels.signal.startupTimeoutMs`.

---

## Access Control

### DMs

- Default: `dmPolicy = "pairing"`. Unknown senders receive a pairing code; messages are ignored until approved (codes expire after 1 hour).
- Approve via:
  ```bash
  openclaw pairing list signal
  openclaw pairing approve signal <CODE>
  ```
- UUID-only senders (from `sourceUuid`) are stored as `uuid:<id>` in `channels.signal.allowFrom`.

### Groups

- `channels.signal.groupPolicy = open | allowlist | disabled`
- `channels.signal.groupAllowFrom` controls who can trigger in groups when `allowlist` is set.
- `channels.signal.groups["<group-id>" | "*"]` can override per-group behavior with `requireMention`, `tools`, and `toolsBySender`.
- Use `channels.signal.accounts.<id>.groups` for per-account overrides in multi-account setups.
- Runtime note: if `channels.signal` is completely missing, runtime falls back to `groupPolicy="allowlist"` for safety.

---

## Config Writes

By default, Signal is allowed to write config updates triggered by `/config set|unset` (requires `commands.config: true`). Disable:

```json5
{
  channels: { signal: { configWrites: false } },
}
```

---

## Media + Limits

- Outbound text chunked to `channels.signal.textChunkLimit` (default 4000).
- Optional newline chunking: `channels.signal.chunkMode="newline"` splits on blank lines before length chunking.
- Attachments supported (base64 fetched from `signal-cli`).
- Default media cap: `channels.signal.mediaMaxMb` (default 8).
- Use `channels.signal.ignoreAttachments` to skip downloading media.
- Group history context uses `channels.signal.historyLimit` (default 50; `0` disables).

---

## Typing Indicators + Read Receipts

- **Typing indicators**: OpenClaw sends typing signals via `signal-cli sendTyping` and refreshes them while a reply is running.
- **Read receipts**: when `channels.signal.sendReadReceipts` is `true`, OpenClaw forwards read receipts for allowed DMs. Signal-cli does not expose read receipts for groups.

---

## Reactions (Message Tool)

Use `message action=react` with `channel=signal`. Targets: sender E.164 or UUID (`uuid:<id>` from pairing output; bare UUID also works). `messageId` is the Signal timestamp for the message being reacted to.

```
message action=react channel=signal target=uuid:123e4567-e89b-12d3-a456-426614174000 messageId=1737630212345 emoji=🔥
message action=react channel=signal target=+15551234567 messageId=1737630212345 emoji=🔥 remove=true
message action=react channel=signal target=signal:group:<groupId> targetAuthor=uuid:<sender-uuid> messageId=1737630212345 emoji=✅
```

Config:
- `channels.signal.reactionLevel`: `off | ack | minimal | extensive`
- `off`/`ack` disables agent reactions; `minimal`/`extensive` enables them.
- Per-account overrides: `channels.signal.accounts.<id>.reactionLevel`

---

## Delivery Targets (CLI/Cron)

| Target | Format |
|--------|--------|
| DM by phone | `signal:+15551234567` (or plain E.164) |
| DM by UUID | `uuid:<id>` (or bare UUID) |
| Group | `signal:group:<groupId>` |
| Username | `username:<name>` (if supported by account) |

---

## Troubleshooting

Run the standard ladder first:

```bash
openclaw status
openclaw gateway status
openclaw logs --follow
openclaw doctor
openclaw channels status --probe
```

Check DM pairing state:

```bash
openclaw pairing list signal
```

Extra checks:

```bash
pgrep -af signal-cli
grep -i "signal" "/tmp/openclaw/openclaw-$(date +%Y-%m-%d).log" | tail -20
```

| Symptom | Likely Cause |
|---------|-------------|
| Daemon reachable but no replies | Verify `account`/`httpUrl` settings and receive mode |
| DMs ignored | Sender is pending pairing approval |
| Group messages ignored | Group sender/mention gating blocks delivery |
| Config validation errors | Run `openclaw doctor --fix` |
| Signal missing from diagnostics | Confirm `channels.signal.enabled: true` |

---

## Security Notes

- `signal-cli` stores account keys locally (typically `~/.local/share/signal-cli/data/`).
- Back up Signal account state before server migration or rebuild.
- Keep `dmPolicy: "pairing"` unless you explicitly want broader DM access.
- SMS verification is only needed for registration or recovery flows; losing control of the number can complicate re-registration.

---

## Configuration Reference

| Field | Description |
|-------|-------------|
| `channels.signal.enabled` | Enable/disable channel startup |
| `channels.signal.account` | E.164 for the bot account |
| `channels.signal.cliPath` | Path to `signal-cli` |
| `channels.signal.httpUrl` | Full daemon URL (overrides host/port) |
| `channels.signal.httpHost` | Daemon bind host (default `127.0.0.1`) |
| `channels.signal.httpPort` | Daemon bind port (default `8080`) |
| `channels.signal.autoStart` | Auto-spawn daemon (default `true` if `httpUrl` unset) |
| `channels.signal.startupTimeoutMs` | Startup wait timeout in ms (cap 120000) |
| `channels.signal.receiveMode` | `on-start \| manual` |
| `channels.signal.ignoreAttachments` | Skip attachment downloads |
| `channels.signal.ignoreStories` | Ignore stories from the daemon |
| `channels.signal.sendReadReceipts` | Forward read receipts for allowed DMs |
| `channels.signal.dmPolicy` | `pairing \| allowlist \| open \| disabled` (default: `pairing`) |
| `channels.signal.allowFrom` | DM allowlist (E.164 or `uuid:<id>`); `open` requires `"*"` |
| `channels.signal.groupPolicy` | `open \| allowlist \| disabled` (default: `allowlist`) |
| `channels.signal.groupAllowFrom` | Group sender allowlist |
| `channels.signal.groups` | Per-group overrides (key by Signal group id or `"*"`); fields: `requireMention`, `tools`, `toolsBySender` |
| `channels.signal.historyLimit` | Max group messages as context (default 50; `0` disables) |
| `channels.signal.dmHistoryLimit` | DM history limit in user turns |
| `channels.signal.textChunkLimit` | Outbound chunk size (chars) |
| `channels.signal.chunkMode` | `length` (default) or `newline` |
| `channels.signal.mediaMaxMb` | Inbound/outbound media cap (MB) |
| `channels.signal.reactionLevel` | `off \| ack \| minimal \| extensive` |
| `channels.signal.actions.reactions` | Enable/disable reaction actions (default `true`) |
| `channels.signal.accounts.<id>.*` | Per-account overrides (all top-level keys apply) |

---

## Related

- [channel-configuration.md](channel-configuration.md) — all channels overview
- [gateway-pairing.md](../03-optimal-setups/gateway-pairing.md) — DM authentication and pairing flow
- [access-control.md](../04-security/access-control.md) — access model and hardening
