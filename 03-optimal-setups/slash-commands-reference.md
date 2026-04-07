# Slash Commands Reference

**Last Updated**: 2026-04-07 (Session 9 — full slash command reference from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/slash-commands

---

## Overview

Slash commands let you control OpenClaw's behavior directly from chat. Commands are handled by the Gateway and must be sent as a standalone message starting with `/`. There are two related systems: **commands** (standalone `/...` messages) and **directives** (inline hints that modify behavior).

---

## Command vs Directive Distinction

**Commands** are standalone messages:
- `/reset`, `/compact`, `/status`, `/help`, etc.
- Processed by the Gateway, not passed to the model.

**Directives** are embedded in messages:
- `/think`, `/fast`, `/verbose`, `/reasoning`, `/elevated`, `/exec`, `/model`, `/queue`
- In **normal chat messages** (with other text): treated as "inline hints", do NOT persist session settings.
- In **directive-only messages** (only directives, no other text): persist to session + reply with acknowledgement.
- Only applied for **authorized senders**. Unauthorized senders see directives treated as plain text.

**Inline shortcuts** (allowlisted/authorized senders only — stripped before model sees message):
- `/help`, `/commands`, `/status`, `/whoami` (`/id`)

---

## Config

```json5
{
  commands: {
    native: "auto",           // register native commands (Discord/Telegram: on; Slack: off)
    nativeSkills: "auto",     // register skill commands natively
    text: true,               // parse /... in chat messages (default: true)
    bash: false,              // enable ! <cmd> host shell commands
    bashForegroundMs: 2000,   // how long before bash switches to background
    config: false,            // enable /config (reads/writes openclaw.json)
    mcp: false,               // enable /mcp (reads/writes MCP config)
    plugins: false,           // enable /plugins
    debug: false,             // enable /debug (runtime-only overrides)
    restart: true,            // enable /restart (set false to disable)
    allowFrom: {
      "*": ["user1"],
      discord: ["user:123"],
    },
    useAccessGroups: true,    // enforce allowlists when allowFrom not set
  },
}
```

**Key config notes:**
- `commands.text` — On surfaces without native commands (WhatsApp/WebChat/Signal/iMessage/Google Chat/Microsoft Teams), text commands still work even if set to `false`.
- `commands.native: false` clears previously registered commands on Discord/Telegram at startup.
- `commands.allowFrom` overrides all channel allowlists/pairing when set — only its entries can issue commands.
- `commands.bash: true` requires `tools.elevated` allowlists too.

---

## Full Command List

### Text + Native Commands (when enabled)

| Command | Description |
|---------|-------------|
| `/help` | Show help |
| `/commands` | List available commands |
| `/tools [compact\|verbose]` | Show what tools this agent can use right now; `verbose` adds descriptions |
| `/skill <name> [input]` | Run a skill by name |
| `/status` | Show current status + provider usage/quota when available |
| `/tasks` | List background tasks for current session |
| `/allowlist` | List/add/remove allowlist entries (requires `commands.config: true`) |
| `/approve <id> <decision>` | Resolve exec approval prompts |
| `/context [list\|detail\|json]` | Show context; `detail` includes per-file, per-tool, per-skill, system prompt sizes |
| `/btw <question>` | Ephemeral side question — doesn't change session context, not written to transcript |
| `/export-session [path]` | Export current session to HTML (alias: `/export`) |
| `/whoami` | Show your sender id (alias: `/id`) |
| `/session idle <duration\|off>` | Manage inactivity auto-unfocus for focused thread bindings |
| `/session max-age <duration\|off>` | Manage hard max-age auto-unfocus for focused thread bindings |
| `/subagents list\|kill\|log\|info\|send\|steer\|spawn` | Inspect/control sub-agents for current session |
| `/acp spawn\|cancel\|steer\|close\|status\|set-mode\|set\|cwd\|permissions\|timeout\|model\|reset-options\|doctor\|install\|sessions` | Control ACP runtime sessions |
| `/agents` | List thread-bound agents for this session |
| `/focus <target>` | Discord: bind this thread to a session/subagent target |
| `/unfocus` | Discord: remove current thread binding |
| `/kill <id\|#\|all>` | Immediately abort one or all running sub-agents (no confirmation) |
| `/steer <id\|#> <message>` | Steer a running sub-agent immediately |
| `/tell <id\|#> <message>` | Alias for `/steer` |
| `/config show\|get\|set\|unset` | Persist config to disk, owner-only; requires `commands.config: true` |
| `/mcp show\|get\|set\|unset` | Manage MCP server config, owner-only; requires `commands.mcp: true` |
| `/plugins list\|show\|get\|install\|enable\|disable` | Inspect/install/toggle plugins; owner-only for writes; requires `commands.plugins: true` |
| `/debug show\|set\|unset\|reset` | Runtime-only config overrides, owner-only; requires `commands.debug: true` |
| `/usage off\|tokens\|full\|cost` | Per-response usage footer or local cost summary |
| `/tts off\|always\|inbound\|tagged\|status\|provider\|limit\|summary\|audio` | Control TTS |
| `/stop` | Stop current run |
| `/restart` | Restart gateway |
| `/dock-telegram` | Switch replies to Telegram |
| `/dock-discord` | Switch replies to Discord |
| `/dock-slack` | Switch replies to Slack |
| `/activation mention\|always` | Groups only |
| `/send on\|off\|inherit` | Owner-only |
| `/reset` or `/new [model]` | Reset session; optional model hint |

### Directives (persist when sent alone, inline hints when mixed with text)

| Directive | Description |
|-----------|-------------|
| `/think <off\|minimal\|low\|medium\|high\|xhigh>` | Set thinking level (aliases: `/thinking`, `/t`) |
| `/fast status\|on\|off` | Toggle fast mode; omit arg to show current state |
| `/verbose on\|full\|off` | Set verbose level (alias: `/v`) |
| `/reasoning on\|off\|stream` | Toggle reasoning visibility (alias: `/reason`) |
| `/elevated on\|off\|ask\|full` | Elevated mode (alias: `/elev`; `full` skips exec approvals) |
| `/exec host=<auto\|sandbox\|gateway\|node> security=<deny\|allowlist\|full> ask=<off\|on-miss\|always> node=<id>` | Override exec routing for session |
| `/model <name>` | Select model (alias: `/models`; or `/<alias>`) |
| `/queue <mode>` | Set queue mode (e.g. `debounce:2s cap:25 drop:summarize`) |
| `/dreaming [on\|off\|status\|help]` | Toggle global dreaming |

### Text-Only Commands

| Command | Description |
|---------|-------------|
| `/compact [instructions]` | Manually compact context; optional instructions |
| `! <command>` | Run host shell command (one at a time; use `!poll`/`!stop` for long jobs) |
| `!poll` | Check output/status of running bash job |
| `!stop` | Stop running bash job |

---

## `/tools` Command Details

`/tools` answers a **runtime question**: what can this agent actually use right now in this conversation?

- Default: compact output for quick scanning.
- `/tools verbose`: adds short descriptions.
- Results are session-scoped — changing agent, channel, thread, sender authorization, or model changes the output.
- Includes core tools, plugin tools, and channel-owned tools.

---

## `/model` Selection

```
/model              # show numbered picker
/model list         # same as /model
/model 3            # select by number from picker
/model openai/gpt-5.4
/model opus@anthropic:default
/model status       # detailed view with endpoint + API mode
```

- On Discord, `/model` opens an interactive picker with provider and model dropdowns.
- `/model <#>` prefers the current provider when possible.
- Persists the new session model immediately.
- Live switch: if a run is active, marks a pending switch and restarts at a clean retry point.

---

## `/debug` Overrides

Runtime-only config overrides (not written to disk). Owner-only, requires `commands.debug: true`.

```
/debug show
/debug set messages.responsePrefix="[openclaw]"
/debug set channels.whatsapp.allowFrom=["+1555","+4477"]
/debug unset messages.responsePrefix
/debug reset
```

---

## `/config` Updates

Persists to on-disk `openclaw.json`. Owner-only, requires `commands.config: true`. Config is validated before write.

```
/config show
/config show messages.responsePrefix
/config get messages.responsePrefix
/config set messages.responsePrefix="[openclaw]"
/config unset messages.responsePrefix
```

---

## `/mcp` Management

Manages OpenClaw-managed MCP server definitions under `mcp.servers`. Owner-only, requires `commands.mcp: true`.

```
/mcp show
/mcp show context7
/mcp set context7={"command":"uvx","args":["context7-mcp"]}
/mcp unset context7
```

---

## `/plugins` Management

Inspect and toggle plugins. Owner-only for writes, requires `commands.plugins: true`.

```
/plugins
/plugins list
/plugin show context7
/plugins enable context7
/plugins disable context7
```

`/plugin install <spec>` accepts: local path/archive, npm package, or `clawhub:<pkg>`. After enable/disable, restart the Gateway to apply.

---

## Skill Commands

User-invocable skills are exposed as slash commands. Names are sanitized to `a-z0-9_` (max 32 chars); collisions get numeric suffixes (`_2`, etc.).

- `/skill <name> [input]` — run a skill by name (useful when native command limits apply).
- Skills can declare `command-dispatch: tool` to route directly to a tool (deterministic, no model involved).
- Example: `/prose` runs the OpenProse plugin.

---

## Surface Notes

| Surface | Behavior |
|---------|----------|
| Discord | Native slash commands registered automatically; `/vc join\|leave\|status` for voice |
| Telegram | Native commands with button menus for choices |
| Slack | Needs manual slash command creation; register `/agentstatus` (not `/status`) — Slack reserves `/status` |
| WhatsApp/Signal/iMessage/Google Chat/Teams | Text commands only (no native slash commands) |

**Session scoping for native commands:**
- Discord: `agent:<agentId>:discord:slash:<userId>`
- Slack: `agent:<agentId>:slack:slash:<userId>` (prefix configurable via `channels.slack.slashCommand.sessionPrefix`)
- Telegram: `telegram:slash:<userId>` (targets the chat session)

---

## Usage Surfaces

- **Provider usage/quota** (e.g., "Claude 80% left") appears in `/status` when usage tracking is enabled.
- **Per-response tokens/cost** is controlled by `/usage off|tokens|full` (appended to normal replies).
- **Cost summary**: `/usage cost` prints a local summary from session logs.
- For full provider usage breakdown: `openclaw status --usage`.

---

## General Notes

- Commands accept an optional `:` between the command and args (e.g., `/think: high`, `/help:`).
- **Fast path:** command-only messages from allowlisted senders bypass queue + model.
- **Group mention gating:** command-only messages from allowlisted senders bypass mention requirements.
- **Unauthorized messages:** command-only messages are silently ignored; inline `/...` tokens treated as plain text.
- `/verbose` and `/reasoning` are risky in group settings — they may reveal internal reasoning. Leave off in group chats.
- `/fast on|off` persists a session override; use the Sessions UI `inherit` option to clear it.

---

## Related

- [Thinking Levels](../10-tips-and-tricks/hidden-features.md) — `/think` levels
- [Exec Tool](../04-security/exec-tool-and-approvals.md) — `/exec` directive
- [BTW Side Questions](tools-reference.md) — `/btw` detail
- [OpenProse](../07-skills/openprose.md) — `/prose` command
- [ACP Agents](../06-models/acp-agents.md) — `/acp` commands
