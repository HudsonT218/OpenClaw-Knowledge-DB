# Workspace Management

**Last Updated**: 2026-04-08
**Confidence**: Verified (file paths, config keys) + Community-reported (organization patterns)
**Sources**:
- https://docs.openclaw.ai/gateway/configuration
- https://docs.openclaw.ai/concepts/multi-agent
- https://docs.openclaw.ai/help/faq

## Overview

The workspace is the filesystem home for an OpenClaw agent. It contains the agent's persona definition, memory files, notes, task lists, and any files the agent creates or reads. Thoughtful workspace organization makes the agent more effective and keeps storage manageable.

---

## Default Workspace Structure

```
~/.openclaw/workspace/         # Default agent workspace
  SOUL.md                      # Agent persona and instructions
  USER.md                      # User profile (who the agent is working for)
  AGENTS.md                    # Multi-agent coordination notes (optional)
  HEARTBEAT.md                 # Heartbeat tasks and scheduled jobs
  notes/                       # Agent-created notes and memory
  tasks/                       # Task lists and project tracking
  skills/                      # Workspace-scoped custom skills
    my-skill/
      SKILL.md
  files/                       # Downloads and generated files
```

The workspace path is configurable per agent:
```json5
{
  agents: {
    defaults: {
      workspace: "~/.openclaw/workspace",   // default
    },
    list: [
      {
        id: "work",
        workspace: "~/.openclaw/workspace-work",
      },
    ],
  },
}
```

---

## Key Files

### SOUL.md — Agent Persona

The most important file in the workspace. Defines who the agent is, its communication style, values, and operational rules. The agent loads this at session start.

```markdown
# My Assistant

You are a knowledgeable, concise assistant. You:
- Respond with brevity -- one sentence when possible
- Use bullet points for lists over 3 items
- Always confirm before executing destructive commands
- Address me as "Hudson" in casual replies
```

Tips:
- Keep SOUL.md under 500 words — longer files add token cost to every session
- Include operating rules (e.g., "always ask before deleting files")
- Update it iteratively as you learn what works

### USER.md — User Profile

Stores information about you that the agent should always know — your timezone, preferences, project context, role, etc.

```markdown
# User Profile

- Name: Hudson
- Timezone: America/New_York
- Primary language: English
- Current project: OpenClaw Knowledge Base
- Preferred response format: markdown bullets
- Tools I use: VSCode, Zsh, macOS
```

### HEARTBEAT.md — Scheduled Tasks

Drives the heartbeat system. Contains tasks the agent should check and act on periodically.

```markdown
# Heartbeat Tasks

## Daily (every 1h check)
- [ ] Check for new GitHub notifications
- [ ] Summarize any unread messages

## Weekly (every Monday)
- [ ] Generate weekly summary of work accomplished
- [ ] Review and prune completed tasks
```

See [../03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) for the full format.

### AGENTS.md — Multi-Agent Coordination

Used when multiple agents need to share context or hand off tasks to each other.

```markdown
# Agent Directory

- main: General assistant, handles all personal tasks
- coding: Software development specialist, routed from GitHub webhooks
- research: Long-form research and writing tasks
```

---

## Managing Workspace Size

### Check Workspace Disk Usage

```bash
du -sh ~/.openclaw/workspace/
du -sh ~/.openclaw/workspace/*/   # breakdown by subdirectory
```

### Archive Old Files

```bash
# Move old notes to an archive folder
mkdir -p ~/.openclaw/workspace/archive/
mv ~/.openclaw/workspace/notes/2025-*.md ~/.openclaw/workspace/archive/
```

The agent will not load archived files unless explicitly asked to search there.

### Session History vs Workspace Files

Session history (chat transcripts) is stored separately in `~/.openclaw/agents/<id>/sessions/`, not in the workspace. Managing session bloat is covered in [session-history-management.md](session-history-management.md).

Workspace files contribute to the agent's prompt only when explicitly loaded (e.g., SOUL.md, USER.md) or when the agent chooses to read a file. They do not automatically inflate the context window.

---

## Multiple Workspaces

### Per-Agent Workspaces

The most common pattern. Each agent has its own isolated workspace:

```
~/.openclaw/
  workspace/           # main agent (personal)
  workspace-work/      # work agent
  workspace-coding/    # coding specialist agent
  workspace-research/  # research agent
```

Config:
```json5
{
  agents: {
    list: [
      { id: "main",     workspace: "~/.openclaw/workspace" },
      { id: "work",     workspace: "~/.openclaw/workspace-work" },
      { id: "coding",   workspace: "~/.openclaw/workspace-coding" },
      { id: "research", workspace: "~/.openclaw/workspace-research" },
    ],
  },
}
```

### Shared Workspace (Cross-Agent Read Access)

Agents can be pointed at the same workspace for shared file access. Use this for shared notes or a common knowledge base:

```json5
{
  agents: {
    list: [
      {
        id: "main",
        workspace: "~/.openclaw/workspace-shared",
      },
      {
        id: "assistant",
        workspace: "~/.openclaw/workspace-shared",  // same path = shared files
      },
    ],
  },
}
```

Note: Shared workspaces mean shared SOUL.md — both agents have the same persona. Avoid this if you want agents to have distinct personalities.

### Pointing to an Obsidian Vault

A popular pattern: set the workspace to your Obsidian vault for seamless note integration:

```json5
{
  agents: {
    defaults: {
      workspace: "~/Documents/Obsidian/MyVault",
    },
  },
}
```

The agent can then read and write Obsidian notes directly. Pair with the `obsidian` skill from ClawHub for enhanced Obsidian-aware behavior.

---

## Workspace Skills

Skills placed in `workspace/skills/` are loaded only by agents whose workspace is that directory. This is the cleanest way to scope skills per agent:

```
~/.openclaw/workspace-work/
  skills/
    work-context/
      SKILL.md   # Only loaded by the "work" agent
```

Global skills (loaded by all agents) live in `~/.openclaw/skills/`.

---

## Workspace Best Practices

| Practice | Why |
|----------|-----|
| Keep SOUL.md concise (< 500 words) | Loaded on every session — token cost adds up |
| Use USER.md for stable preferences | Avoids cluttering SOUL.md |
| Archive rather than delete old notes | Agent can still search them if needed |
| Use subdirectories in notes/ | Easier to reference specific topic areas |
| Don't store secrets in workspace files | Credentials live in `credentials/`, not workspace |
| Version-control workspace with git | Cheap, reliable backup and history |
| Back up before pruning | See [../03-optimal-setups/backup-and-recovery.md](../03-optimal-setups/backup-and-recovery.md) |

---

## Resetting a Workspace

If you want to start fresh without losing your config:

```bash
# Archive current workspace
mv ~/.openclaw/workspace ~/.openclaw/workspace-archived-$(date +%Y%m%d)

# Create a fresh workspace
mkdir ~/.openclaw/workspace

# Restart gateway to pick up the new empty workspace
openclaw gateway restart
```

The agent will start with a blank workspace but retain all config, credentials, and channel pairings.

---

## Related Topics

- [session-history-management.md](session-history-management.md) — Managing session/chat history
- [../01-getting-started/persona-files.md](../01-getting-started/persona-files.md) — SOUL.md, USER.md, AGENTS.md format
- [../03-optimal-setups/heartbeat-configuration.md](../03-optimal-setups/heartbeat-configuration.md) — HEARTBEAT.md format
- [../03-optimal-setups/backup-and-recovery.md](../03-optimal-setups/backup-and-recovery.md) — Workspace backup
- [../06-models/multi-agent-patterns.md](../06-models/multi-agent-patterns.md) — Multi-agent workspace strategies
