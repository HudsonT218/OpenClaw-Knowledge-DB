# CLI Reference

**Last Updated**: 2026-04-07 (Session 11)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli

## Overview

The `openclaw` CLI is the primary interface for managing the Gateway, agents, channels, models, sessions, and all other OpenClaw features. This reference covers all top-level commands, global flags, and key subcommands.

---

## Global Flags

| Flag | Description |
|------|-------------|
| `--dev` | Isolate state under `~/.openclaw-dev` and shift default ports |
| `--profile <name>` | Isolate state under `~/.openclaw-<name>` |
| `--container <name>` | Target a named container for execution |
| `--no-color` | Disable ANSI colors |
| `--update` | Shorthand for `openclaw update` (source installs only) |
| `-V`, `--version`, `-v` | Print version and exit |

**Output notes:**
- `--json` (and `--plain` where supported) disables styling for clean output
- `--no-color` disables ANSI styling; `NO_COLOR=1` is also respected
- Long-running commands show a progress indicator

---

## Command Tree (Summary)

```
openclaw [--dev] [--profile <name>] <command>
  setup / onboard / configure          # First-time setup and onboarding
  config get|set|unset|file|schema|validate
  completion / doctor / dashboard / backup / update / reset / uninstall
  
  channels / directory / skills / pairing / devices / qr   # Channel helpers
  webhooks gmail setup|run
  dns setup
  hooks list|info|check|enable|disable
  
  message send|poll|react|reactions|read|edit|delete|...    # Messaging
  agent / agents list|add|delete|bindings|bind|unbind|set-identity
  acp / acp client
  mcp serve|list|show|set|unset
  approvals get|set|allowlist
  
  status / health / sessions / tasks / flows     # Status + monitoring
  
  gateway [service] start|stop|restart|install|uninstall|status|...
  daemon status|install|...    # Legacy alias for gateway service
  logs
  
  models list|status|set|set-image|aliases|fallbacks|scan|auth
  
  system event|heartbeat|presence
  cron status|list|add|edit|rm|enable|disable|runs|run
  
  node run|status|install|uninstall|stop|restart
  nodes status|describe|list|invoke|camera|canvas|screen|location
  browser status|start|stop|screenshot|navigate|click|type|...
  
  sandbox list|recreate|explain
  security audit
  secrets reload|audit|configure|apply
  plugins list|inspect|install|uninstall|update|enable|disable|doctor
  memory status|index|search
  
  tui / docs / voicecall (plugin)
```

---

## Setup + Onboarding

### `setup`

Initialize config + workspace.

```bash
openclaw setup [--workspace <dir>] [--wizard] [--non-interactive]
openclaw setup --mode local --workspace ~/my-workspace
openclaw setup --mode remote --remote-url ws://host:18789 --remote-token <token>
```

### `onboard`

Interactive onboarding wizard.

```bash
openclaw onboard                          # fully interactive
openclaw onboard --install-daemon         # install gateway as a service
openclaw onboard --reset                  # reset before re-onboarding
openclaw onboard --flow quickstart        # quickstart flow
openclaw onboard --non-interactive --auth-choice openai-codex
```

**Key `--auth-choice` values:**
`chutes`, `deepseek-api-key`, `openai-codex`, `openai-api-key`, `openrouter-api-key`, `kilocode-api-key`, `anthropic`, `github-copilot`, `gemini-api-key`, `zai-api-key`, `minimax-global-oauth`, `qwen-api-key`, `custom-api-key`, `skip`

**Tailscale options:**
```bash
openclaw onboard --tailscale serve        # Tailscale Serve
openclaw onboard --tailscale funnel       # Tailscale Funnel (public)
```

### `configure`

Interactive configuration wizard.

```bash
openclaw configure                          # all sections
openclaw configure --section models         # specific section only
```

### `config`

Non-interactive config helpers.

