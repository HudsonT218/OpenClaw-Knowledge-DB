# Advanced Agent Architectures

**Last Updated**: 2026-04-08
**Confidence**: Verified (official docs, SubAgent tool) + Community-reported (orchestration patterns)
**Sources**:
- https://docs.openclaw.ai/concepts/multi-agent
- https://docs.openclaw.ai/tools/subagents
- https://deepwiki.com/openclaw/openclaw/9.6-subagent-management
- https://medium.com/h7w/openclaw-multi-agent-deployment-from-single-agent-to-team-architecture-the-complete-path-353906414fca
- https://dev.to/ggondim/how-i-built-a-deterministic-multi-agent-dev-pipeline-inside-openclaw-and-contributed-a-missing-4ool
- https://github.com/raulvidis/openclaw-multi-agent-kit
- https://github.com/shenhao-stu/openclaw-agents
- https://gist.github.com/mmarcus006/8b3bb89cb213b6d4359bf1bb928079b3

## Overview

This document covers architectures beyond the standard multi-agent setups in [multi-agent-patterns.md](multi-agent-patterns.md). It focuses on SubAgent delegation, depth-bounded orchestration, deterministic pipelines, file-based inter-agent communication, and governance patterns for production deployments.

---

## The Three Multi-Agent Tiers

OpenClaw provides three distinct collaboration mechanisms, each suited to different coordination needs:

| Tier | Mechanism | Relationship | Use When |
|------|-----------|-------------|----------|
| 1 | SubAgent | Parent spawns ephemeral child | One-shot delegated tasks, parallelism |
| 2 | Agent Teams | Named agents with routing | Persistent specialist roles |
| 3 | AgentToAgent (A2A) | Peer message passing | Cross-agent communication, handoffs |

---

## Tier 1: SubAgent (Parent-Child Delegation)

SubAgents are ephemeral agents spawned by a running agent session. They run in an isolated session `agent:<agentId>:subagent:<uuid>`, execute a task, and announce the result back to the parent's chat channel.

### How SubAgents Work

```
Parent Agent Session
    │
    ├── uses `sessions_spawn` tool to create child
    │       ↓
    │   SubAgent Session (isolated)
    │       - runs with restricted tools
    │       - cannot spawn grandchildren (at depth 2)
    │       - has independent session context
    │       ↓
    │   SubAgent completes → result posted to parent channel
    │       ↓
    └── Parent receives result, continues
```

### Depth-Bounded Tool Grants

OpenClaw enforces strict depth rules on what tools subagents can access:

| Depth | Role | Available Session Tools |
|-------|------|------------------------|
| 0 | Top-level agent (you) | All tools |
| 1 | Orchestrator subagent | `sessions_spawn`, `subagents`, `sessions_list`, `sessions_history` |
| 2 | Leaf worker subagent | `sessions_spawn` is ALWAYS denied — cannot spawn further |

This prevents runaway recursive agent spawning and limits blast radius.

### Configuring SubAgent Depth

```json5
{
  agents: {
    defaults: {
      maxSpawnDepth: 2,  // Allow orchestrators to spawn workers
    },
    list: [
      {
        id: "orchestrator",
        tools: {
          allow: ["sessions_spawn", "subagents", "message", "web_search"],
        },
        model: { primary: "anthropic/claude-opus-4-6" },
      },
    ],
  },
}
```

### SubAgent Tool Policy Inheritance

SubAgents do NOT automatically inherit the parent's tool allow list. They get a minimal default set:

- Default allowed: `message`, `web_search`
- Denied by default: `exec`, `apply_patch`, `sessions_spawn` (at depth 2)
- Parent can explicitly grant additional tools when spawning

To grant a subagent broader tools, the parent specifies them in the spawn call:

```
"Spawn a coding subagent with exec and apply_patch access to implement this feature"
```

---

## Tier 2: Named Agent Teams

Agent Teams are persistent named agents with well-defined roles, connected through routing rules. Unlike SubAgents (ephemeral), team agents are always-running and maintain session history.

### The 10-Agent Team Pattern

Community-validated pattern from `openclaw-multi-agent-kit`:

