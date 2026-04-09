# Tool Development

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/plugins/building-plugins
- https://docs.openclaw.ai/tools/creating-skills
- https://docs.openclaw.ai/cli/mcp
- https://github.com/openclaw/openclaw/issues/43509

## Overview

OpenClaw has three ways to extend agent capabilities with custom tools:

1. **Skills** — Markdown files injected into the system prompt; best for instruction-only extensions (no code)
2. **Plugins** — TypeScript packages that register typed tools, channels, providers, and hooks; full code execution
3. **MCP Servers** — External processes that expose tools via the Model Context Protocol; language-agnostic

This page focuses on creating custom tools via plugins and MCP. For skill authoring, see [custom-skill-creation.md](custom-skill-creation.md).

---

## Architecture: How Tools Reach the Agent

```
Agent Session
    └── Tool Registry
         ├── Built-in tools (exec, browser, web, etc.)
         ├── Skill-injected instructions (SKILL.md)
         ├── Plugin-registered tools (TypeScript)
         └── MCP-connected tools (external server)
```

Skills inject text into the system prompt. Plugins and MCP register actual callable functions with JSON Schema definitions that the model sees as tools.

---

## Part 1: Creating Tools via Plugins

### Prerequisites

```bash
node --version   # Node 22+ required (Node 24 recommended)
npm --version
```

### Plugin Structure

Every plugin requires:

```
my-openclaw-plugin/
├── package.json           # npm manifest + openclaw field
├── openclaw.plugin.json   # plugin metadata + config schema
├── src/
│   └── index.ts           # plugin entry point
└── tsconfig.json
```

### package.json

```json
{
  "name": "openclaw-plugin-my-tools",
  "version": "1.0.0",
  "type": "module",
  "openclaw": {
    "extensions": ["dist/index.js"],
    "compat": {
      "pluginApi": "1.0"
    },
    "build": {
      "entry": "src/index.ts"
    }
  },
  "devDependencies": {
    "typescript": "^5",
    "openclaw": "latest"
  }
}
```

### openclaw.plugin.json

```json
{
  "id": "my-tools",
  "name": "My Custom Tools",
  "description": "Custom tools for my workflow",
  "configSchema": {
    "type": "object",
    "properties": {
      "apiKey": {
        "type": "string",
        "description": "API key for external service"
      }
    }
  }
}
```

### Plugin Entry Point (src/index.ts)

```typescript
import { definePluginEntry } from "openclaw/plugin-sdk/plugin-entry";
import { Type } from "openclaw/plugin-sdk/types";

export default definePluginEntry({
  id: "my-tools",
  name: "My Custom Tools",
  description: "Custom tools for my workflow",

  register(api) {
    // Register a required tool (always available)
    api.registerTool({
      name: "weather_lookup",
      description: "Look up current weather for a city",
      parameters: Type.Object({
        city: Type.String({ description: "City name" }),
        units: Type.Optional(
          Type.Union([Type.Literal("celsius"), Type.Literal("fahrenheit")]),
          { default: "celsius" }
        ),
      }),
      async execute(_id, params) {
        const result = await fetchWeather(params.city, params.units);
        return {
          content: [{ type: "text", text: JSON.stringify(result) }],
        };
      },
    });

    // Register an optional tool (requires user allow-listing)
    api.registerTool(
      {
        name: "send_notification",
        description: "Send a push notification to the user's device",
        parameters: Type.Object({
          title: Type.String(),
          body: Type.String(),
        }),
        async execute(_id, params) {
          await sendPush(params.title, params.body);
          return { content: [{ type: "text", text: "Notification sent" }] };
        },
      },
      { optional: true }
    );
  },
});
```

### Tool Permission Model

| Tool Type | Availability | User Config Required |
|-----------|-------------|---------------------|
| Required tool | Always available in every session | None |
| Optional tool | Hidden unless explicitly allowed | `tools.allow: ["tool_name"]` in agent config |

To enable an optional tool for an agent:

```json5
{
  agents: {
    defaults: {
      tools: {
        allow: ["send_notification"],
      },
    },
  },
}
```

### Hook Decision Semantics

Plugins can register hooks that intercept tool calls:

```typescript
api.registerHook("before_tool_call", async (event) => {
  if (event.toolName === "exec" && event.params.cmd.includes("rm -rf")) {
    return { block: true, reason: "Destructive command blocked" };
  }
  return { block: false }; // no decision — let it proceed
});
```

| Return Value | Effect |
|-------------|--------|
| `{ block: true }` | Terminates tool call processing |
| `{ block: false }` | No decision — pass to next handler |
| `{ requireApproval: true }` | Pauses execution, prompts user for approval |

### Plugin Capabilities Matrix

| Capability | Registration Method |
|-----------|-------------------|
| Agent tools | `api.registerTool(...)` |
| Event hooks | `api.registerHook(...)` |
| HTTP routes | `api.registerHttpRoute(...)` |
| LLM providers | `api.registerProvider(...)` |
| Messaging channels | `api.registerChannel(...)` |
| Text-to-speech | `api.registerSpeechProvider(...)` |
| Image generation | `api.registerImageGenerationProvider(...)` |
| Web search | `api.registerWebSearchProvider(...)` |

