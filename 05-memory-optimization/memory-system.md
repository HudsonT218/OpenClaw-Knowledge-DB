# Memory System

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/memory
- https://github.com/openclaw/openclaw/releases/tag/v2026.4.5

## Overview

OpenClaw uses a **file-based memory system** where agents remember through plain Markdown files stored in the workspace. There is no hidden memory state — "the model only 'remembers' what gets saved to disk."

The system supports three backends (SQLite, QMD, Honcho), hybrid search (semantic + keyword), an optional memory-wiki plugin for structured knowledge, and an experimental dreaming system for long-term consolidation.

---

## Core Memory Files

Three primary files form the memory system (default workspace: `~/.openclaw/workspace/`):

| File | Purpose | When Loaded |
|------|---------|-------------|
| `MEMORY.md` | Long-term durable storage: facts, preferences, decisions | Every session start |
| `memory/YYYY-MM-DD.md` | Daily contextual notes | Today's + yesterday's auto-loaded |
| `DREAMS.md` | Dream diary, consolidation summaries (experimental) | On-demand / when dreaming runs |

### MEMORY.md Best Practices

Structure your MEMORY.md for agent readability:

```markdown
# Persistent Memory

## User Preferences
- Prefers Python over JavaScript for scripting tasks
- Code style: Black formatter, 88-char line length
- Timezone: America/New_York

## Key Decisions
- [2026-03-15] Switched primary model to claude-3.7-sonnet for better reasoning
- [2026-02-01] Moved all work files to ~/projects/work/

## Important Facts
- GitHub username: exampleuser
- Primary work project: ~/projects/acme-api
- Database: PostgreSQL 16 on localhost:5432
```

### Daily Notes (memory/YYYY-MM-DD.md)

Today's and yesterday's daily notes are auto-injected at session start. Use them for short-lived context:

```markdown
# 2026-04-08

## Session Notes
- Working on authentication refactor in acme-api
- PR #247 needs review by EOD
- Blocked on staging environment — waiting for DevOps

## Completed Today
- Fixed rate limiting bug in /api/users endpoint
- Reviewed and merged PR #244
```

---

## Memory Tools

Two core tools enable memory interaction within agent sessions:

| Tool | Description |
|------|-------------|
| `memory_search` | Semantic search across all notes using hybrid search (vector + keyword) |
| `memory_get` | Direct file/line-range reading of specific memory documents |

Both integrate with the active memory plugin (default: `memory-core`).

**In-session usage** (the agent uses these automatically when you reference past context):
```
"What did I decide about the database schema last week?"
→ Agent uses memory_search to find relevant notes

"Check my MEMORY.md for my coding preferences"
→ Agent uses memory_get to read the file
```

---

## Memory Backends

Three backend options, configured via plugin settings:

### 1. Builtin SQLite (Default)

Works out-of-box with no extra dependencies.

- Supports keyword search and vector search
- Hybrid mode combines both for best results
- Stores index in `~/.openclaw/workspace/.memory/`

```json5
{
  plugins: {
    entries: {
      "memory-core": {
        enabled: true,
        backend: "builtin",
        search: "hybrid"  // "keyword" | "vector" | "hybrid"
      }
    }
  }
}
```

### 2. QMD (Local-First Sidecar)

For power users who need advanced features:

- Reranking for better result quality
- External directory indexing (index files outside workspace)
- Local-first — no cloud dependency

```json5
{
  plugins: {
    entries: {
      "memory-core": {
        enabled: true,
        backend: "qmd",
        extraDirs: [
          "~/Documents/notes/",
          "~/projects/"
        ]
      }
    }
  }
}
```

### 3. Honcho (AI-Native Cross-Session)

For multi-agent or enterprise setups:

- Cross-session AI-native memory
- User modeling — builds a model of your preferences over time
- Multi-agent awareness — agents share and coordinate memory
- Cloud-backed — requires Honcho API key

```json5
{
  plugins: {
    entries: {
      "memory-core": {
        enabled: true,
        backend: "honcho",
        apiKey: "$HONCHO_API_KEY"
      }
    }
  }
}
```

---

## Memory CLI Commands

```bash
# Check memory index status and backend
openclaw memory status

# Search memory from CLI (useful for scripting)
openclaw memory search "database schema decisions"

# Rebuild memory index (after manual file edits)
openclaw memory index --force

# Search with specific backend
openclaw memory search "query" --backend qmd
```

---

## Memory Wiki Plugin (Optional)

The `memory-wiki` companion creates a provenance-rich knowledge layer on top of the base memory system.