```json5
{
  agents: {
    list: [
      // Orchestrator — planning and routing
      {
        id: "orchestrator",
        workspace: "~/.openclaw/workspace-orchestrator",
        model: { primary: "anthropic/claude-opus-4-6" },
        tools: { allow: ["message", "sessions_spawn", "web_search"] },
      },

      // Specialists — each with a focused domain
      {
        id: "coder",
        workspace: "~/.openclaw/workspace-coder",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        tools: { allow: ["exec", "apply_patch", "web_search"] },
        sandbox: { mode: "non-main", scope: "agent" },
      },
      {
        id: "researcher",
        workspace: "~/.openclaw/workspace-researcher",
        model: { primary: "google/gemini-2.5-pro" },
        tools: { allow: ["web_search", "browser", "message"] },
        skills: ["firecrawl", "brave-search"],
      },
      {
        id: "writer",
        workspace: "~/.openclaw/workspace-writer",
        model: { primary: "anthropic/claude-opus-4-6" },
        tools: { allow: ["message", "web_search"] },
      },
      {
        id: "reviewer",
        workspace: "~/.openclaw/workspace-reviewer",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        tools: { allow: ["web_search", "message"] },
      },
    ],
  },
}
```

### Routing Rules for Teams

```json5
{
  agents: {
    routing: [
      // Telegram supergroup channels route to specialists
      { channel: "telegram", account: "team-group", thread: "coding",   agent: "coder" },
      { channel: "telegram", account: "team-group", thread: "research", agent: "researcher" },
      { channel: "telegram", account: "team-group", thread: "writing",  agent: "writer" },

      // DM goes to orchestrator
      { channel: "telegram", dm: true, agent: "orchestrator" },

      // Default fallback
      { agent: "orchestrator" },
    ],
  },
}
```

---

## Tier 3: Agent-to-Agent Communication (A2A)

Agents communicate through two mechanisms:

### 1. File-Based Handoff (Shared Workspace Pattern)

The most reliable and auditable A2A pattern. Agents exchange data through files in a shared directory:

```
~/.openclaw/shared/
  research-output/
    topic-2026-04-08.md     # Researcher wrote this
  tasks/
    pending/
      write-summary.md      # Orchestrator queued this
    done/
      write-summary.md      # Writer moved it here when done
  context/
    project-brief.md        # Shared context all agents read
```

**Why file-based is preferred**:
- Creates an auditable trail of every inter-agent data exchange
- No coupling between agent session lifecycles
- Works even if one agent is temporarily offline
- Easy to inspect and debug

Configuration for shared workspace access:

```json5
{
  agents: {
    list: [
      {
        id: "researcher",
        workspace: "~/.openclaw/workspace-researcher",
        // Extra read access to shared output directory
        tools: {
          allow: ["exec"],  // allows file reads/writes via shell
        },
      },
    ],
  },
}
```

### 2. Message-Based Handoff (Channel Routing)

Agents can message other agents via channel commands:

```
# In orchestrator session:
"@coder Please implement the function spec at workspace/shared/spec.md"

# In Telegram supergroup with routing rules:
# → message is routed to the "coder" agent based on @coder prefix
```

---

## Deterministic Pipeline Architecture

Community pattern for deterministic, step-by-step agent pipelines where each stage's output is verified before passing to the next:

```
Input
  ↓
[Research Agent]  → writes to shared/research.md
  ↓ (verified by orchestrator)
[Writer Agent]    → reads shared/research.md, writes shared/draft.md
  ↓ (verified by orchestrator)
[Reviewer Agent]  → reads shared/draft.md, writes shared/review.md
  ↓ (approved by orchestrator)
Output
```

The key insight: each stage writes a file with a clear contract (path + schema), allowing the orchestrator to verify completeness before moving forward. This prevents cascading failures where a bad research output poisons the writer stage.

### Task Ledger Pattern

Use a simple markdown file as a task queue:

```markdown
# Task Queue

## Pending
- [ ] Research: competitor pricing analysis → output: shared/research/pricing.md
- [ ] Write: pricing summary blog post → input: shared/research/pricing.md, output: shared/drafts/pricing-post.md

## In Progress
- [~] Review: pricing-post.md → assigned: reviewer, started: 2026-04-08T09:00

## Done
- [x] Research: market size report → completed: 2026-04-07
```

The orchestrator agent reads this file on each heartbeat tick, moves tasks between states, and spawns subagents as needed.

---

## Governance and Security for Agent Teams

### Per-Agent Tool Deny Lists (Primary Governance Mechanism)

The deny list always wins over the allow list. Configure defensively:

```json5
{
  agents: {
    list: [
      {
        id: "public-bot",
        tools: {
          // Only allow safe, read-only operations
          allow: ["web_search", "message"],
          // Explicitly deny anything dangerous
          deny: ["exec", "apply_patch", "sessions_spawn", "browser"],
        },
      },
    ],
  },
}
```

