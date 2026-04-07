# CLI: `openclaw channels`

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/channels.md

---

## Overview

Manage chat channel accounts and their runtime status on the Gateway.

---

## Common Commands

```bash
openclaw channels list
openclaw channels status
openclaw channels capabilities
openclaw channels capabilities --channel discord --target channel:123
openclaw channels resolve --channel slack "#general" "@jane"
openclaw channels logs --channel all
```

---

## Status / Capabilities / Resolve / Logs

| Command | Options |
|---------|---------|
| `channels status` | `--probe`, `--timeout <ms>`, `--json` |
| `channels capabilities` | `--channel <name>`, `--account <id>` (only with `--channel`), `--target <dest>`, `--timeout <ms>`, `--json` |
| `channels resolve` | `<entries...>`, `--channel <name>`, `--account <id>`, `--kind <auto|user|group>`, `--json` |
| `channels logs` | `--channel <name|all>`, `--lines <n>`, `--json` |

**`channels status --probe`:** Live probe path — runs per-account `probeAccount` and optional `auditAccount` checks, reporting transport state plus probe results (`works`, `probe failed`, `audit ok`, `audit failed`).

If the gateway is unreachable, `channels status` falls back to config-only summaries.

---

## Add / Remove Accounts

```bash
openclaw channels add --channel telegram --token <bot-token>
openclaw channels add --channel nostr --private-key "$NOSTR_PRIVATE_KEY"
openclaw channels remove --channel telegram --delete
```

Per-channel add flags include:
- Bot-token channels: `--token`, `--bot-token`, `--app-token`, `--token-file`
- Signal/iMessage: `--signal-number`, `--cli-path`, `--http-url`, `--http-host`, `--http-port`, `--db-path`, `--service`, `--region`
- Google Chat: `--webhook-path`, `--webhook-url`, `--audience-type`, `--audience`
- Matrix: `--homeserver`, `--user-id`, `--access-token`, `--password`, `--device-name`, `--initial-sync-limit`
- Nostr: `--private-key`, `--relay-urls`
- Tlon: `--ship`, `--url`, `--code`, `--group-channels`, `--dm-allowlist`, `--auto-discover-channels`
- `--use-env` for default-account env-backed auth where supported

When you run `openclaw channels add` without flags, the interactive wizard can prompt for:
- Account IDs per selected channel
- Optional display names for accounts
- `Bind configured channel accounts to agents now?` (writes routing bindings)

You can manage routing rules later with `openclaw agents bindings`, `openclaw agents bind`, and `openclaw agents unbind`.

### Multi-account promotion

When you add a non-default account to a channel still using single-account top-level settings, OpenClaw promotes account-scoped top-level values into the channel's account map. Most channels use `accounts.default`; Matrix can preserve an existing named account.

If your config is in a mixed state, run `openclaw doctor --fix` to clean up.

---

## Login / Logout (Interactive)

```bash
openclaw channels login --channel whatsapp
openclaw channels logout --channel whatsapp
```

Notes:
- `channels login` supports `--verbose`
- Can infer the channel when only one supported login target is configured

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| `channels list` prints `Claude: HTTP 403 ... user:profile` | Needs `user:profile` scope. Use `--no-usage`, provide a `CLAUDE_WEB_SESSION_KEY`, or re-auth via Claude CLI. |
| `channels status` shows config-only summaries | Gateway is unreachable. Restart the gateway. |
| SecretRef credential showing as "not configured" | Credential unavailable in current command path. Check `openclaw models status`. |
| Mixed account state | Run `openclaw doctor --fix` to promote account-scoped values. |

---

## Capabilities Probe

`channels capabilities` returns what a channel/account can do at a given target (DM, group, etc.). Useful for debugging delivery issues:

```bash
# Check what Discord can do in a specific channel
openclaw channels capabilities --channel discord --target channel:123456789

# JSON output for scripting
openclaw channels capabilities --json
```
