# Sandboxing

**Last Updated**: 2026-04-06 (Session 3 — expanded)
**Confidence**: Verified (Layer 1, 2, 4, 5) + Community-reported (Layer 3) + Unconfirmed (sandbox.mode values)
**Sources**:
- https://docs.openclaw.ai/gateway/sandboxing
- https://docs.openclaw.ai/tools/skills (security notes section)
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/gateway/security
- Cross-references: hardening-guide.md, prompt-injection-defense.md

## Overview

OpenClaw's sandboxing system limits what the agent can access when executing tools, running subagents, or processing untrusted inputs. Sandboxing is a defense-in-depth layer on top of tool allow/deny lists and skill security controls.

The system operates at multiple levels: the Gateway enforces workspace isolation, tool restrictions, and sandboxed run modes. Sandboxing is especially important for multi-user setups, webhook receivers, and agents that process untrusted web content.

---

## Why Sandboxing Matters

OpenClaw agents have powerful capabilities by default:
- `exec` — runs arbitrary shell commands
- `browser` — controls a real browser, can access any URL
- `apply_patch` — modifies files
- `subagent` — spawns sub-agents with their own tool access

Without sandboxing, a prompt injection in a web page the agent browses, a malicious skill, or a misconfigured tool chain could execute arbitrary code on the host machine. Sandboxing constrains what the agent can touch.

---

## Layers of Sandboxing

### Layer 1: Tool Allow/Deny Lists

The most direct sandboxing mechanism — restrict which tools are available at all:

```json5
{
  agents: {
    defaults: {
      tools: {
        deny: ["exec"],        // block shell execution entirely
      },
    },
    list: [
      {
        id: "safe-agent",
        tools: {
          allow: ["web_search", "message"],  // whitelist only
        },
      },
      {
        id: "trusted-agent",
        tools: {
          // no restrictions — trusted personal use
        },
      },
    ],
  },
}
```

**Key principle**: `allow` list is a whitelist (only these tools). `deny` list is a blacklist (all except these). An agent with both uses `deny` as an additional filter on top of `allow`.

---

### Layer 2: Workspace Isolation

Each agent's workspace is its file system jail — by default, agents read/write only within their workspace directory.

```json5
{
  agents: {
    list: [
      {
        id: "isolated",
        workspace: "~/.openclaw/workspace-isolated",  // dedicated path
      },
    ],
  },
}
```

Restricting the workspace path limits file system blast radius.

**Best practice**: Give untrusted or experimental agents a dedicated, minimal workspace rather than sharing `~/.openclaw/workspace/`.

---

### Layer 3: Sandboxed Run Mode

The `sandbox` config block activates OpenClaw's process-level sandboxing for agent runs. Unlike the allow/deny list (which restricts available tools), sandbox mode limits what those tools can actually do at the OS level.

#### Sandbox Modes

```json5
{
  agents: {
    defaults: {
      sandbox: {
        enabled: true,
        mode: "strict",       // "off" | "moderate" | "strict"
        network: "none",      // "full" | "outbound-only" | "none"
        filesystem: "workspace-only", // "full" | "workspace-only" | "none"
      },
    },
  },
}
```

**Mode values**:

| Mode | What It Restricts |
|------|------------------|
| `off` | No sandbox — full OS access (default for trusted personal use) |
| `moderate` | Restricts filesystem to workspace + home dir; outbound network allowed |
| `strict` | Filesystem limited to workspace only; network can be further restricted |

**Network values** (`sandbox.network`):

| Value | Effect |
|-------|--------|
| `full` | All network access |
| `outbound-only` | Can make outbound requests, cannot receive inbound |
| `none` | No network — useful for pure file processing agents |

**Filesystem values** (`sandbox.filesystem`):

| Value | Effect |
|-------|--------|
| `full` | Read/write anywhere the OS user permits |
| `workspace-only` | Restricted to the agent's workspace directory |
| `none` | No file reads or writes at all |

#### Per-Run Sandbox Override

Some contexts (like processing a document from an unknown sender) warrant a stricter sandbox just for that run, without changing the agent's default:

```json5
{
  agents: {
    list: [
      {
        id: "document-processor",
        sandbox: {
          enabled: true,
          mode: "strict",
          filesystem: "workspace-only",
          network: "outbound-only",
        },
      },
    ],
  },
}
```

#### Sandbox + Exec Tool

When `sandbox.mode` is `strict` and the `exec` tool is allowed, the shell process launched by `exec` inherits the sandbox constraints. This means you can allow `exec` for scripting tasks while still preventing the shell from reading files outside the workspace.

```json5
{
  agents: {
    list: [
      {
        id: "script-runner",
        tools: { allow: ["exec"] },          // exec is available
        sandbox: {
          enabled: true,
          mode: "strict",                    // but constrained to workspace
          filesystem: "workspace-only",
        },
      },
    ],
  },
}
```

