# Gateway Troubleshooting

**Last Updated**: 2026-04-07 (Session 17 — command ladder, common failure signatures, auth issues)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/troubleshooting.md (2026-04-07)

---

## Overview

This is the deep troubleshooting runbook. Start with the command ladder below, then drill into the specific scenario that matches your problem.

---

## Command Ladder

Run these first, in this order:

```bash
openclaw status
openclaw gateway status
openclaw logs --follow
openclaw doctor
openclaw channels status --probe
```

**Expected healthy signals:**
- `openclaw gateway status` shows `Runtime: running` and `RPC probe: ok`
- `openclaw doctor` reports no blocking config/service issues
- `openclaw channels status --probe` shows live per-account transport status and probe/audit results such as `works` or `audit ok`

---

## Scenario: No Replies

Channels are up but nothing answers — check routing and policy before reconnecting anything.

```bash
openclaw status
openclaw channels status --probe
openclaw pairing list --channel <channel> [--account <id>]
openclaw config get channels
openclaw logs --follow
```

**Look for:**
- Pairing pending for DM senders
- Group mention gating (`requireMention`, `mentionPatterns`)
- Channel/group allowlist mismatches

**Common log signatures:**

| Log line | Meaning |
|----------|---------|
| `drop guild message (mention required` | Group message ignored until @mention |
| `pairing request` | Sender needs approval — run `openclaw pairing list` |
| `blocked` / `allowlist` | Sender/channel filtered by policy |

---

## Scenario: Control UI / Dashboard Won't Connect

```bash
openclaw gateway status
openclaw status
openclaw logs --follow
openclaw doctor
openclaw gateway status --json
```

**Common error signatures:**

| Error | Meaning | Fix |
|-------|---------|-----|
| `device identity required` | Non-secure context or missing device auth | Use HTTPS, or check `controlUi.allowInsecureAuth` |
| `origin not allowed` | Browser `Origin` not in `gateway.controlUi.allowedOrigins` | Add origin to allowlist |
| `device nonce required` / `device nonce mismatch` | Client skipped challenge-based auth | Update client |
| `device signature invalid` / `device signature expired` | Client signed wrong payload | Update client, check system clock |
| `AUTH_TOKEN_MISMATCH` | Token mismatch | See token drift recovery below |
| `too many failed authentication attempts (retry later)` | Rate limited after repeated failures | Wait, then retry |
| `gateway connect failed:` | Wrong host/port/URL | Verify gateway URL |

### Auth Detail Codes

| Code | Meaning | Action |
|------|---------|--------|
| `AUTH_TOKEN_MISSING` | Client didn't send required token | Paste/set token in client; `openclaw config get gateway.auth.token` |
| `AUTH_TOKEN_MISMATCH` | Token doesn't match gateway auth token | Check `canRetryWithDeviceToken`; if still failing, run [token drift recovery](/cli/devices#token-drift-recovery-checklist) |
| `AUTH_DEVICE_TOKEN_MISMATCH` | Cached per-device token stale/revoked | `openclaw devices list` → `openclaw devices rotate <id>` |
| `PAIRING_REQUIRED` | Device identity known but not approved | `openclaw devices list` → `openclaw devices approve <requestId>` |

---

## Scenario: Gateway Service Not Running

Service is installed but process doesn't stay up.

```bash
openclaw gateway status
openclaw status
openclaw logs --follow
openclaw doctor
openclaw gateway status --deep   # also scan system-level services
```

**Common signatures:**

| Log line | Meaning | Fix |
|----------|---------|-----|
| `Gateway start blocked: set gateway.mode=local` | Local mode not enabled | Set `gateway.mode="local"` or run `openclaw onboard --mode local` |
| `refusing to bind gateway ... without auth` | Non-loopback bind without auth | Configure `gateway.auth.token` or use trusted-proxy |
| `another gateway instance is already listening` / `EADDRINUSE` | Port conflict | Kill the other process or change `gateway.port` |
| `Other gateway-like services detected` | Stale or parallel launchd/systemd units | Run `openclaw gateway status --deep`, cleanup extra units |

---

## Scenario: Anthropic 429 Long Context

When logs/errors include `HTTP 429: rate_limit_error: Extra usage is required for long context requests`:

```bash
openclaw logs --follow
openclaw models status
openclaw config get agents.defaults.models
```

**Fix options:**
1. Disable `context1m` for that model to fall back to normal context window
2. Use an Anthropic credential eligible for long-context requests, or switch to API key
3. Configure fallback models so runs continue when Anthropic long-context requests are rejected

---

## Scenario: Channel Connected but Messages Not Flowing

Channel state is connected but message flow is dead.

```bash
openclaw channels status --probe
openclaw pairing list --channel <channel> [--account <id>]
openclaw status --deep
openclaw logs --follow
openclaw config get channels
```