```bash
openclaw config get <path>                  # print a config value
openclaw config set <path> <value>          # set a value
openclaw config set <path> --ref-provider env --ref-source env --ref-id MY_API_KEY
openclaw config set --batch-json '{"models.primary":"claude-opus-4"}'
openclaw config set <path> --dry-run --json   # validate without writing
openclaw config unset <path>               # remove a value
openclaw config file                       # print active config file path
openclaw config schema                     # print JSON schema
openclaw config validate                   # validate current config
openclaw config validate --json
```

### `doctor`

Health checks + quick fixes.

```bash
openclaw doctor                             # standard health check
openclaw doctor --repair                    # attempt automatic repairs
openclaw doctor --deep                      # scan for extra gateway installs
openclaw doctor --yes                       # accept defaults without prompting
```

### `update`

Update the installed CLI.

```bash
openclaw update
openclaw update --channel beta
openclaw update --channel dev
openclaw update status
openclaw update wizard
```

### `backup`

Create and verify backup archives.

```bash
openclaw backup create
openclaw backup create --output ~/my-backup.tar.gz --verify
openclaw backup create --only-config --dry-run
openclaw backup verify <archive>
```

---

## Channel Helpers

### `channels`

```bash
openclaw channels list
openclaw channels list --json
openclaw channels status
openclaw channels status --probe               # live probe
openclaw channels logs --channel telegram
openclaw channels capabilities --channel discord --json

# Add a channel account
openclaw channels add --channel telegram --account alerts --name "Alerts Bot" --token $TOKEN
openclaw channels add --channel discord --account work --name "Work Bot" --token $TOKEN

# Remove
openclaw channels remove --channel discord --account work --delete

# Login (WhatsApp)
openclaw channels login --channel whatsapp
openclaw channels logout --channel whatsapp
```

### `pairing`

Approve DM pairing requests.

```bash
openclaw pairing list
openclaw pairing list --channel telegram --json
openclaw pairing approve <channel> <code>
openclaw pairing approve --channel discord <code> --notify
```

### `devices`

Manage gateway device pairing entries.

```bash
openclaw devices list
openclaw devices approve <requestId>
openclaw devices approve --latest             # auto-select newest pending
openclaw devices reject <requestId>
openclaw devices remove <deviceId>
openclaw devices clear --yes
openclaw devices rotate --device <id> --role <role>
openclaw devices revoke --device <id> --role <role>
```

### `qr`

Generate a mobile pairing QR code.

```bash
openclaw qr
openclaw qr --remote
openclaw qr --json
```

### `skills`

```bash
openclaw skills list
openclaw skills list --verbose
openclaw skills search <query>
openclaw skills install <slug>
openclaw skills install <slug> --version 1.2.3
openclaw skills update <slug>
openclaw skills update --all
openclaw skills info <name>
openclaw skills check
```

### `plugins`

```bash
openclaw plugins list
openclaw plugins inspect <id>
openclaw plugins install <path|spec>
openclaw plugins marketplace list <marketplace>
openclaw plugins enable <id>
openclaw plugins disable <id>
openclaw plugins doctor
openclaw plugins update <id>
```

### `hooks`

```bash
openclaw hooks list
openclaw hooks info <name>
openclaw hooks check
openclaw hooks enable <name>
openclaw hooks disable <name>
```

### `webhooks gmail`

```bash
openclaw webhooks gmail setup --account <email>
openclaw webhooks gmail run
```

### `directory`

```bash
openclaw directory self --channel discord --json
openclaw directory peers list --channel discord --query "john"
openclaw directory groups list --channel discord
openclaw directory groups members --group-id <id>
```

---

## Messaging + Agent

### `message`

Unified outbound messaging + channel actions.

