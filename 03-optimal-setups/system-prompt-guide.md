# System Prompt Guide

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/system-prompt.md

## Overview

OpenClaw builds a custom system prompt for every agent run. It is **OpenClaw-owned** — not the pi-coding-agent default — and assembled dynamically, injecting context at each turn.

Understanding the system prompt structure helps you:
- Know what context is available to the agent by default
- Customize behavior via SOUL.md, AGENTS.md, and other workspace files
- Debug token usage and compaction issues
- Configure prompt sections (models, time, skills)

---

## System Prompt Structure

The prompt is intentionally compact with fixed sections:

| Section | Description |
|---------|-------------|
| **Tooling** | Structured-tool reference + long-running work guidance (cron vs exec vs process vs subagents) |
| **Safety** | Short guardrail reminding the agent to avoid power-seeking behavior |
| **Skills** | (When available) List of available skills with file paths for on-demand loading |
| **OpenClaw Self-Update** | How to inspect config (`config.schema.lookup`), patch config (`config.patch`), apply full config (`config.apply`), run updates only on explicit user request |
| **Workspace** | Working directory (`agents.defaults.workspace`) |
| **Documentation** | Local docs path + public docs mirror, Discord, ClawHub |
| **Workspace Files** | Marker indicating bootstrap files are injected below |
| **Sandbox** | (When enabled) Sandbox paths, whether elevated exec is available |
| **Current Date & Time** | User-local timezone (no dynamic clock; use `session_status` for current time) |
| **Reply Tags** | (Optional) Reply tag syntax for supported providers |
| **Heartbeats** | Heartbeat prompt and ack behavior |
| **Runtime** | Host, OS, node, model, repo root (if detected), thinking level |
| **Reasoning** | Current visibility level + `/reasoning` toggle hint |

---

## Workspace Bootstrap Files

The following files are automatically **injected into the context window** on every turn:

| File | Description |
|------|-------------|
| `AGENTS.md` | Agent role definition and capabilities |
| `SOUL.md` | Personality and behavioral guidelines |
| `TOOLS.md` | Tool usage guidelines |
| `IDENTITY.md` | Identity context |
| `USER.md` | Information about the user |
| `HEARTBEAT.md` | Heartbeat configuration |
| `BOOTSTRAP.md` | Only on brand-new workspaces |
| `MEMORY.md` (or `memory.md`) | Memory index (if present) |

**Important:** These files consume **tokens on every turn**. Keep them concise — especially `MEMORY.md`, which can grow and cause frequent compaction.

### Size Limits

| Config | Default | Description |
|--------|---------|-------------|
| `agents.defaults.bootstrapMaxChars` | 20000 | Max chars per file |
| `agents.defaults.bootstrapTotalMaxChars` | 150000 | Total injected bootstrap cap |
| `agents.defaults.bootstrapPromptTruncationWarning` | `once` | `off`/`once`/`always` |

Large files are truncated with a marker. When truncation occurs, OpenClaw can inject a warning block.

**Note:** `memory/*.md` daily files are **not** injected automatically. They are accessed on demand via `memory_search` and `memory_get` tools — they don't consume context until explicitly read.

---

## Skills Injection

When eligible skills exist, the prompt includes a compact list:

```xml
<available_skills>
  <skill>
    <name>...</name>
    <description>...</description>
    <location>...</location>
  </skill>
</available_skills>
```

The model loads the full SKILL.md via `read` only when it needs to use the skill. This keeps the base prompt small.

Eligibility depends on:
- Skill metadata gates
- Runtime environment/config checks
- Effective agent skill allowlist (`agents.defaults.skills` or `agents.list[].skills`)

If no skills are eligible, the Skills section is omitted entirely.

---

## Prompt Modes

| Mode | Description | Used For |
|------|-------------|----------|
| `full` | All sections | Default, primary agent runs |
| `minimal` | Omits Skills, Memory Recall, Self-Update, Model Aliases, User Identity, Reply Tags, Messaging, Silent Replies, Heartbeats | Sub-agents (keeps context small) |
| `none` | Only base identity line | Internal/lightweight calls |

Sub-agent sessions only inject `AGENTS.md` and `TOOLS.md` (other bootstrap files are filtered out).

---

## Provider Contributions

Provider plugins can tune the system prompt without replacing it entirely:

- **Replace named sections:** `interaction_style`, `tool_call_style`, `execution_bias`
- **Inject stable prefix** — above the prompt cache boundary (cache-safe)
- **Inject dynamic suffix** — below the prompt cache boundary

Use provider-owned contributions for model-family-specific behavior. Use `before_prompt_build` hooks for truly global prompt changes.

---

## Time Handling

The **Current Date & Time** section includes only the **timezone** (not the dynamic clock) to keep the prompt cache-stable.

Use `session_status` when the agent needs the current time — it includes a timestamp line.

Configure with:
```json5
{
  agents: {
    defaults: {
      userTimezone: "America/New_York",
      timeFormat: "auto",  // "auto" | "12" | "24"
    },
  },
}
```

---

## Tooling Section: Long-Running Work Guidance

The Tooling section includes specific guidance to prevent bad patterns:

- **Use cron** for future follow-up, reminders, or recurring work (not `exec` sleep loops)
- **Use `exec`/`process`** for commands that start now and continue in background
- **Use completion wake** (when enabled) — start command once and rely on push-based wake
- **Use `process`** for logs, status, input, or intervention with running commands
- **Prefer `sessions_spawn`** for larger tasks — sub-agent completion is push-based
- **Don't poll** `subagents list`/`sessions_list` in a loop just to wait for completion

---

## Safety Guardrails

The Safety section in the system prompt is **advisory only** — it guides model behavior but does not enforce policy. For hard enforcement, use:

- Tool policy and allowlists
- Exec approvals
- Sandboxing
- Channel allowlists

---

## Inspecting Context Usage

To see how much each bootstrap file contributes:
```
/context list
/context detail
```

---

## Customization Starting Points

- **[persona-files.md](../01-getting-started/persona-files.md)** — Write effective SOUL.md, AGENTS.md, USER.md
- **[skills](../07-skills/)** — Add skill files for domain-specific agent behavior
- **[heartbeat-configuration.md](heartbeat-configuration.md)** — Tune HEARTBEAT.md for proactive behavior

---

## Related Topics
- [persona-files.md](../01-getting-started/persona-files.md) — SOUL.md, AGENTS.md, USER.md guide
- [context-window-optimization.md](../05-memory-optimization/context-window-optimization.md) — Token management
- [memory-config-reference.md](../05-memory-optimization/memory-config-reference.md) — Memory config
