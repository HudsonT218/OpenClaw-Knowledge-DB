# Setup & Utility CLI

Reference for config editing, setup, onboarding, directory lookups, DNS helpers, shell completion, and other utility commands.

---

## `openclaw config`

Non-interactive config helpers: get/set/unset/validate values in `openclaw.json`.

Running `openclaw config` without a subcommand opens the configure wizard (same as `openclaw configure`).

```bash
openclaw config file                    # print config file path
openclaw config schema                  # print JSON schema for openclaw.json
openclaw config validate
openclaw config validate --json

# Get/set/unset paths
openclaw config get browser.executablePath
openclaw config set browser.executablePath "/usr/bin/google-chrome"
openclaw config set agents.defaults.heartbeat.every "2h"
openclaw config set agents.list[0].tools.exec.node "node-id-or-name"
openclaw config unset plugins.entries.brave.config.webSearch.apiKey

# Set a SecretRef
openclaw config set channels.discord.token \
  --ref-provider default --ref-source env --ref-id DISCORD_BOT_TOKEN

# Configure a secret provider
openclaw config set secrets.providers.vaultfile \
  --provider-source file --provider-path /etc/openclaw/secrets.json --provider-mode json

# Dry-run (validate without writing)
openclaw config set channels.discord.token \
  --ref-provider default --ref-source env --ref-id DISCORD_BOT_TOKEN --dry-run
```

**Guided sections** (filter with `--section`):
`workspace`, `model`, `web`, `gateway`, `daemon`, `channels`, `plugins`, `skills`, `health`

```bash
openclaw config --section model
openclaw config --section gateway --section daemon
```

**`config schema`** output includes:
- Root config schema + `$schema` field for editor tooling
- Field `title` and `description` metadata (used by Control UI)
- Best-effort live plugin + channel schema metadata
- Clean fallback schema when config is currently invalid

---

## `openclaw setup`

Initialize `~/.openclaw/openclaw.json` and the agent workspace.

```bash
openclaw setup
openclaw setup --workspace ~/.openclaw/workspace
openclaw setup --wizard                # run full onboarding
openclaw setup --non-interactive --mode remote \
  --remote-url wss://gateway-host:18789 --remote-token <token>
```

Options:

| Flag | Description |
|------|-------------|
| `--workspace <dir>` | Agent workspace directory |
| `--wizard` | Run onboarding |
| `--non-interactive` | Run without prompts |
| `--mode <local\|remote>` | Onboarding mode |
| `--remote-url <url>` | Remote Gateway WebSocket URL |
| `--remote-token <token>` | Remote Gateway token |

Plain `openclaw setup` initializes config + workspace without the full onboarding flow. Onboarding auto-runs when any onboarding flags are present.

---

## `openclaw onboard`

Interactive onboarding for local or remote Gateway setup.

```bash
openclaw onboard
openclaw onboard --flow quickstart
openclaw onboard --flow manual
openclaw onboard --mode remote --remote-url wss://gateway-host:18789
```

### Non-interactive Modes

**Custom API provider:**
```bash
openclaw onboard --non-interactive \
  --auth-choice custom-api-key \
  --custom-base-url "https://llm.example.com/v1" \
  --custom-model-id "foo-large" \
  --custom-api-key "$CUSTOM_API_KEY" \
  --secret-input-mode plaintext \
  --custom-compatibility openai
```
`--custom-api-key` is optional — if omitted, onboarding checks `CUSTOM_API_KEY`.

**Ollama:**
```bash
openclaw onboard --non-interactive \
  --auth-choice ollama \
  --custom-base-url "http://ollama-host:11434" \
  --custom-model-id "qwen3.5:27b" \
  --accept-risk
```
`--custom-base-url` defaults to `http://127.0.0.1:11434`. `--custom-model-id` is optional. Cloud IDs like `kimi-k2.5:cloud` work here.

**Store keys as SecretRefs (not plaintext):**
```bash
openclaw onboard --non-interactive \
  --auth-choice openai-api-key \
  --secret-input-mode ref \
  --accept-risk
```

