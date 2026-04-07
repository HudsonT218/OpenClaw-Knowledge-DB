# Maintenance CLI

Reference for backup, reset, doctor, health, status, logs, and update commands.

---

## `openclaw backup`

Create local backup archives and verify their integrity.

```bash
openclaw backup create
openclaw backup create --output ~/Backups
openclaw backup create --dry-run --json
openclaw backup create --verify              # create then immediately verify
openclaw backup create --no-include-workspace
openclaw backup create --only-config         # config file only
openclaw backup verify ./2026-03-09T00-00-00.000Z-openclaw-backup.tar.gz
```

**What gets backed up:**
- `~/.openclaw` (state directory, including auth-profiles.json)
- Active config file path
- `credentials/` directory (if outside state dir)
- Workspace directories (unless `--no-include-workspace`)

**Notes:**
- Default output: timestamped `.tar.gz` in the current directory. Falls back to home dir if the working directory is inside the backup source.
- Existing archive files are never overwritten.
- `--verify` validates the archive contains one root manifest and every manifest-declared payload exists.
- `--only-config` skips state, credentials, and workspace discovery.
- If the config is invalid and workspace backup is enabled, `create` fails fast. Workaround: `--no-include-workspace`.
- The `manifest.json` inside the archive records resolved absolute source paths and archive layout.

---

## `openclaw reset`

Reset local config/state (keeps CLI installed).

```bash
openclaw backup create         # run this first!
openclaw reset
openclaw reset --dry-run
openclaw reset --scope config --yes --non-interactive
openclaw reset --scope config+creds+sessions --yes --non-interactive
openclaw reset --scope full --yes --non-interactive
```

**Scopes:**

| Scope | What gets removed |
|-------|------------------|
| `config` | Config file only |
| `config+creds+sessions` | Config + credentials + sessions |
| `full` | Everything (full state directory) |

Options: `--scope`, `--yes` (skip confirmation), `--non-interactive` (requires both `--scope` and `--yes`), `--dry-run`

---

## `openclaw doctor`

Health checks and quick fixes for the gateway and channels.

```bash
openclaw doctor
openclaw doctor --repair                  # apply recommended repairs without prompting
openclaw doctor --fix                     # alias for --repair
openclaw doctor --deep                    # scan system for extra gateway installs
openclaw doctor --repair --non-interactive
openclaw doctor --generate-gateway-token
```

**What doctor checks and fixes:**
- Gateway service state and auth token drift
- Orphan transcript files (can archive as `.deleted.<timestamp>`)
- Legacy cron job shapes (rewrites in place)
- Legacy flat Talk config (migrates to `talk.provider` + `talk.providers.<provider>`)
- Memory-search readiness (recommends `openclaw configure --section model` if embedding creds missing)
- Sandbox mode without Docker (warns with remediation)
- SecretRef-managed auth (read-only warning if unavailable)
- Telegram `allowFrom` username auto-resolution (requires resolvable Telegram token)

**macOS `launchctl` override fix:**
```bash
launchctl unsetenv OPENCLAW_GATEWAY_TOKEN
launchctl unsetenv OPENCLAW_GATEWAY_PASSWORD
```

If SecretRef-managed gateway auth is unavailable in the current command path, doctor reports a read-only warning and does not write plaintext fallback credentials.

---

## `openclaw health`

Fetch health snapshot from the running Gateway.

```bash
openclaw health
openclaw health --json
openclaw health --timeout 2500
openclaw health --verbose     # force live probe, expand all agents/accounts
openclaw health --debug       # alias for --verbose
```

Notes:
- Default: asks the Gateway for its health snapshot (may serve cached).
- `--verbose`: forces a live probe, shows gateway connection details.
- Output includes per-agent session stores when multiple agents are configured.

---

## `openclaw status`

Diagnostics for channels + sessions + models.

```bash
openclaw status
openclaw status --all
openclaw status --deep          # runs live probes (WhatsApp/Telegram/Discord/Slack/Signal)
openclaw status --usage         # prints normalized provider usage windows as X% left
```

**Notes:**
- `--usage` normalizes provider quota — for MiniMax, `usage_percent`/`usagePercent` is remaining quota (inverted before display); count-based fields win when present.
- When session snapshots are sparse, `/status` backfills token/cache counters from the most recent transcript usage log.
- Transcript fallback also recovers the active runtime model label when the live session entry is missing it.
- `status --all` includes a Secrets overview row and diagnosis section.
- Read-only status surfaces resolve supported SecretRefs in their targeted config paths.
- If a channel SecretRef is configured but unavailable, status reports degraded output (e.g., "configured token unavailable in this command path") instead of crashing.
- Overview includes Gateway + node host service install/runtime status and update channel + git SHA.

---

## `openclaw logs`

Tail Gateway file logs over RPC (works in remote mode).

```bash
openclaw logs
openclaw logs --follow
openclaw logs --follow --interval 2000
openclaw logs --limit 500 --max-bytes 500000
openclaw logs --json
openclaw logs --plain
openclaw logs --local-time              # render timestamps in local timezone
openclaw logs --url ws://127.0.0.1:18789 --token "$OPENCLAW_GATEWAY_TOKEN"
```

Options:

| Flag | Default | Description |
|------|---------|-------------|
| `--limit <n>` | 200 | Maximum log lines |
| `--max-bytes <n>` | 250000 | Maximum bytes from log file |
| `--follow` | — | Follow the log stream |
| `--interval <ms>` | 1000 | Polling interval while following |
| `--json` | — | Line-delimited JSON events |
| `--plain` | — | Plain text without styled formatting |
| `--local-time` | — | Render timestamps in local timezone |

Also accepts standard Gateway RPC flags (`--url`, `--token`, `--timeout`, `--expect-final`).

**Fallback:** If the loopback Gateway asks for pairing, `openclaw logs` falls back to the configured local log file automatically. Explicit `--url` targets do not use this fallback.

---

## `openclaw update`

Safely update OpenClaw and switch between stable/beta/dev channels.

```bash
openclaw update
openclaw update status
openclaw update wizard
openclaw update --channel beta
openclaw update --channel dev
openclaw update --tag beta
openclaw update --tag main        # source checkout: maps to github:openclaw/openclaw#main
openclaw update --dry-run         # preview without writing
openclaw update --no-restart
openclaw update --yes             # skip confirmations (e.g., downgrade warning)
openclaw update --json
```

**Channels:**

| Channel | Description |
|---------|-------------|
| `stable` | Production releases (default) |
| `beta` | Pre-release testing |
| `dev` | Bleeding edge (git checkout recommended) |

Options:

| Flag | Description |
|------|-------------|
| `--channel <stable\|beta\|dev>` | Set update channel (persisted in config) |
| `--tag <spec>` | Override package target for this update only |
| `--no-restart` | Skip Gateway service restart after update |
| `--dry-run` | Preview actions without writing, installing, or restarting |
| `--json` | Print machine-readable `UpdateRunResult` JSON |
| `--timeout <seconds>` | Per-step timeout (default 1200s) |
| `--yes` | Skip downgrade confirmation |

**`update status`** — show active channel + git SHA + update availability:
```bash
openclaw update status
openclaw update status --json
openclaw update status --timeout 10
```

**`update wizard`** — interactive: picks channel, confirms restart, offers git checkout for `dev`.

Note: Downgrades require confirmation because older versions can break configuration.
