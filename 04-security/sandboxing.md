# Sandboxing

**Last Updated**: 2026-04-09 (Cycle 17 — corrected Layer 3 sandbox config fields throughout; old mode/network/filesystem fields were wrong; canonical fields are mode/scope/backend/workspaceAccess)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/sandboxing (primary — live scrape 2026-04-08)
- https://docs.openclaw.ai/install/docker
- https://docs.openclaw.ai/gateway/security
- https://aicybr.com/blog/openclaw-guide

## Overview

OpenClaw's sandbox system isolates agent tool execution (shell, file operations, browser) without containerizing the entire gateway. Sandboxing is defense-in-depth against prompt injection, malicious skills, and runaway automation.

The system has four primary configuration axes: **mode**, **scope**, **backend**, and **workspace access** — plus Docker-specific and browser-specific sub-settings. Per-agent overrides are fully supported.

> **Important**: Tool `deny` lists take precedence over sandbox rules — a denied tool stays blocked regardless of sandbox. Sandboxing constrains execution scope *for tools that are allowed*.

---

## Why Sandboxing Matters

OpenClaw agents have powerful capabilities:
- `exec` — runs arbitrary shell commands
- `browser` — controls a real browser
- `apply_patch` — modifies files
- `subagent` — spawns sub-agents with their own tool access

Without sandboxing, a prompt injection in a web page, a malicious skill, or a misconfigured tool chain could execute arbitrary code on the host machine. Sandboxing constrains what the agent can touch even when tools are permitted.

---

## Verified Sandbox Configuration Reference (from Official Docs)

This section reflects the actual `sandbox` configuration block as documented at `docs.openclaw.ai/gateway/sandboxing`. The "Layer 3" section below used inferred mode/network/filesystem fields that do not match the official API — the canonical fields are documented here.

### Mode (`sandbox.mode`)

| Value | Behavior |
|-------|----------|
| `"off"` | Sandboxing disabled entirely |
| `"non-main"` | Sandbox non-main sessions only (default) |
| `"all"` | Every session runs in a sandbox |

### Scope (`sandbox.scope`)

| Value | Behavior |
|-------|----------|
| `"agent"` | One container per agent (default) |
| `"session"` | One container per session |
| `"shared"` | Single container for all sandboxed sessions |

### Backend (`sandbox.backend`)

| Value | Description |
|-------|-------------|
| `"docker"` | Local Docker-backed sandbox (default) |
| `"ssh"` | Remote SSH-backed sandbox |
| `"openshell"` | OpenShell-managed sandbox |

### Workspace Access (`sandbox.workspaceAccess`)

| Value | Behavior |
|-------|----------|
| `"none"` | Tools use isolated sandbox workspace at `~/.openclaw/sandboxes` (default) |
| `"ro"` | Agent workspace mounted read-only at `/agent` |
| `"rw"` | Agent workspace mounted read/write at `/workspace` |

### Docker-Specific Settings (`sandbox.docker.*`)

| Key | Default | Description |
|-----|---------|-------------|
| `network` | `none` | Docker network name; `"none"` = fully isolated |
| `binds` | `[]` | Bind mounts: `"host:container:mode"` format |
| `setupCommand` | `null` | Shell command run once after container creation |
| `image` | `"openclaw-sandbox:bookworm-slim"` | Docker image |

**Security-blocked bind sources** (OpenClaw refuses these):
`/etc`, `/proc`, `/sys`, `~/.ssh`, credential directories

**Available images**:
- `openclaw-sandbox:bookworm-slim` — minimal default
- `openclaw-sandbox-common:bookworm-slim` — includes curl, jq, nodejs, python3, git
- Browser image via `scripts/sandbox-browser-setup.sh`

### SSH Backend Settings (`sandbox.ssh.*`)

| Key | Description |
|-----|-------------|
| `target` | SSH connection string, e.g. `"user@host:22"` |
| `workspaceRoot` | Remote path for sandbox workspaces |
| `strictHostKeyChecking` | Boolean host key verification |
| `identityFile` / `identityData` | Auth credentials |
| `certificateFile` / `knownHostsFile` | Optional cert/known hosts |

### Browser Sandboxing (`sandbox.browser.*`)

| Key | Default | Description |
|-----|---------|-------------|
| `autoStart` | `true` | Enable automatic browser startup |
| `network` | `"openclaw-sandbox-browser"` | Docker network for browser container |
| `cdpSourceRange` | — | CIDR allowlist restricting CDP ingress |
| `allowHostControl` | — | Permit sandboxed sessions to target host browser |

