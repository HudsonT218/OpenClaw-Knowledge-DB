# Gateway Doctor

**Last Updated**: 2026-04-07 (Session 17 — repair tool, migration list, all 19 check categories)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/doctor.md (2026-04-07)

---

## Overview

`openclaw doctor` is the repair + migration tool for OpenClaw. It fixes stale config/state, checks health, and provides actionable repair steps.

---

## Quick Start

```bash
openclaw doctor          # interactive — review and confirm each repair
openclaw doctor --yes    # accept all defaults without prompting
openclaw doctor --repair # apply recommended repairs without prompting
openclaw doctor --repair --force  # apply aggressive repairs (overwrites custom supervisor configs)
openclaw doctor --non-interactive # safe migrations only; skip restart/service/sandbox actions
openclaw doctor --deep   # scan system services for extra gateway installs
openclaw doctor --fix    # alias for --repair
```

**Preview before writing:**
```bash
cat ~/.openclaw/openclaw.json   # review config first
openclaw doctor                 # then run interactively
```

---

## What Doctor Does (Summary)

Doctor runs up to 19 automated check categories:

| # | Check | Description |
|---|-------|-------------|
| 0 | **Pre-flight update** | Optional git update for git installs (interactive only) |
| 1 | **Config normalization** | Normalizes legacy config values to current schema |
| 2 | **Legacy config key migrations** | Migrates deprecated keys and rewrites `openclaw.json` |
| 2b | **OpenCode provider overrides** | Warns when `models.providers.opencode*` overrides built-in catalog |
| 2c | **Browser migration** | Normalizes extension driver → existing-session; checks Chrome MCP readiness |
| 2d | **OAuth TLS prerequisites** | Probes OpenAI Codex OAuth endpoint; platform-specific cert fix guidance |
| 3 | **Legacy state migrations** | Migrates sessions/agent dir/WhatsApp auth from old locations |
| 3a | **Plugin manifest migrations** | Migrates deprecated capability keys to `contracts` object |
| 3b | **Legacy cron store migrations** | Migrates old cron job shapes to current schema |
| 3c | **Session lock cleanup** | Scans for stale write-lock files from abnormal exits |
| 4 | **State integrity checks** | Verifies session persistence, routing, and safety |
| 5 | **Model auth health** | Checks OAuth expiry, refreshes expiring tokens, reports cooldowns |
| 6 | **Hooks model validation** | Validates `hooks.gmail.model` against catalog and allowlist |
| 7 | **Sandbox image repair** | Checks Docker images and offers to build missing images |
| 7b | **Bundled plugin runtime deps** | Verifies bundled plugin runtime dependencies |
| 8 | **Gateway service migrations** | Detects legacy gateway services, offers to remove and reinstall |
| 8b | **Startup Matrix migration** | Runs Matrix state migration in `--fix`/`--repair` mode |
| 9 | **Security warnings** | Warns on open DM policies and dangerous configurations |
| 10 | **systemd linger** | Ensures lingering is enabled for user systemd services (Linux) |
| 11 | **Workspace status** | Skills status, plugin status, legacy workspace dirs |
| 11b | **Bootstrap file size** | Checks workspace bootstrap files near/over character budget |
| 11c | **Shell completion** | Checks tab completion; upgrades slow patterns; auto-regenerates cache |
| 12 | **Gateway auth checks** | Checks local token auth readiness; offers to generate token |
| 12b | **Read-only SecretRef-aware repairs** | Uses read-only SecretRef model for targeted config repairs |
| 13 | **Gateway health check + restart** | Runs health check; offers to restart when unhealthy |
| 13b | **Memory search readiness** | Checks embedding provider readiness for memory search |
| 14 | **Channel status warnings** | Runs channel status probe and reports warnings with fixes |
| 15 | **Supervisor config audit + repair** | Checks launchd/systemd/schtasks for missing/outdated defaults |
| 16 | **Gateway runtime + port diagnostics** | Checks service runtime, port collisions, and exit status |
| 17 | **Gateway runtime best practices** | Warns on Bun or version-managed Node paths |
| 18 | **Config write + wizard metadata** | Persists any config changes and stamps wizard metadata |
| 19 | **Workspace tips** | Suggests memory system if missing; prints backup tip |