```bash
openclaw message send --target +15555550123 --message "Hi"
openclaw message send --channel discord --target channel:123456 --message "Hello"
openclaw message edit --channel slack --message-id M123 --text "Updated"
openclaw message delete --channel telegram --message-id 456
openclaw message react --channel discord --message-id 789 --emoji "👍"
openclaw message pin --channel discord --message-id 789
openclaw message search --channel discord --query "keyword"

openclaw message poll --channel discord --target channel:123 \
  --poll-question "Snack?" --poll-option Pizza --poll-option Sushi

openclaw message thread create --channel discord --message-id 789
openclaw message thread reply --channel discord --thread-id T123 --message "Reply"

openclaw message role add --channel discord --user-id U123 --role-id R456
openclaw message timeout --channel discord --user-id U123 --duration 60m
openclaw message kick --channel discord --user-id U123
```

### `agent`

Run one agent turn via the Gateway (or `--local` embedded).

```bash
openclaw agent --message "What's the weather?" --to user@telegram
openclaw agent -m "Run tests" --agent work --thinking high
openclaw agent -m "Check status" --session-id <id> --verbose on
openclaw agent -m "Hello" --local
openclaw agent -m "Build it" --deliver --channel telegram --reply-to channel:123
```

**All flags:**
- `-m, --message <text>` (required)
- `-t, --to <dest>` (session key + optional delivery)
- `--session-id <id>`
- `--agent <id>`
- `--thinking <off|minimal|low|medium|high|xhigh>`
- `--verbose <on|off>`
- `--channel <channel>` (delivery channel)
- `--reply-to <target>` (delivery target override)
- `--reply-channel <channel>`, `--reply-account <id>`
- `--local` (embedded run)
- `--deliver`, `--json`, `--timeout <seconds>`

### `agents`

Manage isolated agents.

```bash
openclaw agents list
openclaw agents list --json --bindings
openclaw agents add work --workspace ~/work-workspace
openclaw agents add personal --model claude-opus-4 --bind telegram
openclaw agents delete <id> --force
openclaw agents bindings --agent main
openclaw agents bind --agent work --bind discord:work-server
openclaw agents unbind --agent work --bind discord:work-server
openclaw agents set-identity --agent main --name "HAL" --emoji "🤖"
```

### `acp`

Run the ACP bridge (connects IDEs to the Gateway).

```bash
openclaw acp --url ws://localhost:18789 --token <token>
openclaw acp --session <key> --session-label "coding"
openclaw acp --reset-session
openclaw acp client   # interactive ACP client for debugging
```

### `mcp`

Manage MCP server definitions + expose OpenClaw over MCP stdio.

```bash
openclaw mcp serve                          # expose via MCP stdio
openclaw mcp serve --claude-channel-mode on
openclaw mcp list
openclaw mcp show <name>
openclaw mcp set <name> '{"command":"npx","args":["@modelcontextprotocol/server-github"]}'
openclaw mcp unset <name>
```

### `approvals`

Manage exec approvals.

```bash
openclaw approvals get
openclaw approvals get --node <id> --json
openclaw approvals set --file ./approvals.json
openclaw approvals allowlist add --agent main
openclaw approvals allowlist remove --agent main
```

---

## Status + Monitoring

### `status`

```bash
openclaw status
openclaw status --all        # full diagnosis (pasteable)
openclaw status --deep       # live gateway probe including channel probes
openclaw status --usage      # include model provider usage/quota
openclaw status --json
```

### `health`

```bash
openclaw health
openclaw health --verbose    # force live probe, show details
openclaw health --json
```

### `sessions`

```bash
openclaw sessions
openclaw sessions --verbose
openclaw sessions --agent work
openclaw sessions --all-agents
openclaw sessions --active 30   # sessions active in last 30 min
openclaw sessions cleanup
openclaw sessions cleanup --fix-missing
```

### `tasks`

```bash
openclaw tasks list
openclaw tasks show <id>
openclaw tasks notify <id>
openclaw tasks cancel <id>
openclaw tasks audit
openclaw tasks maintenance
openclaw tasks maintenance --apply
openclaw tasks flow list
openclaw tasks flow show <lookup>
openclaw tasks flow cancel <lookup>
```