### Verified Minimal Config Example

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",     // default: sandbox sub-agents only
        scope: "agent",       // one container per agent
        backend: "docker",
        workspaceAccess: "none"  // isolated sandbox workspace
      }
    }
  }
}
```

### Full Strict Config Example

```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "all",
        scope: "session",
        workspaceAccess: "ro",
        docker: {
          network: "openclaw-net",
          image: "openclaw-sandbox-common:bookworm-slim",
          binds: ["/home/user/projects:/projects:ro"]
        }
      }
    },
    list: [
      {
        id: "dev-agent",
        sandbox: {
          workspaceAccess: "rw",
          docker: { binds: ["/home/user/src:/src:rw"] }
        }
      }
    ]
  }
}
```

### Building Sandbox Images

```bash
bash scripts/sandbox-setup.sh          # minimal
bash scripts/sandbox-common-setup.sh   # common tools
bash scripts/sandbox-browser-setup.sh  # browser-capable
```

---

## Layers of Sandboxing

The sections below describe OpenClaw's full defense-in-depth stack, of which the sandbox backend is one layer.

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

#### Sandbox Configuration

Use the four canonical axes documented in the verified reference above. Examples:

**Sandbox non-main sessions with read-only workspace access (common default)**:
```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "non-main",         // "off" | "non-main" | "all"
        scope: "agent",           // "agent" | "session" | "shared"
        backend: "docker",        // "docker" | "ssh" | "openshell"
        workspaceAccess: "ro",    // "none" | "ro" | "rw"
      },
    },
  },
}
```

**Sandbox all sessions with network isolation**:
```json5
{
  agents: {
    defaults: {
      sandbox: {
        mode: "all",
        workspaceAccess: "none",
        docker: {
          network: "none",        // fully isolated — no network
        },
      },
    },
  },
}
```

#### Per-Agent Sandbox Override

Some agents warrant a stricter or more permissive sandbox than the default. Override per-agent:

```json5
{
  agents: {
    list: [
      {
        id: "document-processor",
        sandbox: {
          mode: "all",
          workspaceAccess: "ro",
          docker: { network: "none" },
        },
      },
    ],
  },
}
```

#### Sandbox + Exec Tool

When `sandbox.mode` is `"all"` and the `exec` tool is allowed, the shell process launched by `exec` runs inside the sandbox container. This lets you allow `exec` for scripting tasks while still limiting filesystem reach to the mounted workspace.

```json5
{
  agents: {
    list: [
      {
        id: "script-runner",
        tools: { allow: ["exec"] },          // exec is available
        sandbox: {
          mode: "all",
          workspaceAccess: "rw",             // script can write to workspace
          docker: { network: "none" },       // no outbound network
        },
      },
    ],
  },
}
```

**Note**: Sandbox requires Docker (or SSH/OpenShell backend). macOS/Linux are fully supported. Windows requires Docker Desktop with WSL2. See `01-getting-started/windows-setup.md`.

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
      // Default: sandbox non-main sessions with docker backend
      sandbox: {
        mode: "non-main",
        scope: "agent",
        backend: "docker",
        workspaceAccess: "none",
      },
      // Default: pairing required
      dmPolicy: "pairing",
    },
    list: [
      {
        // Trusted owner agent — lifted restrictions
        id: "main",
        tools: {}, // inherits defaults but can be overridden
        sandbox: { mode: "off" },  // trusted personal agent — no sandboxing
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
          mode: "all",
          workspaceAccess: "none",
          docker: { network: "none" },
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
          mode: "all",
          workspaceAccess: "rw",   // workspace is the coding directory
          docker: { network: "none" },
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
| Agent can't write files it should be able to | `workspaceAccess: "none"` or `"ro"` | Use `workspaceAccess: "rw"` and verify workspace path |
| `exec` tool fails silently | Docker container not running or backend error | Check `docker ps` and `openclaw logs --follow` |
| Browser tool can't reach URLs | `sandbox.docker.network: "none"` | Change to a Docker network name or remove network restriction |
| Sandbox settings not respected on Windows | Docker Desktop / WSL2 required | Review `windows-setup.md` for Docker setup notes |
| Agent loses network in sandbox | Correct — `docker.network: "none"` isolates completely | Use a named Docker network to allow selective outbound access |

---

## Related Topics
- [hardening-guide.md](hardening-guide.md) — Full hardening checklist
- [access-control.md](access-control.md) — DM policies and pairing
- [prompt-injection-defense.md](prompt-injection-defense.md) — Prompt injection defense
- [../03-optimal-setups/config-schema-reference.md](../03-optimal-setups/config-schema-reference.md) — Sandbox config axes in schema context
- [../01-getting-started/windows-setup.md](../01-getting-started/windows-setup.md) — Docker Desktop / WSL2 setup for Windows sandbox
- [../07-skills/skill-troubleshooting.md](../07-skills/skill-troubleshooting.md) — Skill security
- [vulnerability-notes.md](vulnerability-notes.md) — Known vulnerabilities