### Principle of Least Privilege

Each agent should have access to exactly the tools required for its defined role:

| Agent Role | Allow | Deny |
|-----------|-------|------|
| Researcher | `web_search`, `browser`, `message` | `exec`, `apply_patch` |
| Coder | `exec`, `apply_patch`, `web_search` | `browser` |
| Monitor | `exec`, `message` | `browser`, `apply_patch` |
| Public bot | `web_search`, `message` | `exec`, `apply_patch`, `browser` |

### Depth Guards

Always set `maxSpawnDepth` explicitly in production:

```json5
{
  agents: {
    defaults: {
      maxSpawnDepth: 1,  // Agents can spawn subagents but those cannot spawn further
    },
  },
}
```

### Audit Trail

Enable structured logging for multi-agent activity:

```json5
{
  gateway: {
    log: {
      level: "info",
      structured: true,   // JSON format for log aggregation
      includeAgentId: true,
    },
  },
}
```

---

## AGENTS.md: The Multi-Agent Coordination File

The `AGENTS.md` file in a workspace serves two roles:

1. **As system prompt content**: defines how this agent coordinates with others
2. **As a directory**: lists the other agents in the team, their roles, and how to hand off tasks

### AGENTS.md for an Orchestrator

```markdown
# Orchestrator Agent

## My Role
I coordinate the team. I receive user requests, break them into tasks,
delegate to specialists, and assemble final results.

## Team Directory

| Agent ID | Role | Trigger |
|----------|------|---------|
| coder | TypeScript/Python implementation | Send to #coding thread or @coder |
| researcher | Web research, fact-finding | Send to #research thread or @researcher |
| writer | Long-form writing, editing | Send to #writing thread or @writer |
| reviewer | Quality review, critique | Send to #review thread or @reviewer |

## Handoff Rules
- Always write task specs to shared/tasks/pending/ before delegating
- Do NOT delegate without confirming the receiving agent is available
- Max 3 parallel tasks in flight at once
- Verify output before marking tasks done
```

### AGENTS.md for a Specialist

```markdown
# Coder Agent

## My Role
Software implementation specialist. I write, test, and debug code.

## Input Contract
I expect task specs at: shared/tasks/pending/[task-id].md
Format: Goal, Acceptance Criteria, File Paths, Constraints

## Output Contract
I write completed code to the file paths specified.
I update shared/tasks/done/[task-id].md with a completion report.

## I Do NOT
- Deploy or push to production without orchestrator approval
- Accept tasks that are not in the pending queue
- Access any path outside my workspace or shared/
```

---

## Debugging Multi-Agent Systems

```bash
# Trace which agent handled a specific message
openclaw logs --filter "session:agent:" --since 1h

# Check spawned subagent history
openclaw sessions list --include-subagents

# View inter-agent messages
openclaw logs --filter "message:sent" --agent orchestrator

# Inspect a subagent's isolated session
openclaw sessions history agent:coder:subagent:<uuid>

# Check spawn depth violations
openclaw logs --filter "maxSpawnDepth" --level warn
```

---

## Common Multi-Agent Anti-Patterns

| Anti-Pattern | Symptom | Fix |
|-------------|---------|-----|
| Unbounded spawn recursion | Gateway memory exhaustion, slow responses | Set `maxSpawnDepth: 2` |
| Shared workspace with multiple agents | File conflicts, wrong SOUL.md loaded | Give each agent a distinct workspace path |
| No output contracts | Agents produce incompatible formats | Define explicit input/output schemas in AGENTS.md |
| All agents same model | No cost/capability optimization | Use expensive models for planning, cheap/fast for execution |
| Tool over-provisioning | Security risk, confused agents | Apply least-privilege tool grants per agent |
| No task ledger | Lost tasks, duplicate work | Implement a shared task queue file |

---

## Related Topics
- [multi-agent-patterns.md](multi-agent-patterns.md) — Config-level multi-agent setup patterns
- [../01-getting-started/soul-md-personality-guide.md](../01-getting-started/soul-md-personality-guide.md) — Per-agent SOUL.md configuration
- [../04-security/sandboxing.md](../04-security/sandboxing.md) — Per-agent sandbox configuration
- [../03-optimal-setups/task-flow.md](../03-optimal-setups/task-flow.md) — Durable orchestration with Task Flow
- [../05-memory-optimization/workspace-management.md](../05-memory-optimization/workspace-management.md) — Workspace isolation patterns