---

## Gateway

### `gateway`

Run the WebSocket Gateway.

```bash
openclaw gateway --port 18789 --verbose
openclaw gateway --bind lan
openclaw gateway --tailscale serve
openclaw gateway --force   # kill existing listener
```

### `gateway service` commands

```bash
openclaw gateway install
openclaw gateway install --port 18789 --runtime node
openclaw gateway uninstall
openclaw gateway start
openclaw gateway stop
openclaw gateway restart
openclaw gateway status
openclaw gateway status --deep --json
openclaw gateway health
openclaw gateway probe
openclaw gateway discover --json
```

### `gateway call` (RPC)

```bash
openclaw gateway call config.get
openclaw gateway call config.patch --params '{"models":{"primary":"claude-opus-4"}}'
openclaw gateway call update.run
openclaw gateway call config.schema.lookup --params '{"path":"agents"}'
```

### `logs`

Tail Gateway file logs.

```bash
openclaw logs
openclaw logs --follow
openclaw logs --limit 200
openclaw logs --plain
openclaw logs --json
openclaw logs --no-color
openclaw logs --local-time
```

---

## Models

### `models`

```bash
openclaw models                            # alias for models status
openclaw models list
openclaw models list --all --provider openai
openclaw models status
openclaw models status --probe
openclaw models status --probe-provider anthropic
openclaw models status --check           # exit 1=expired/missing, 2=expiring
openclaw models set claude-opus-4
openclaw models set-image dall-e-3

# Aliases
openclaw models aliases list
openclaw models aliases add fast claude-haiku-4-5
openclaw models aliases remove fast

# Fallbacks
openclaw models fallbacks list
openclaw models fallbacks add claude-3-5-sonnet
openclaw models fallbacks clear

# Image fallbacks
openclaw models image-fallbacks add flux-dev
openclaw models image-fallbacks clear

# Scan free models
openclaw models scan --provider openrouter
openclaw models scan --min-params 7b --set-default

# Auth
openclaw models auth add
openclaw models auth login --provider openai
openclaw models auth login-github-copilot --yes
openclaw models auth setup-token --provider anthropic
openclaw models auth paste-token --provider anthropic --profile-id anthropic:manual
openclaw models auth order get --provider anthropic
openclaw models auth order set --provider anthropic profile-a profile-b
openclaw models auth order clear --provider anthropic
```

---

## System

```bash
openclaw system event --text "Build completed" --mode now
openclaw system heartbeat last
openclaw system heartbeat enable
openclaw system heartbeat disable
openclaw system presence --json
```

---

## Cron

```bash
openclaw cron status
openclaw cron list
openclaw cron list --all
openclaw cron add --name "daily-digest" --at "08:00" --message "Summarize today"
openclaw cron add --name "check-alerts" --every 5m --system-event "check_alerts"
openclaw cron add --name "weekly" --cron "0 9 * * MON" --message "Weekly review"
openclaw cron edit <id> --name "new-name"
openclaw cron rm <id>
openclaw cron enable <id>
openclaw cron disable <id>
openclaw cron runs --id <id> --limit 10
openclaw cron run <id>
```

---

## Nodes

```bash
# Node host management
openclaw node run --host <gateway-host> --port 18789
openclaw node install --host <gateway-host> --display-name "Build Node"
openclaw node status
openclaw node stop
openclaw node restart
openclaw node uninstall

# Node management from gateway
openclaw nodes status
openclaw nodes list --connected
openclaw nodes describe --node <id|name|ip>
openclaw nodes pending
openclaw nodes approve <requestId>
openclaw nodes rename --node <id> --name "MacBook"

# Invoke
openclaw nodes invoke --node <id> --command system.which --params '{"name":"git"}'
openclaw nodes notify --node <id> --title "Ping" --body "Test" --priority timeSensitive

# Canvas
openclaw nodes canvas snapshot --node <id> --format png
openclaw nodes canvas present --node <id> --target https://example.com
openclaw nodes canvas navigate https://example.com --node <id>
openclaw nodes canvas eval --node <id> --js "document.title"
openclaw nodes canvas a2ui push --node <id> --text "Hello"
openclaw nodes canvas a2ui reset --node <id>

# Camera
openclaw nodes camera list --node <id>
openclaw nodes camera snap --node <id> --facing front
openclaw nodes camera clip --node <id> --duration 10s

# Screen + Location
openclaw nodes screen record --node <id> --duration 10s --fps 10
openclaw nodes location get --node <id> --accuracy precise
```