**Private network plaintext WS:**
```bash
OPENCLAW_ALLOW_INSECURE_PRIVATE_WS=1 openclaw onboard --mode remote --remote-url ws://host:18789
```

---

## `openclaw pairing`

Approve or inspect DM pairing requests for channels that support pairing.

```bash
# List pending requests
openclaw pairing list telegram
openclaw pairing list --channel telegram --account work
openclaw pairing list telegram --json

# Approve a request
openclaw pairing approve <code>
openclaw pairing approve telegram <code>
openclaw pairing approve --channel telegram --account work <code> --notify
```

**`pairing list`** options: `[channel]` (positional or `--channel`), `--account <id>`, `--json`

**`pairing approve`** options: `--channel`, `--account <id>`, `--notify` (send confirmation to requester)

Multiple pairing-capable channels: you must specify a channel either positionally or with `--channel`.

---

## `openclaw memory`

Manage semantic memory indexing and search (provided by the active memory plugin).

```bash
openclaw memory status
openclaw memory status --deep
openclaw memory status --deep --index     # reindex if dirty
openclaw memory status --fix              # repair stale recall locks
openclaw memory status --json
openclaw memory status --agent main
openclaw memory index --force             # full reindex
openclaw memory index --agent main --verbose
openclaw memory search "meeting notes"
openclaw memory search --query "deployment" --max-results 20
openclaw memory promote --limit 10 --min-score 0.75
openclaw memory promote --apply
openclaw memory promote-explain "router vlan"
openclaw memory rem-harness               # check remote harness status
```

Options:
- `--agent <id>` — scope to single agent (default: scans all configured agents)
- `--verbose` — detailed logs during probes and indexing
- `--deep` — probe vector + embedding availability
- `--index` — run reindex if store is dirty (implies `--deep`)
- `--fix` — repair stale recall locks and normalize promotion metadata
- `--force` — force full reindex
- `--query <text>` / positional `[query]` — search query (`--query` wins if both provided)

---

## `openclaw system`

System-level helpers: enqueue system events, control heartbeats, and view presence.

```bash
openclaw system event --text "Check for urgent follow-ups" --mode now
openclaw system heartbeat enable
openclaw system heartbeat disable
openclaw system heartbeat last
openclaw system presence
```

All subcommands accept standard Gateway RPC flags: `--url`, `--token`, `--timeout`, `--expect-final`, `--json`.

### `system event`

Enqueue a system event on the **main** session. The next heartbeat injects it as a `System:` line.

| Flag | Description |
|------|-------------|
| `--text <text>` | Required event text |
| `--mode <now\|next-heartbeat>` | `now` triggers heartbeat immediately; `next-heartbeat` waits for next tick (default) |

### `system heartbeat`

| Subcommand | Description |
|---|---|
| `enable` | Turn heartbeats back on |
| `disable` | Pause heartbeats |
| `last` | Show the last heartbeat event |

### `system presence`

List current presence entries (nodes, instances, status lines) the Gateway knows about.

---

## `openclaw directory`

Directory lookups for channels that support it: contacts/peers, groups, and "me". Useful for finding IDs to use in `openclaw message send --target`.

```bash
openclaw directory self --channel zalouser
openclaw directory peers list --channel zalouser
openclaw directory peers list --channel zalouser --query "name" --limit 50
openclaw directory groups list --channel zalouser
openclaw directory groups list --channel zalouser --query "work"
openclaw directory groups members --channel zalouser --group-id <id>
```

**Common flags:** `--channel <name>` (required when multiple channels configured), `--account <id>`, `--json`

**ID formats by channel:**

| Channel | DM format | Group format |
|---------|-----------|---|
| WhatsApp | `+15551234567` | `1234567890-1234567890@g.us` |
| Telegram | `@username` or numeric id | Numeric id |
| Slack | `user:U…` | `channel:C…` |
| Discord | `user:<id>` | `channel:<id>` |
| Matrix | `user:@user:server` | `room:!roomId:server` or `#alias:server` |
| Teams | `user:<id>` | `conversation:<id>` |

