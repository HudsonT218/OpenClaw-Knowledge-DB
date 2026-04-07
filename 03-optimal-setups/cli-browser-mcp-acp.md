# Browser, MCP & ACP CLI

Reference for `openclaw browser`, `openclaw mcp`, and `openclaw acp` — browser automation, MCP server/client management, and ACP bridge.

---

## `openclaw browser`

Manage OpenClaw's browser control surface: lifecycle, profiles, tabs, snapshots, screenshots, navigation, input, state emulation, and debugging.

**If `openclaw browser` is an unknown command**, check `plugins.allow` in `~/.openclaw/openclaw.json` — the bundled browser plugin must be listed explicitly when `plugins.allow` is present.

### Common Flags

| Flag | Description |
|------|-------------|
| `--url <gatewayWsUrl>` | Gateway WebSocket URL (defaults to config) |
| `--token <token>` | Gateway token (if required) |
| `--timeout <ms>` | Request timeout |
| `--expect-final` | Wait for a final Gateway response |
| `--browser-profile <name>` | Choose a browser profile (default from config) |
| `--json` | Machine-readable output (where supported) |

### Quick Start

```bash
openclaw browser profiles
openclaw browser --browser-profile openclaw start
openclaw browser --browser-profile openclaw open https://example.com
openclaw browser --browser-profile openclaw snapshot
```

### Lifecycle

```bash
openclaw browser status
openclaw browser start
openclaw browser stop
openclaw browser --browser-profile openclaw reset-profile
```

Notes:
- For `attachOnly` and remote CDP profiles, `stop` closes the active control session and clears temporary emulation overrides even when OpenClaw did not launch the browser.
- For local managed profiles, `stop` stops the spawned browser process.

---

## `openclaw mcp`

Two roles:
1. **Run OpenClaw as an MCP server** (`openclaw mcp serve`)
2. **Manage outbound MCP server definitions** OpenClaw uses as a client (`list`, `show`, `set`, `unset`)

### When to use `mcp serve`

Use `openclaw mcp serve` when:
- Codex, Claude Code, or another MCP client should talk directly to OpenClaw-backed channel conversations
- You have a local or remote OpenClaw Gateway with routed sessions
- You want one MCP server that works across OpenClaw's channel backends

Use `openclaw acp` instead when OpenClaw should **host** the coding runtime itself.

### How `mcp serve` works

```bash
openclaw mcp serve    # starts a stdio MCP server (MCP client owns the process)
```

Lifecycle:
1. MCP client spawns `openclaw mcp serve`
2. Bridge connects to Gateway over WebSocket
3. Routed sessions become MCP conversations + transcript/history tools
4. Live events are queued in memory while the bridge is connected
5. Optional: Claude push notifications when Claude channel mode is enabled

Important:
- Live queue state starts when the bridge connects (not from before)
- Older transcript history is read with `messages_read`
- Claude push notifications only exist while the MCP session is alive
- When the client disconnects, the bridge exits and the live queue is lost

### Manage Outbound MCP Servers

```bash
openclaw mcp list
openclaw mcp show <name>
openclaw mcp set <name> <config>
openclaw mcp unset <name>
```

---

## `openclaw acp`

Run the Agent Client Protocol (ACP) bridge — OpenClaw acts as an ACP server, and IDEs/clients connect to it, forwarding prompts to the Gateway.

> **Not to be confused with ACP harness sessions.** `openclaw acp` = OpenClaw *is* the ACP server. ACP harness sessions (where OpenClaw *runs* Codex/Claude Code) use `/acp spawn`. See [ACP agents guide](../06-models/acp-agents.md).

**Quick rule:**
- Editor/client wants to talk ACP to OpenClaw → `openclaw acp`
- OpenClaw should launch Codex/Claude/Gemini as an ACP harness → `/acp spawn`

### ACP Compatibility Matrix

| ACP Area | Status | Notes |
|----------|--------|-------|
| `initialize`, `newSession`, `prompt`, `cancel` | Implemented | Core bridge flow over stdio to Gateway |
| `listSessions`, slash commands | Implemented | Works against Gateway session state |
| `loadSession` | Partial | Replays user/assistant text; tool/system history not reconstructed |
| Prompt content (text, resources, images) | Partial | Text/resources flattened; images become Gateway attachments |
| Session modes | Partial | `session/set_mode` supported; broader ACP-native config still out of scope |
| Session info and usage updates | Partial | `session_info_update` and best-effort `usage_update` notifications |
| Tool streaming | Partial | `tool_call`/`tool_call_update` with raw I/O; embedded terminals not exposed |
| Per-session MCP servers (`mcpServers`) | Unsupported | Configure MCP on gateway/agent instead |
| Client filesystem methods (`fs/*`) | Unsupported | Bridge does not call ACP client filesystem methods |
| Client terminal methods (`terminal/*`) | Unsupported | Bridge does not create ACP client terminals |
| Session plans / thought streaming | Unsupported | Only output text and tool status emitted |

### Known Limitations

- `loadSession` replays stored user/assistant text history but does not reconstruct tool calls, system notices, or richer ACP event types.
- If multiple ACP clients share the same Gateway session key, event and cancel routing are best-effort. Prefer the default isolated `acp:<uuid>` sessions for clean editor-local isolation.
