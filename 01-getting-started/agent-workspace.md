# Agent Workspace

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/agent-workspace.md

---

## Overview

The workspace is the agent's home directory — the working directory used for file tools and workspace context. Think of it as the agent's persistent memory folder: bootstrap files that load every session, memory logs, skills, and canvas files all live here.

> **Important:** The workspace is the **default cwd**, not a hard sandbox. Tools resolve relative paths against the workspace, but absolute paths can still reach elsewhere on the host unless sandboxing is enabled. If you need isolation, enable `agents.defaults.sandbox`.

---

## Default Location

| Condition | Default Path |
|-----------|-------------|
| Default profile | `~/.openclaw/workspace` |
| Non-default profile (`OPENCLAW_PROFILE` set) | `~/.openclaw/workspace-<profile>` |

**Override in config:**
```json5
{
  agent: {
    workspace: "~/.openclaw/workspace",
  },
}
```

`openclaw onboard`, `openclaw configure`, or `openclaw setup` create the workspace and seed bootstrap files if missing.

**Disable auto-seeding** (if you manage files yourself):
```json5
{ agent: { skipBootstrap: true } }
```

---

## Workspace File Map

| File | Loaded | Purpose |
|------|--------|---------|
| `AGENTS.md` | Every session | Operating instructions, rules, and priorities |
| `SOUL.md` | Every session | Persona, tone, and boundaries — see [SOUL.md guide](persona-files.md) |
| `USER.md` | Every session | Who the user is and how to address them |
| `IDENTITY.md` | Every session | Agent name, vibe, and emoji |
| `TOOLS.md` | Every session | Notes about local tools and conventions (guidance only, does not control tool availability) |
| `HEARTBEAT.md` | Heartbeat runs | Tiny checklist for scheduled heartbeat runs (keep short!) |
| `BOOT.md` | Gateway restart | Startup checklist executed on gateway restart when internal hooks are enabled |
| `BOOTSTRAP.md` | First run only | One-time first-run ritual (delete after completion) |
| `memory/YYYY-MM-DD.md` | On demand | Daily memory log (one file per day) |
| `MEMORY.md` | Optional/manual | Curated long-term memory (load in main private session only) |
| `skills/` | On demand | Workspace-specific skills (highest precedence) |
| `canvas/` | On demand | Canvas UI files (e.g., `canvas/index.html`) |

### Bootstrap file limits

- Per-file: `agents.defaults.bootstrapMaxChars` (default: 20,000 chars)
- Total across all files: `agents.defaults.bootstrapTotalMaxChars` (default: 150,000 chars)
- `memory/*.md` files are **not** auto-injected — accessed on demand via memory tools

If a bootstrap file is missing, OpenClaw injects a "missing file" marker and continues.

---

## What is NOT in the Workspace

These live under `~/.openclaw/` and should **not** be committed to the workspace repo:

| Path | Content |
|------|---------|
| `~/.openclaw/openclaw.json` | Config |
| `~/.openclaw/agents/<id>/agent/auth-profiles.json` | Model auth profiles (OAuth + API keys) |
| `~/.openclaw/credentials/` | Channel/provider state |
| `~/.openclaw/agents/<id>/sessions/` | Session transcripts + metadata |
| `~/.openclaw/skills/` | Managed skills |

---

## Git Backup (Recommended)

Treat the workspace as private memory. Put it in a **private** git repo.

### Initialize

Brand-new workspaces are auto-initialized if git is installed. If not:

```bash
cd ~/.openclaw/workspace
git init
git add AGENTS.md SOUL.md TOOLS.md IDENTITY.md USER.md HEARTBEAT.md memory/
git commit -m "Add agent workspace"
```

### Add a private remote

**GitHub CLI (easiest):**
```bash
gh auth login
gh repo create openclaw-workspace --private --source . --remote origin --push
```

**Manual (GitHub or GitLab):**
1. Create a new **private** repository (do NOT initialize with a README)
2. Copy the HTTPS URL
3. Add remote and push:
```bash
git branch -M main
git remote add origin <https-url>
git push -u origin main
```

### Ongoing updates

```bash
git add .
git commit -m "Update memory"
git push
```

### Suggested .gitignore

```gitignore
.DS_Store
.env
**/*.key
**/*.pem
**/secrets*
```

---

## Security: Do Not Commit Secrets

Even in a private repo, avoid storing in the workspace:
- API keys, OAuth tokens, passwords, or private credentials
- Anything from `~/.openclaw/`
- Raw chat dumps or sensitive attachments

Use placeholders and keep real secrets in a password manager, environment variables, or `~/.openclaw/`.

---

## Moving to a New Machine

1. Clone the repo to the desired path (default: `~/.openclaw/workspace`)
2. Set `agents.defaults.workspace` to that path in `~/.openclaw/openclaw.json`
3. Run `openclaw setup --workspace <path>` to seed any missing files
4. Copy `~/.openclaw/agents/<agentId>/sessions/` from the old machine separately (if needed)

---

## Multiple Agents / Per-Agent Workspaces

Multi-agent setups can use different workspaces per agent:

```json5
{
  agents: {
    list: [
      { id: "main", workspace: "~/.openclaw/workspace" },
      { id: "work", workspace: "~/.openclaw/workspace-work" },
    ],
  },
}
```

When sandboxing is enabled and `workspaceAccess` is not `"rw"`, tools operate inside a sandbox workspace under `~/.openclaw/sandboxes` instead.

---

## Extra Workspace Folders Warning

Older installs may have created `~/openclaw`. `openclaw doctor` warns about extra workspace directories. Keep a single active workspace to avoid auth or state drift.

---

## Related

- [Persona Files](persona-files.md) — SOUL.md, AGENTS.md, USER.md format and examples
- [Heartbeat Configuration](../03-optimal-setups/heartbeat-configuration.md) — HEARTBEAT.md
- [Migration and Backup](migration-and-backup.md) — moving workspaces
- [Multi-Agent Patterns](../06-models/multi-agent-patterns.md) — per-agent workspace setups
- [Sandboxing](../04-security/sandboxing.md) — workspace access in sandboxed environments