---

## `openclaw dns`

DNS helpers for wide-area discovery (Tailscale + CoreDNS).

```bash
openclaw dns setup                             # plan CoreDNS setup (dry run)
openclaw dns setup --domain openclaw.internal  # specify discovery domain
openclaw dns setup --apply                     # install/update CoreDNS config (macOS + sudo required)
```

What `dns setup` shows:
- Resolved discovery domain
- Zone file path
- Current tailnet IPs
- Recommended `openclaw.json` discovery config
- Tailscale Split DNS nameserver/domain values to set

`--apply` bootstraps the zone file if needed, ensures CoreDNS import stanza exists, and restarts the `coredns` brew service (macOS Homebrew only).

---

## `openclaw completion`

Generate and install shell completion scripts.

```bash
openclaw completion                         # print zsh completion script
openclaw completion --shell bash
openclaw completion --shell fish
openclaw completion --install               # install into shell profile
openclaw completion --shell fish --install
openclaw completion --write-state           # write to $OPENCLAW_STATE_DIR/completions
openclaw completion --yes                   # skip confirmation
```

Options: `-s/--shell <zsh|bash|powershell|fish>` (default: zsh), `-i/--install`, `--write-state`, `-y/--yes`

`--install` writes a small "OpenClaw Completion" block into your shell profile pointing at the cached script.

---

## `openclaw webhooks`

Webhook helpers and integrations (Gmail Pub/Sub).

```bash
openclaw webhooks gmail setup --account you@example.com
openclaw webhooks gmail setup --account you@example.com --project my-gcp-project --json
openclaw webhooks gmail run    # run gog watch serve + auto-renew loop
```

**`webhooks gmail setup`** options: `--project`, `--topic`, `--subscription`, `--label`, `--hook-url`, `--hook-token`, `--push-token`, `--bind`, `--port`, `--path`, `--include-body`, `--max-bytes`, `--renew-minutes`, `--tailscale <funnel|serve|off>`, `--push-endpoint`

---

## `openclaw voicecall`

Voice call management (plugin-provided — only available when voice-call plugin is installed).

```bash
openclaw voicecall status --call-id <id>
openclaw voicecall call --to "+15555550123" --message "Hello" --mode notify
openclaw voicecall continue --call-id <id> --message "Any questions?"
openclaw voicecall end --call-id <id>

# Expose webhooks via Tailscale
openclaw voicecall expose --mode serve    # prefer over funnel when possible
openclaw voicecall expose --mode funnel
openclaw voicecall expose --mode off
```

---

## `openclaw tui`

Open the Terminal UI connected to the Gateway.

```bash
openclaw tui
openclaw tui --url ws://127.0.0.1:18789 --token <token>
openclaw tui --session main --deliver
openclaw tui --session bugfix             # when run inside an agent workspace, infers agent automatically
```

Notes:
- `tui` resolves configured gateway auth SecretRefs (`env`/`file`/`exec` providers).
- When launched from inside a configured agent workspace directory, TUI auto-selects that agent for the session key default.

---

## `openclaw sandbox`

Manage sandbox runtimes for isolated agent execution.

```bash
openclaw sandbox explain
openclaw sandbox explain --session agent:main:main
openclaw sandbox explain --agent work
openclaw sandbox explain --json

openclaw sandbox list
openclaw sandbox list --browser         # list only browser containers
openclaw sandbox list --json

openclaw sandbox recreate
```

**`sandbox explain`** — inspect effective sandbox mode/scope/workspace access, tool policy, and elevated gates (with fix-it config key paths).

**`sandbox list`** — list all sandbox runtimes with status, backend type, config label, age, idle time, and associated session/agent.

**`sandbox recreate`** — remove sandbox runtimes to force recreation. For SSH/OpenShell remote backends, this deletes the canonical remote workspace (re-seeds from local workspace on next use). Use for recreating after config changes.

Sandbox backends: `docker`, `openshell`, `ssh`