**Features**:
- Deterministic page structure with structured claims
- Contradiction and freshness tracking (detects outdated facts)
- Generated dashboards and daily/weekly digests
- Wiki-native tools: `wiki_search`, `wiki_get`, `wiki_apply`, `wiki_lint`

**Install**:
```bash
openclaw plugins install memory-wiki
```

**Use case**: Best for research assistants, personal knowledge bases, and any setup where you accumulate many facts that may conflict or become outdated.

### Memory Wiki vs. Base Memory

| Feature | Base Memory (MEMORY.md) | Memory Wiki |
|---------|------------------------|-------------|
| Format | Free-form markdown | Structured wiki pages |
| Conflict detection | None | Built-in contradiction tracking |
| Provenance | None | Claim + evidence fields |
| Search tools | `memory_search` | `wiki_search`, `wiki_lint` |
| Best for | Personal preferences, decisions | Knowledge bases, research |

---

## Dreaming System (Experimental)

Background consolidation that promotes qualified short-term memory to long-term storage.

**Introduced in**: v2026.4.5

### How It Works

1. Daily notes accumulate during normal sessions
2. A scheduled background sweep scores each memory item by:
   - Recall frequency (how often it's searched)
   - Query diversity (breadth of contexts where it appears)
   - Score threshold (overall importance rating)
3. Items meeting all three thresholds are promoted to `MEMORY.md`
4. Human-reviewable summaries written to `DREAMS.md`

### Configuration

```json5
{
  plugins: {
    entries: {
      "memory-core": {
        enabled: true,
        dreaming: {
          enabled: true,
          scoreThreshold: 0.7,    // minimum importance score
          recallFrequency: 3,     // minimum times recalled
          queryDiversity: 2,      // minimum distinct query contexts
          schedule: "0 3 * * *"  // run nightly at 3am via cron
        }
      }
    }
  }
}
```

### Reviewing Dreams

```bash
# Read what the dreaming system promoted
cat ~/.openclaw/workspace/DREAMS.md

# Recent dream entries
tail -50 ~/.openclaw/workspace/DREAMS.md
```

**Recommendation**: Review DREAMS.md weekly. Accept promotions that look accurate; delete entries that shouldn't be permanent.

---

## Automatic Memory Flush

Before conversation compaction, a silent agent turn prompts memory saving — preventing context loss:
- Agent is reminded to save critical context before the conversation is summarized
- Works with the `session-memory` hook (recommended: enable both)
- Enable the `session-memory` hook: `openclaw hooks enable session-memory`

---

## Multi-Agent Memory Access

When running multiple agents:
- Each agent's workspace contains its own `MEMORY.md` and daily notes
- With QMD backend, agents can index the same external directory
- With Honcho backend, agents share a unified memory model
- Cross-agent memory search: `openclaw memory search "query" --agent-id <id>`

**Pattern for work/personal separation**:
```
~/.openclaw/workspace-work/MEMORY.md     — work agent memory
~/.openclaw/workspace-personal/MEMORY.md — personal agent memory
```

---

## Performance Considerations

| Factor | Impact | Recommendation |
|--------|--------|---------------|
| MEMORY.md size | Large files slow every session | Keep under 200 lines; archive old entries |
| Daily note retention | Both today + yesterday auto-loaded | Archive notes older than 7 days |
| Vector index size | Affects search speed | Run `openclaw memory index --force` after bulk changes |
| Dreaming frequency | CPU cost during sweeps | Schedule nightly at low-traffic hours |

---

## Workspace File Layout

```
~/.openclaw/workspace/
├── MEMORY.md              ← permanent long-term memory
├── AGENTS.md              ← agent roles and standing orders
├── SOUL.md                ← personality and tone
├── USER.md                ← information about you
├── DREAMS.md              ← dreaming summaries (if enabled)
├── HEARTBEAT.md           ← heartbeat task list
├── memory/
│   ├── 2026-04-08.md      ← today's notes (auto-loaded)
│   ├── 2026-04-07.md      ← yesterday's notes (auto-loaded)
│   └── 2026-04-06.md      ← older notes (not auto-loaded)
└── .memory/               ← SQLite index (auto-managed)
```

---

## Related Topics

- [05-memory-optimization/session-history-management.md](session-history-management.md) — Session compaction
- [05-memory-optimization/context-window-optimization.md](context-window-optimization.md) — Context window management
- [05-memory-optimization/workspace-management.md](workspace-management.md) — Full workspace guide
- [01-getting-started/persona-files.md](../01-getting-started/persona-files.md) — SOUL.md, AGENTS.md, USER.md
- [03-optimal-setups/hooks-system.md](../03-optimal-setups/hooks-system.md) — session-memory hook
