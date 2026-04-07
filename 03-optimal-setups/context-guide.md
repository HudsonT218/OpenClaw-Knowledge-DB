# Context Guide

**Last Updated**: 2026-04-07 (Session 27 — new doc from official /concepts/context)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/context

---

## Overview

**Context** is everything OpenClaw sends to the model for a single run — bounded by the model's token limit. It is the sum of:

- System prompt (OpenClaw-built: tools, skills, time, injected files)
- Conversation history (user and assistant messages)
- Tool calls, tool results, and attachments

**Context ≠ Memory.** Memory persists on disk between sessions; context exists only inside the current model window.

---

## Inspecting Context

| Command | What It Shows |
|---------|--------------|
| `/status` | Quick window fullness view + session settings |
| `/context list` | Injected items + rough token sizes |
| `/context detail` | Deep breakdown: per-file, tool schema, skill sizes |
| `/usage tokens` | Append per-reply token usage footer |
| `/compact` | Summarize older history to free window space |

### Example `/context list` output

```
Workspace: /Users/alice/.openclaw/workspace
Bootstrap: bootstrapMaxChars=20000, bootstrapTotalMaxChars=150000
Sandbox: off

System prompt (run): 4,821 tokens
  AGENTS.md       OK   (1,241 chars / ~310 tokens)
  SOUL.md         OK   (843 chars / ~211 tokens)
  TOOLS.md        MISSING
  IDENTITY.md     MISSING
  USER.md         OK   (318 chars / ~80 tokens)
  HEARTBEAT.md    MISSING
  MEMORY.md       OK   (2,150 chars / ~538 tokens)

Skills: 4 eligible  (~220 tokens in prompt)
  [top 3 by size listed]

Tools: 18 tools  (list: ~980 tokens, schemas: ~4,100 tokens)
  [top 5 tools by schema size listed]

Session: 23 messages, ~11,400 tokens
```

`/context detail` additionally shows the top skills by prompt size and top tools by schema size.

---

## What Counts Toward the Context Window

Every token sent to the model counts, including:

- System prompt (all sections)
- Conversation history
- Tool calls and tool results
- File attachments and transcripts
- Compaction summaries and pruning artifacts
- Provider wrappers or hidden headers (varies by provider)

### Two Tool Costs

Tools affect context in two ways:

1. **Tool list text** — brief descriptions in the system prompt
2. **Tool schemas** — JSON schemas sent to enable structured tool calls; counted even though not rendered as text

Use `/context detail` to see which tools have large schemas.

---

## How the System Prompt Is Built

The system prompt is rebuilt from scratch each run. Key sections:

| Section | Content |
|---------|---------|
| Tooling | Tool reference + guidance (cron vs exec vs process) |
| Safety | Brief guardrails against power-seeking behavior |
| Skills | Compact skill list for on-demand loading |
| Self-Update | Config inspection and patching procedures |
| Workspace | Working directory path |
| Documentation | Local docs + public docs paths |
| Sandbox Info | Sandbox paths (when enabled) |
| Date & Time | User timezone (not clock; use `session_status` for current time) |
| Reply Tags | Optional syntax for supported providers |
| Heartbeats & Runtime | Host, OS, model, thinking visibility |

---

## Injected Workspace Files

These files are injected into every run when present:

| File | Purpose |
|------|---------|
| `AGENTS.md` | Agent role and capabilities |
| `SOUL.md` | Personality and behavioral guidelines |
| `TOOLS.md` | Tool usage guidance |
| `IDENTITY.md` | Identity context |
| `USER.md` | Information about the user |
| `HEARTBEAT.md` | Heartbeat configuration |
| `BOOTSTRAP.md` | Only on first-ever run |
| `MEMORY.md` / `memory.md` | Memory index (if present) |

**Sub-agents** only receive `AGENTS.md` and `TOOLS.md` — other bootstrap files are filtered to keep context small.

### Size Limits

| Config | Default | Description |
|--------|---------|-------------|
| `agents.defaults.bootstrapMaxChars` | 20,000 | Max chars per file |
| `agents.defaults.bootstrapTotalMaxChars` | 150,000 | Total injected cap |
| `agents.defaults.bootstrapPromptTruncationWarning` | `once` | `off` / `once` / `always` |

Files that exceed the per-file limit are truncated with a marker. If you see unexpected truncation, split large files or increase the limit.

---

## Skills: Injected vs. On-Demand

Skills appear as compact metadata entries in the system prompt (name, description, file path). The full SKILL.md instructions are **not** injected by default — the model loads them on demand via a `read` call.

This keeps the base prompt small regardless of how many skills are installed.

---

## Slash Commands and Context

Slash commands fall into three categories:

| Type | Example | Behavior |
|------|---------|---------|
| **Standalone** | `/new`, `/compact` | Message contains only the command; executed before model sees anything |
| **Directives** | `/think`, `/verbose`, `/reasoning`, `/elevated`, `/model`, `/queue` | Stripped from message before model processing |
| **Inline shortcuts** | `/...` tokens inline | Allowlisted senders only; stripped after execution; not visible to model |

Directives do not consume model context — they are processed by OpenClaw and removed before the message is forwarded.

---

## History, Compaction, and Pruning

| Mechanism | What Happens |
|-----------|-------------|
| **Normal history** | Persists until compaction or pruning |
| **Compaction** | Older messages summarized; recent messages kept intact; summary injected as context |
| **Pruning** | Tool results removed from in-memory prompt (transcript on disk is unchanged) |

Compaction is triggered automatically when the context window approaches capacity, or manually via `/compact [instructions]`. See [compaction-guide.md](../05-memory-optimization/compaction-guide.md).

---

## Context Engine Plugin

OpenClaw uses the built-in `legacy` context engine by default. Custom engines can be installed as plugins with `kind: "context-engine"` and activated via:

```json5
{
  plugins: {
    slots: {
      contextEngine: "my-context-engine-plugin",
    },
  },
}
```

Custom engines must correctly implement `compact()`. See [context-engine.md](context-engine.md).

---

## Related Topics

- [system-prompt-guide.md](system-prompt-guide.md) — Full system prompt structure
- [compaction-guide.md](../05-memory-optimization/compaction-guide.md) — Compaction configuration
- [context-engine.md](context-engine.md) — Custom context engine plugins
- [context-window-optimization.md](../05-memory-optimization/context-window-optimization.md) — Token management strategies
- [persona-files.md](../01-getting-started/persona-files.md) — SOUL.md, AGENTS.md, USER.md
