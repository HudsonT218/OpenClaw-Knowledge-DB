# TUI Guide (Terminal UI)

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
```

## Core concepts

**Agents** are identified by unique slugs (e.g. `main`, `research`). The TUI connects to one agent at a time.

**Sessions** belong to specific agents and store conversation history. Session keys follow the pattern `agent:<agentId>:<sessionKey>`.

The **footer** shows the current agent, session, model, and connection state.

## Message delivery

By default, messages are sent to the Gateway but **not forwarded to providers**. Enable delivery:

```
/deliver on
```

Or start the TUI with delivery enabled:
```bash
openclaw tui --deliver
```

## Keyboard shortcuts

| Shortcut | Action |
|----------|--------|
| `Enter` | Send message |
| `Esc` | Abort active run |
| `Ctrl+L` | Open model picker |
| `Ctrl+G` | Open agent picker |
| `Ctrl+P` | Open session picker |
| `Ctrl+O` | Toggle tool card collapse |
| `Ctrl+D` | Exit TUI |

## Slash commands

### Core

| Command | Description |
|---------|-------------|
| `/help` | Show command help |
| `/status` | Show gateway and agent status |
| `/agent <slug>` | Switch to a different agent |
| `/session <key>` | Switch to a different session |
| `/model <ref>` | Change the active model |
| `/deliver on\|off` | Enable or disable provider delivery |

### Thinking and reasoning

| Command | Description |
|---------|-------------|
| `/think` | Enable thinking mode (provider-default budget) |
| `/fast` | Enable fast mode (`service_tier: auto`) |
| `/verbose` | Enable verbose/streaming output |
| `/reasoning` | Toggle reasoning token visibility |

### Session lifecycle

| Command | Description |
|---------|-------------|
| `/new` | Start a new session |
| `/reset` | Reset current session history |
| `/abort` | Abort an active run |
| `/exit` | Exit the TUI (same as `Ctrl+D`) |

## Tool cards

When the agent calls tools, the TUI displays tool cards showing function name, arguments, and results. Toggle collapse/expand with `Ctrl+O`.

## Local shell execution

Prefix a line with `!` to run a shell command on the TUI host (in the current working directory):

```
! ls -la
! git status
```

A one-time permission prompt appears per session. Shell output is injected into the TUI display but not sent to the agent.

## Pickers and overlays

The model, agent, and session pickers are keyboard-accessible overlays:

- **Model picker** (`Ctrl+L`): Browse and select from available models
- **Agent picker** (`Ctrl+G`): Switch between configured agents
- **Session picker** (`Ctrl+P`): Switch between existing sessions

## Connection and auth

The TUI connects to the Gateway WebSocket and authenticates using:
- Stored device token (default — set during onboarding)
- Explicit `--token <gateway-token>` flag
- `--url` flag for non-default Gateway addresses

## Troubleshooting

| Problem | Fix |
|---------|-----|
| TUI shows "disconnected" | Check gateway is running: `openclaw status` |
| Messages sent but no response | Enable delivery: `/deliver on` |
| Can't find agent | Verify with `openclaw status`; check agent config |
| Remote connection fails | Confirm URL and token; check SSH tunnel if needed |
| Gateway logs | `openclaw logs --follow` in another terminal |

## See also

- [WebChat guide](webchat-guide.md)
- [CLI reference](cli-reference.md)
- [Gateway administration](gateway-administration.md)
- [Remote access](remote-access.md)