---

## Browser

```bash
openclaw browser status
openclaw browser start
openclaw browser stop
openclaw browser reset-profile
openclaw browser tabs
openclaw browser open <url>
openclaw browser screenshot --full-page
openclaw browser snapshot --format aria
openclaw browser navigate <url>
openclaw browser click <ref>
openclaw browser type <ref> "Hello world"
openclaw browser press Enter
openclaw browser fill --fields '{"#email":"user@example.com"}'
openclaw browser dialog --accept
openclaw browser wait --text "Loading" --time 2000
openclaw browser evaluate --fn "return document.title"
openclaw browser pdf

# Profile management
openclaw browser profiles
openclaw browser create-profile --name work --cdp-url ws://...
openclaw browser delete-profile --name work
```

---

## Memory

```bash
openclaw memory status
openclaw memory status --deep
openclaw memory status --fix
openclaw memory index
openclaw memory search "query text"
openclaw memory promote
```

---

## Sandbox

```bash
openclaw sandbox list
openclaw sandbox recreate
openclaw sandbox recreate --all
openclaw sandbox recreate --agent work
openclaw sandbox explain
openclaw sandbox explain --agent main --json
```

---

## Security + Secrets

```bash
# Security audit
openclaw security audit
openclaw security audit --deep
openclaw security audit --fix

# Secrets management
openclaw secrets audit
openclaw secrets audit --check
openclaw secrets audit --allow-exec
openclaw secrets configure
openclaw secrets configure --providers-only
openclaw secrets configure --agent main
openclaw secrets apply --from /tmp/plan.json
openclaw secrets reload
```

---

## TUI

```bash
openclaw tui
openclaw tui --session <key>
openclaw tui --thinking high
openclaw tui --message "Hello"
openclaw tui --url ws://... --token <token>
```

---

## Voice Call (Plugin)

Available when the voice-call plugin is installed:

```bash
openclaw voicecall call --to +15555550123 --message "Alert: build failed" --mode notify
openclaw voicecall start --to +15555550123 --mode conversation
openclaw voicecall continue --call-id <id> --message "Tell me more"
openclaw voicecall speak --call-id <id> --message "Hello"
openclaw voicecall end --call-id <id>
openclaw voicecall status --call-id <id>
openclaw voicecall tail --since 10
openclaw voicecall latency --last 5
openclaw voicecall expose --mode serve
```

---

## Docs Search

```bash
openclaw docs "how to configure heartbeat"
openclaw docs "channel pairing"
```

---

## DNS

```bash
openclaw dns setup --domain openclaw.internal.
openclaw dns setup --apply   # macOS + Homebrew CoreDNS only
```

---

## Notes

- **Legacy aliases:** `openclaw daemon` is an alias for `openclaw gateway service` commands; `openclaw clawbot qr` maps to `openclaw qr`
- **Plugin commands:** Plugins can add top-level commands (e.g., `openclaw voicecall`)
- **JSON output:** Most commands support `--json` for scripting
- **RPC commands:** Gateway subcommands (`gateway call`) accept `--url`, `--token`, `--password`, `--timeout`, `--expect-final`
- **Anthropic note:** Anthropic staff confirmed OpenClaw-style Claude CLI usage is allowed; OpenClaw now prefers Claude CLI reuse and `claude -p` over setup-token when available
