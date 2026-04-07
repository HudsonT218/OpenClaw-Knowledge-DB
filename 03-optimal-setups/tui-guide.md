# TUI Guide (Terminal UI)

**Last Updated**: 2026-04-07 (Session 46 — expanded with full slash commands, all CLI options, terminal colors, connection details from official source)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/web/tui.md (2026-04-07)

---

The OpenClaw TUI is a terminal-based chat interface that connects to a running Gateway via WebSocket. It is part of the standard OpenClaw CLI — no separate install needed.

## Quick start

```bash
# Start the gateway (if not already running)
openclaw gateway

# Open the TUI
openclaw tui
```

Remote gateway:
```bash
openclaw tui --url ws://<host>:<port> --token <gateway-token>
# Use --password if your Gateway uses password auth
openclaw tui --url ws://<host>:<port> --password <gateway-password>
```

---

## What you see

- **Header**: connection URL, current agent, current session
- **Chat log**: user messages, assistant replies, system notices, tool cards
- **Status line**: connection/run state (connecting, running, streaming, idle, error)
- **Footer**: connection state + agent + session + model + think/fast/verbose/reasoning + token counts + deliver
- **Input**: text editor with autocomplete

---

## Mental model: agents + sessions

**Agents** are identified by unique slugs (e.g. `main`, `research`). The Gateway exposes the list.

**Sessions** belong to specific agents and store conversation history. Session keys follow the pattern `agent:<agentId>:<sessionKey>`.

- If you type `/session main`, the TUI expands it to `agent:<currentAgent>:main`
- If you type `/session agent:other:main`, you switch to that agent's session explicitly

Session scope:
- `per-sender` (default): each agent has many sessions
- `global`: the TUI always uses the `global` session (the picker may be empty)

The current agent + session are always visible in the footer.

---

## Message delivery

By default, messages are sent to the Gateway but **not forwarded to providers**. Enable delivery:

```
/deliver on
```

Or start the TUI with delivery enabled:
```bash
openclaw tui --deliver
```

Or toggle in the Settings panel (`/settings`).

---

## Keyboard shortcuts

| Shortcut | Action |
|----------|--------|
| `Enter` | Send message |
| `Esc` | Abort active run |
| `Ctrl+C` | Clear input (press twice to exit) |
| `Ctrl+D` | Exit TUI |
| `Ctrl+L` | Open model picker |
| `Ctrl+G` | Open agent picker |
| `Ctrl+P` | Open session picker |
| `Ctrl+O` | Toggle tool output expansion |
| `Ctrl+T` | Toggle thinking visibility (reloads history) |

---

## Slash commands

### Core navigation

| Command | Aliases | Description |
|---------|---------|-------------|
| `/help` | | Show command help |
| `/status` | | Show gateway and agent status |
| `/agent <slug>` | `/agents` | Switch to a different agent |
| `/session <key>` | `/sessions` | Switch to a different session |
| `/model <ref>` | `/models` | Change the active model |
| `/settings` | | Open the settings overlay |
| `/exit` | | Exit the TUI (same as `Ctrl+D`) |

### Thinking and reasoning

| Command | Options | Description |
|---------|---------|-------------|
| `/think <level>` | `off`, `minimal`, `low`, `medium`, `high` | Set thinking budget |
| `/fast <state>` | `status`, `on`, `off` | Toggle fast mode |
| `/verbose <level>` | `on`, `full`, `off` | Set verbose output level |
| `/reasoning <mode>` | `on`, `off`, `stream` | Toggle reasoning token visibility |
| `/usage <mode>` | `off`, `tokens`, `full` | Set token usage display level |

### Session and delivery controls

| Command | Options | Description |
|---------|---------|-------------|
| `/deliver <state>` | `on`, `off` | Enable/disable provider delivery |
| `/elevated <mode>` | `on`, `off`, `ask`, `full` | Set elevated mode (alias: `/elev`) |
| `/activation <mode>` | `mention`, `always` | Set agent activation mode |