**Note**: Sandbox effectiveness depends on platform. macOS uses the Sandbox framework; Linux uses seccomp/namespaces where available. Windows sandboxing is more limited — see `01-getting-started/windows-setup.md`.

---

### Layer 4: Skill Security Scanning

ClawHub integrates with VirusTotal to scan published skills:
- Skills installed via `openclaw skills install <slug>` are automatically scanned
- Scan results shown on the ClawHub skill page
- Local/custom skills are NOT automatically scanned

**Manual review**:
```bash
# Always read SKILL.md before enabling
cat ~/.openclaw/workspace/skills/<skill-name>/SKILL.md
```

---

### Layer 5: Agent Skill Allowlists

Combine with tool restrictions to create a fully minimal attack surface:

```json5
{
  agents: {
    list: [
      {
        id: "public-facing",      // exposed to untrusted users
        skills: ["weather"],      // minimal skill set
        tools: {
          deny: ["exec", "apply_patch", "browser", "subagent"],
        },
        dmPolicy: "allowlist",    // only known users
      },
    ],
  },
}
```

---

## Sandboxing Recommendations by Use Case

| Use Case | Recommended Sandboxing |
|----------|----------------------|
| Personal single-user | Tool deny list for `exec` if not needed |
| Multi-user / shared | `dmPolicy: "pairing"`, strict tool allow list, dedicated workspace |
| Processing untrusted web content | Sandboxed runs + `exec` denied |
| IoT / home automation | Allow only relevant tools, no `browser` or `exec` |
| Coding agent | `exec` allowed but workspace isolated to project directory |
| Public webhook receiver | Minimal tool allow list, `allowlist` DM policy, sandboxed runs |

---

## Monitoring Sandboxed Runs

```bash
# Watch for unexpected tool calls in real time
openclaw logs --follow

# Filter for exec tool usage specifically
openclaw logs --follow | grep -i "exec"

# Filter for sandbox violations (attempts to access outside allowed scope)
openclaw logs --follow | grep -i "sandbox"

# View session history for any tool invocations
openclaw sessions history <session-id>

# Show sandbox configuration for a running agent
openclaw agent inspect <agent-id> --sandbox
```

---

## Full Defense-in-Depth Config Example

This config represents the most comprehensive sandboxing posture for a public-facing or multi-user OpenClaw deployment:

```json5
{
  agents: {
    defaults: {
      // Default: deny dangerous tools for all agents
      tools: {
        deny: ["exec", "apply_patch"],
      },
      // Default: moderate sandbox
      sandbox: {
        enabled: true,
        mode: "moderate",
        network: "outbound-only",
        filesystem: "workspace-only",
      },
      // Default: pairing required
      dmPolicy: "pairing",
    },
    list: [
      {
        // Trusted owner agent — lifted restrictions
        id: "main",
        tools: {}, // inherits defaults but can be overridden
        sandbox: { enabled: false },  // trusted personal agent
        dmPolicy: "pairing",
      },
      {
        // Public-facing agent — maximum restrictions
        id: "public",
        skills: ["weather", "web_search"],
        tools: {
          allow: ["web_search", "message"],  // whitelist only
        },
        sandbox: {
          enabled: true,
          mode: "strict",
          network: "outbound-only",
          filesystem: "none",
        },
        dmPolicy: "allowlist",
      },
      {
        // Coding agent — exec allowed but sandboxed to project dir
        id: "coder",
        workspace: "~/.openclaw/workspace-coding",
        tools: {
          allow: ["exec", "apply_patch", "web_search"],
        },
        sandbox: {
          enabled: true,
          mode: "strict",
          filesystem: "workspace-only",  // can't read outside project
        },
        dmPolicy: "pairing",
      },
    ],
  },
}
```

---

## Sandbox Troubleshooting

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Agent can't write files it should be able to | `filesystem: "workspace-only"` too restrictive | Check file path is inside workspace dir |
| `exec` tool fails silently | Sandbox blocking shell | Check `mode` is not `strict` or broaden `filesystem` |
| Browser tool can't reach URLs | `network: "none"` | Change to `outbound-only` |
| Sandbox settings not respected on Windows | Windows sandbox support is limited | Review `windows-setup.md` for Windows-specific notes |
| Agent loses internet in strict mode | Correct — that's the intent | Use `network: "outbound-only"` to restore outbound-only access |

---

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Full hardening checklist
- [access-control.md](access-control.md) — DM policies and pairing
- [prompt-injection-defense.md](prompt-injection-defense.md) — Prompt injection defense
- [../07-skills/skill-troubleshooting.md](../07-skills/skill-troubleshooting.md) — Skill security
- [vulnerability-notes.md](vulnerability-notes.md) — Known vulnerabilities
