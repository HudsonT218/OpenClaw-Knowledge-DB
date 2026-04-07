# MCP Integration via mcporter

**Last Updated**: 2026-04-07 (Session 10 — new document)
**Confidence**: Verified
**Sources**:
- https://raw.githubusercontent.com/openclaw/openclaw/main/VISION.md (official project vision)
- https://github.com/steipete/mcporter (mcporter GitHub README)

## Overview

OpenClaw supports the [Model Context Protocol (MCP)](https://modelcontextprotocol.io) through **mcporter** — an external bridge that keeps MCP integration flexible and decoupled from core runtime.

This is by design: OpenClaw's VISION.md explicitly states that first-class MCP runtime will not be merged into core while mcporter provides the integration path.

**mcporter repository**: https://github.com/steipete/mcporter (3.8k stars)

---

## Why a Bridge Instead of Native MCP?

From the official OpenClaw VISION.md:

> OpenClaw supports MCP through `mcporter`: https://github.com/steipete/mcporter
>
> This keeps MCP integration flexible and decoupled from core runtime:
> - add or change MCP servers without restarting the gateway
> - keep core tool/context surface lean
> - reduce MCP churn impact on core stability and security

The bridge model also means you can use any MCP server that mcporter supports without any OpenClaw changes — including servers that emerge after OpenClaw's last release.

---

## What is mcporter?

mcporter is a TypeScript runtime, CLI, and code-generation toolkit for the Model Context Protocol. Key capabilities:

- **Zero-config discovery**: auto-discovers MCP servers configured in Cursor, Claude Code/Desktop, Codex, Windsurf, OpenCode, and VS Code
- **One-command CLI generation**: turns any MCP server into a ready-to-run CLI
- **Typed tool clients**: emits TypeScript `.d.ts` interfaces for MCP server tools
- **Ergonomic API**: `createServerProxy()` exposes tools as camelCase methods
- **OAuth and stdio support**: handles HTTP, SSE, and stdio transports uniformly
- **Ad-hoc connections**: connect to any MCP endpoint without editing config

---

## Quick Start

Install mcporter globally:
```bash
npm install -g mcporter
# or use npx without installing:
npx mcporter list
```

### List available MCP servers
```bash
npx mcporter list                          # all configured servers
npx mcporter list context7                 # single server with tools
npx mcporter list context7 --schema       # full schema
npx mcporter list https://mcp.linear.app/mcp --all-parameters  # direct URL
```

### Call MCP tools
```bash
# Colon-delimited (shell-friendly)
npx mcporter call linear.create_comment issueId:ENG-123 body:'Looks good!'

# Function-call style
npx mcporter call 'linear.create_comment(issueId: "ENG-123", body: "Looks good!")'
```

---

## Using mcporter with OpenClaw

OpenClaw can invoke MCP tools through mcporter in two ways:

### 1. Via exec tool (shell invocation)

With `exec` enabled, OpenClaw can call `mcporter` as a CLI command:

```bash
# The agent can run:
mcporter call context7.resolve-library-id libraryName:react
mcporter call linear.list_issues query:"open bugs"
```

**Config to allow mcporter exec**:
```json5
{
  tools: {
    exec: {
      approvals: {
        allowlist: [
          { match: "mcporter call *", agent: "main" },
        ],
      },
    },
  },
}
```

### 2. Via `/mcp` slash command

OpenClaw has a `/mcp` slash command for managing MCP connections. See [slash-commands-reference.md](slash-commands-reference.md) for full details.

---

## mcporter Configuration

mcporter uses its own config file: `~/.mcporter/mcporter.json` (or `config/mcporter.json` in a project directory).

It auto-imports configurations from:
- Claude Code / Claude Desktop (`~/.claude/claude_desktop_config.json`)
- Cursor (`~/.cursor/mcp_config.json`)
- Codex / OpenCode
- VS Code / Windsurf

### Example mcporter.json
```json
{
  "mcpServers": {
    "context7": {
      "type": "http",
      "url": "https://mcp.context7.com/mcp"
    },
    "linear": {
      "type": "http",
      "url": "https://mcp.linear.app/mcp"
    },
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
    }
  }
}
```

---

## Common MCP Servers

Popular MCP servers that work with mcporter:

| Server | Type | Use Case |
|--------|------|---------|
| `context7` | HTTP | Up-to-date library docs |
| `linear` | HTTP (OAuth) | Issue tracking |
| `vercel` | HTTP (OAuth) | Deployments |
| `github` | HTTP (OAuth) | GitHub operations |
| `filesystem` | stdio | Local file access |
| `sqlite` | stdio | Local database queries |
| `brave-search` | HTTP | Web search |

### Authenticate OAuth servers
```bash
mcporter auth https://mcp.linear.app/mcp    # opens browser for OAuth
mcporter auth https://mcp.vercel.com/mcp
```

---

## OpenClaw + mcporter Integration Patterns

### Pattern 1: Research agent with MCP web search

`HEARTBEAT.md`:
```markdown
## Daily research (weekday mornings)
- Use mcporter to call brave-search for today's AI news
- Summarize top 3 stories and save to workspace
```

### Pattern 2: Code agent with context7 docs

`SKILL.md`:
```markdown
When the user asks about a library, use `mcporter call context7.resolve-library-id` to get the current library ID, then `mcporter call context7.get-library-docs` for up-to-date documentation.
```

### Pattern 3: Project management integration

```json5
{
  cron: {
    jobs: [
      {
        id: "linear-standup",
        schedule: "0 9 * * 1-5",   // weekday 9am
        agent: "work",
        prompt: "Use mcporter to list my open Linear issues (linear.list_issues). Summarize what I should focus on today.",
      },
    ],
  },
}
```

---

## Troubleshooting

### mcporter not found
```bash
# Check if installed globally:
which mcporter

# Install globally:
npm install -g mcporter

# Or use npx:
openclaw config set tools.exec.env.PATH "$(npm root -g)/.bin:$PATH"
```

### OAuth server requires browser auth
```bash
mcporter auth https://mcp.server.com/mcp
# Follow the browser prompts; tokens stored in ~/.mcporter/
```

### Server not discovered
```bash
# Check what mcporter can see:
mcporter list --verbose

# Add manually to ~/.mcporter/mcporter.json
```

### Exec tool not allowing mcporter calls
Check your [exec approvals config](../04-security/exec-tool-and-approvals.md) — you may need to add `mcporter` to the safe bins or allowlist.

---

## Project Roadmap Note

From VISION.md — what OpenClaw will NOT merge (for now):
> "First-class MCP runtime in core when `mcporter` already provides the integration path"

This means the bridge approach via mcporter is the **official and long-term** path for MCP support. If an MCP server or feature mcporter doesn't support, the recommendation is to open an issue on the mcporter repository.

---

## Related

- [slash-commands-reference.md](slash-commands-reference.md) — `/mcp` command reference
- [exec-tool-and-approvals.md](../04-security/exec-tool-and-approvals.md) — Exec tool authorization
- [tools-reference.md](tools-reference.md) — All built-in tools
- [lobster-workflows.md](lobster-workflows.md) — Workflow automation