### Session lifecycle

| Command | Description |
|---------|-------------|
| `/new` or `/reset` | Start a new session / reset current session |
| `/abort` | Abort an active run |

> **Note:** Other Gateway slash commands (for example, `/context`) are forwarded to the Gateway and shown as system output. See [Slash Commands reference](slash-commands-reference.md).

---

## Tool cards

When the agent calls tools, the TUI displays tool cards showing function name, arguments, and results. While tools run, partial updates stream into the same card. Toggle collapse/expand with `Ctrl+O`.

---

## Local shell execution

Prefix a line with `!` to run a shell command on the TUI host (in the current working directory):

```
! ls -la
! git status
```

- The TUI prompts **once per session** to allow local execution; declining keeps `!` disabled for the session
- Commands run in a fresh, non-interactive shell (no persistent `cd`/env)
- Local shell commands receive `OPENCLAW_SHELL=tui-local` in their environment
- Shell output is shown in the TUI but not sent to the agent
- A lone `!` is sent as a normal message; leading spaces do not trigger local exec

---

## Pickers and overlays

- **Model picker** (`Ctrl+L`): Browse available models and set a session override
- **Agent picker** (`Ctrl+G`): Switch between configured agents
- **Session picker** (`Ctrl+P`): Shows only sessions for the current agent
- **Settings** (`Ctrl+O` / `/settings`): Toggle deliver, tool output expansion, thinking visibility

---

## History and streaming

- On connect, the TUI loads the latest history (default 200 messages)
- Streaming responses update in place until finalized
- The TUI also listens to agent tool events for richer tool cards

---

## Terminal colors

- The TUI keeps assistant body text in your terminal's default foreground so dark and light terminals both stay readable
- If your terminal uses a light background and auto-detection is wrong, set `OPENCLAW_THEME=light` before launching `openclaw tui`
- To force the original dark palette, set `OPENCLAW_THEME=dark`

---

## Connection details

- The TUI registers with the Gateway as `mode: "tui"`
- Reconnects show a system message; event gaps are surfaced in the log
- When you set `--url`, the TUI does **not** fall back to config or environment credentials — pass `--token` or `--password` explicitly

---

## All CLI options

| Option | Default | Description |
|--------|---------|-------------|
| `--url <url>` | config or `ws://127.0.0.1:<port>` | Gateway WebSocket URL |
| `--token <token>` | stored device token | Gateway token (if required) |
| `--password <password>` | — | Gateway password (if using password auth) |
| `--session <key>` | `main` (or `global` when scope is global) | Session key to connect to |
| `--deliver` | off | Enable provider delivery on start |
| `--thinking <level>` | config | Override thinking level for sends |
| `--message <text>` | — | Send an initial message after connecting |
| `--timeout-ms <ms>` | `agents.defaults.timeoutSeconds` | Agent timeout in milliseconds |
| `--history-limit <n>` | `200` | Number of history entries to load |

---

## Troubleshooting

| Problem | Fix |
|---------|-----|
| TUI shows "disconnected" | Check gateway is running: `openclaw status` |
| Messages sent but no response | Enable delivery: `/deliver on` |
| Can't find agent | Verify with `openclaw status`; check agent config |
| Remote connection fails | Confirm URL and token/password; check `--url` flag |
| No agents in picker | Run `openclaw agents list`; check routing config |
| Empty session picker | You may be in global scope or have no sessions yet |
| Gateway logs | `openclaw logs --follow` in another terminal |

If you expect messages in a chat channel, enable delivery (`/deliver on` or `--deliver`).

---

## See also

- [WebChat guide](webchat-guide.md)
- [CLI reference](cli-reference.md)
- [Gateway administration](gateway-administration.md)
- [Remote access](remote-access.md)
- [Slash Commands reference](slash-commands-reference.md)