---

## Legacy Config Migrations

Doctor handles all known config key migrations automatically:

| Old key | New location |
|---------|-------------|
| `routing.allowFrom` | `channels.whatsapp.allowFrom` |
| `routing.groupChat.requireMention` | `channels.whatsapp/telegram/imessage.groups."*".requireMention` |
| `routing.groupChat.historyLimit` | `messages.groupChat.historyLimit` |
| `routing.queue` | `messages.queue` |
| `routing.bindings` | top-level `bindings` |
| `routing.agents` / `routing.defaultAgentId` | `agents.list` + `agents.list[].default` |
| `talk.voiceId` / `talk.voiceAliases` / `talk.modelId` | `talk.provider` + `talk.providers.<provider>` |
| `routing.agentToAgent` | `tools.agentToAgent` |
| `routing.transcribeAudio` | `tools.media.audio.models` |
| `messages.tts.<provider>` | `messages.tts.providers.<provider>` |
| `identity` | `agents.list[].identity` |
| `agent.*` | `agents.defaults` + `tools.*` |
| `browser.profiles.*.driver: "extension"` | `"existing-session"` |
| `browser.relayBindHost` | Removed |
| `bindings[].match.accountID` | `bindings[].match.accountId` |

The gateway also auto-runs doctor migrations on startup when it detects a legacy config format.

---

## Legacy State Migrations (Disk Layout)

Doctor can migrate older on-disk layouts:

| From | To |
|------|----|
| `~/.openclaw/sessions/` | `~/.openclaw/agents/<agentId>/sessions/` |
| `~/.openclaw/agent/` | `~/.openclaw/agents/<agentId>/agent/` |
| `~/.openclaw/credentials/*.json` (WhatsApp) | `~/.openclaw/credentials/whatsapp/<accountId>/...` |

These migrations are best-effort and idempotent. The gateway/CLI auto-migrates sessions + agent dir on startup. WhatsApp auth is only migrated via `openclaw doctor`.

---

## State Integrity Checks

Doctor checks the `~/.openclaw/` state directory for:
- **Missing state dir** — warns about data loss, prompts to recreate
- **Permissions** — verifies writability, offers to repair
- **macOS iCloud Drive** — warns about sync-backed paths (slow I/O, lock races)
- **Linux SD/eMMC** — warns about wear from session/credential writes
- **Session dirs** — `sessions/` required to persist history
- **Transcript mismatch** — warns on missing transcript files
- **Multiple state dirs** — warns if `~/.openclaw` exists in multiple locations

---

## Security Warnings

Doctor emits security warnings when:
- A provider is open to DMs without an allowlist
- A policy is configured dangerously
- Config file permissions are too open (offers to `chmod 600`)

---

## Supervisor Config Audit

Doctor checks installed supervisor config for missing/outdated defaults:
- systemd network-online dependencies and restart delay
- launchd restart settings
- schtasks interval config

Modes:
- `openclaw doctor` — prompts before rewriting
- `openclaw doctor --yes` — accepts default repair prompts
- `openclaw doctor --repair` — applies recommended fixes without prompts
- `openclaw doctor --repair --force` — overwrites custom supervisor configs

---

## Gateway Runtime Best Practices

Doctor warns when the gateway service runs on:
- **Bun** — WhatsApp + Telegram channels require Node
- **Version-manager paths** (nvm, fnm, volta, asdf) — can break after upgrades because the service doesn't load shell init

Doctor offers to migrate to a system Node install when available (Homebrew/apt/choco).

---

## Port Collision Diagnostics

Doctor checks the gateway port (default `18789`) for collisions and reports likely causes:
- Gateway already running
- SSH tunnel using same port

---

## Related Topics

- [Gateway Troubleshooting](gateway-troubleshooting.md) — runbook for common issues
- [Gateway Health Checks](gateway-health-checks.md) — health monitoring commands
- [Gateway Configuration](gateway-configuration.md) — configuration overview
- [Secrets Management](../04-security/secrets-management.md) — SecretRef credential management