> **v2026.4.9+**: Provider plugin manifests now support `providerAuthAliases` — declare that your provider shares authentication settings with another provider. Useful when a plugin registers multiple model variants (e.g., a "fast" and "quality" variant) that use the same API key. Without `providerAuthAliases`, users must configure credentials separately for each variant.
>
> Example in `openclaw.plugin.json`:
> ```json
> { "providerAuthAliases": { "my-provider-quality": "my-provider-fast" } }
> ```

### Testing Plugins

```bash
# Install dependencies
npm install

# Run tests
npm test

# Install locally for testing
openclaw plugins install /path/to/my-openclaw-plugin

# Verify loaded
openclaw plugins list
```

### Publishing to ClawHub

```bash
# Validate before publish
openclaw plugins publish --dry-run

# Publish to ClawHub registry
openclaw plugins publish
```

After publishing, others install with:
```bash
openclaw plugins install openclaw-plugin-my-tools
```

---

## Part 2: MCP Server Integration

MCP (Model Context Protocol) is an open standard for exposing tools from any language or runtime. OpenClaw can connect to any MCP server, making its tools available to agents.

**Shipped:** v2026.3.17 — MCP server config support was added via PR #44916.

### How OpenClaw Uses MCP

OpenClaw operates as both:
- **MCP client** — connects to external MCP servers and exposes their tools to agents
- **MCP server** — exposes OpenClaw conversations and controls to external MCP clients (like Claude Code)

### Configuring MCP Servers (Client Mode)

Add MCP servers to `~/.openclaw/openclaw.json` using the top-level `mcp.servers` block:

#### Stdio Transport (local process)

```json5
{
  mcp: {
    servers: {
      "context7": {
        command: "uvx",
        args: ["context7-mcp"],
        env: {
          "CONTEXT7_API_KEY": "$CONTEXT7_API_KEY"
        },
      },
      "qmd-search": {
        command: "/usr/local/bin/qmd",
        args: ["mcp"],
        cwd: "/home/user/notes",
      },
    },
  },
}
```

#### SSE Transport (remote server)

```json5
{
  mcp: {
    servers: {
      "my-remote-tools": {
        url: "https://mcp.example.com",
        headers: {
          "Authorization": "Bearer $MCP_TOKEN"
        },
        connectionTimeoutMs: 5000,
      },
    },
  },
}
```

#### Streamable HTTP Transport

```json5
{
  mcp: {
    servers: {
      "workflow-tools": {
        url: "https://mcp.example.com/stream",
        transport: "streamable-http",
        connectionTimeoutMs: 10000,
      },
    },
  },
}
```

### MCP CLI Management

```bash
# List configured MCP servers
openclaw mcp list

# Show details for a specific server
openclaw mcp show context7

# Add/update a server programmatically
openclaw mcp set my-server '{"command": "uvx", "args": ["my-mcp-package"]}'

# Remove a server
openclaw mcp unset my-server
```

### MCP Tool Naming

Tools from MCP servers are namespaced: `mcp__<server-name>__<tool-name>`.

Example: A server named `qmd-search` with a tool `query` → available as `mcp__qmd-search__query` in agent sessions.

### OpenClaw as MCP Server (Serve Mode)

Expose OpenClaw to external MCP clients (e.g., Claude Code, Cursor):

```bash
# Serve locally
openclaw mcp serve

# Serve to remote Gateway
openclaw mcp serve --url wss://gateway-host:18789 \
  --token-file ~/.openclaw/gateway.token
```

**Exposed bridge tools:**

| Tool | Description |
|------|-------------|
| `conversations_list` | List conversations with filters |
| `conversation_get` | Get conversation by ID |
| `messages_read` | Read messages from a conversation |
| `attachments_fetch` | Fetch message attachments |
| `events_poll` / `events_wait` | Live event stream |
| `messages_send` | Send a message to an agent |
| `permissions_list_open` | List pending permission requests |
| `permissions_respond` | Respond to a permission request |

### Client Config for MCP Serve

Add to your Claude Code / Cursor `mcp.json`:

```json
{
  "mcpServers": {
    "openclaw": {
      "command": "openclaw",
      "args": ["mcp", "serve",
        "--url", "wss://my-gateway:18789",
        "--token-file", "/path/to/token"
      ]
    }
  }
}
```

### Supported MCP Event Types

The live event queue supports:
- `message` — new chat message
- `exec_approval_requested` / `exec_approval_resolved`
- `plugin_approval_requested` / `plugin_approval_resolved`
- `claude_permission_request`

> **Important:** The event queue is live-only. It starts fresh when the MCP bridge connects — no historical event replay.

---

## Choosing Between Skills, Plugins, and MCP

| Approach | When to Use | Pros | Cons |
|---------|------------|------|------|
| **Skill (SKILL.md)** | Instruction-only extensions; prompt engineering | No code required; instant | No actual tool calls; prompt injection risk |
| **Plugin (TypeScript)** | Full tool registration; custom channels/providers | Full SDK access; type-safe | Requires TypeScript; needs build step |
| **MCP Server** | Reuse tools from other ecosystems; multi-language | Language-agnostic; ecosystem-wide | External process dependency; network latency for remote |

---

## Related Topics

- [custom-skill-creation.md](custom-skill-creation.md) — Writing SKILL.md files
- [../03-optimal-setups/plugin-system.md](../03-optimal-setups/plugin-system.md) — Plugin installation and management
- [skill-development-workflow.md](skill-development-workflow.md) — Full development lifecycle
- [../09-faq/api-reference.md](../09-faq/api-reference.md) — Gateway REST and WebSocket API
