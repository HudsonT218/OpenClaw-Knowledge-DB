# CLI: `openclaw devices`

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/devices.md

---

## Overview

Manage device pairing requests and device-scoped tokens.

---

## Commands

### `openclaw devices list`

List pending pairing requests and paired devices.

```bash
openclaw devices list
openclaw devices list --json
```

Pending request output includes requested role and scopes for review before approval.

### `openclaw devices approve [requestId] [--latest]`

Approve a pending device pairing request.

```bash
openclaw devices approve
openclaw devices approve <requestId>
openclaw devices approve --latest
```

If `requestId` is omitted, automatically approves the most recent pending request.

**Note:** If a device retries pairing with changed auth details (role/scopes/public key), OpenClaw supersedes the previous pending entry with a new `requestId`. Run `openclaw devices list` right before approval to use the current ID.

### `openclaw devices reject <requestId>`

Reject a pending device pairing request.

```bash
openclaw devices reject <requestId>
```

### `openclaw devices remove <deviceId>`

Remove one paired device entry.

```bash
openclaw devices remove <deviceId>
openclaw devices remove <deviceId> --json
```

Non-admin callers can remove only their **own** device entry. Removing another device requires `operator.admin`.

### `openclaw devices clear --yes [--pending]`

Clear paired devices in bulk.

```bash
openclaw devices clear --yes
openclaw devices clear --yes --pending
openclaw devices clear --yes --pending --json
```

### `openclaw devices rotate --device <id> --role <role> [--scope <scope...>]`

Rotate a device token for a specific role (optionally updating scopes).

```bash
openclaw devices rotate --device <deviceId> --role operator --scope operator.read --scope operator.write
```

Returns the new token payload as JSON (treat this like a secret).

**Rules:**
- Target role must already exist in the device's approved pairing contract
- Non-admin callers can rotate only their **own** device token
- Explicit `--scope` values must stay within the caller session's own operator scopes

### `openclaw devices revoke --device <id> --role <role>`

Revoke a device token for a specific role.

```bash
openclaw devices revoke --device <deviceId> --role node
```

Non-admin callers can revoke only their **own** device token.

---

## Common Options

| Flag | Description |
|------|-------------|
| `--url <url>` | Gateway WebSocket URL (defaults to `gateway.remote.url` when configured) |
| `--token <token>` | Gateway token (if required) |
| `--password <password>` | Gateway password (password auth) |
| `--timeout <ms>` | RPC timeout |
| `--json` | JSON output (recommended for scripting) |

**Note:** When you set `--url`, the CLI does not fall back to config or environment credentials. Pass `--token` or `--password` explicitly.

---

## Required Scopes

These commands require `operator.pairing` (or `operator.admin`) scope. Cross-device management (remove, rotate, revoke) is admin-only for paired-device token sessions.

---

## Token Drift Recovery

Use this checklist when Control UI or other clients keep failing with `AUTH_TOKEN_MISMATCH` or `AUTH_DEVICE_TOKEN_MISMATCH`.

**Step 1** — Confirm current gateway token source:

```bash
openclaw config get gateway.auth.token
```

**Step 2** — List paired devices and identify the affected device ID:

```bash
openclaw devices list
```

**Step 3** — Rotate operator token for the affected device:

```bash
openclaw devices rotate --device <deviceId> --role operator
```