**Look for:**
- DM policy (`pairing`, `allowlist`, `open`, `disabled`)
- Group allowlist and mention requirements
- Missing channel API permissions/scopes

**Common signatures:**

| Log line | Meaning |
|----------|---------|
| `mention required` | Message ignored by group mention policy |
| `pairing` / pending approval traces | Sender is not approved |
| `missing_scope`, `not_in_channel`, `Forbidden`, `401/403` | Channel auth/permissions issue |

---

## Scenario: Cron and Heartbeat Not Delivering

```bash
openclaw cron status
openclaw cron list
openclaw cron runs --id <jobId> --limit 20
openclaw system heartbeat last
openclaw logs --follow
```

**Common signatures:**

| Log line | Meaning |
|----------|---------|
| `cron: scheduler disabled; jobs will not run automatically` | Cron disabled — set `cron.enabled: true` |
| `cron: timer tick failed` | Scheduler tick failed — check file/log/runtime errors |
| `heartbeat skipped` with `reason=quiet-hours` | Outside active hours window |
| `heartbeat skipped` with `reason=empty-heartbeat-file` | `HEARTBEAT.md` exists but only blank lines/headers |
| `heartbeat skipped` with `reason=no-tasks-due` | Tasks block in HEARTBEAT.md, none are due |
| `heartbeat: unknown accountId` | Invalid account ID for heartbeat delivery target |
| `heartbeat skipped` with `reason=dm-blocked` | Heartbeat target is a DM-style dest while `directPolicy=block` |

---

## Scenario: Node Paired but Tools Fail

```bash
openclaw nodes status
openclaw nodes describe --node <idOrNameOrIp>
openclaw approvals get --node <idOrNameOrIp>
openclaw logs --follow
openclaw status
```

**Common signatures:**

| Error | Meaning |
|-------|---------|
| `NODE_BACKGROUND_UNAVAILABLE` | Node app must be in foreground |
| `*_PERMISSION_REQUIRED` / `LOCATION_PERMISSION_REQUIRED` | Missing OS permission |
| `SYSTEM_RUN_DENIED: approval required` | Exec approval pending |
| `SYSTEM_RUN_DENIED: allowlist miss` | Command blocked by allowlist |

---

## Scenario: Browser Tool Fails

```bash
openclaw browser status
openclaw browser start --browser-profile openclaw
openclaw browser profiles
openclaw logs --follow
openclaw doctor
```

**Common signatures:**

| Error | Meaning |
|-------|---------|
| `unknown command "browser"` | Browser plugin excluded by `plugins.allow` |
| `Failed to start Chrome CDP on port` | Browser process failed to launch |
| `browser.executablePath not found` | Configured path is invalid |
| `No Chrome tabs found for profile="user"` | Chrome MCP attach profile has no open tabs |
| `Remote CDP for profile "<name>" is not reachable` | Configured remote CDP endpoint unreachable |
| `Playwright is not available in this gateway build` | Install lacks full Playwright package |

---

## Scenario: Gateway Probe Warnings

```bash
openclaw gateway probe
openclaw gateway probe --json
openclaw gateway probe --ssh user@gateway-host
```

**Common signatures:**

| Warning | Meaning |
|---------|---------|
| `SSH tunnel failed to start; falling back to direct probes.` | SSH setup failed, command tried direct targets |
| `multiple reachable gateways detected` | More than one target answered |
| `Probe diagnostics are limited by gateway scopes (missing operator.read)` | Connect worked but scope-limited |

---

## Scenario: Post-Upgrade Breakage

Most post-upgrade breakage is config drift or stricter defaults being enforced.

### 1) Auth and URL Override Behavior Changed

```bash
openclaw gateway status
openclaw config get gateway.mode
openclaw config get gateway.remote.url
openclaw config get gateway.auth.mode
```

### 2) Bind and Auth Guardrails Are Stricter

Non-loopback binds (`lan`, `tailnet`, `custom`) now need a valid gateway auth path:

```bash
openclaw config get gateway.bind
openclaw config get gateway.auth.mode
openclaw config get gateway.auth.token
```

**Common signatures:**
- `refusing to bind gateway ... without auth` → configure `gateway.auth.token` or trusted-proxy
- `RPC probe: failed` while runtime is running → gateway alive but inaccessible

### 3) Pairing and Device Identity State Changed

```bash
openclaw devices list
openclaw pairing list --channel <channel> [--account <id>]
openclaw logs --follow
openclaw doctor
```

If service config and runtime still disagree after checks:
```bash
openclaw gateway install --force
openclaw gateway restart
```

---

## Related Topics

- [Gateway Doctor](gateway-doctor.md) — repair and migration tool
- [Gateway Health Checks](gateway-health-checks.md) — health monitoring commands
- [Gateway Logging](gateway-logging.md) — log configuration and tailing
- [Gateway Authentication](gateway-authentication.md) — model provider auth
- [Error Fixes](../02-error-fixes/common-errors.md) — catalog of error messages
