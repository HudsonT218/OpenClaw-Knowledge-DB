# Memory Overview

**Last Updated**: 2026-04-07 (Session 26 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/memory.md (primary — scraped directly)

## Overview

OpenClaw remembers things by writing **plain Markdown files** in your agent's workspace. The model only "remembers" what gets saved to disk — there is no hidden state.

---

## How It Works

Your agent has three memory-related files:

- **`MEMORY.md`** — long-term memory. Durable facts, preferences, and decisions. Loaded at the start of every DM session.
- **`memory/YYYY-MM-DD.md`** — daily notes. Running context and observations. Today and yesterday's notes are loaded automatically.
- **`DREAMS.md`** (experimental, optional) — Dream Diary and dreaming sweep summaries for human review.

These files live in the agent workspace (default `~/.openclaw/workspace`).

> **Tip**: If you want your agent to remember something, just ask it: "Remember that I prefer TypeScript." It will write it to the appropriate file.

---

## Memory Tools

The agent has two tools for working with memory:

- **`memory_search`** — finds relevant notes using semantic search, even when the wording differs from the original.
- **`memory_get`** — reads a specific memory file or line range.

Both tools are provided by the active memory plugin (default: `memory-core`).

---

## Memory Search

When an embedding provider is configured, `memory_search` uses **hybrid search** — combining vector similarity (semantic meaning) with keyword matching (exact terms like IDs and code symbols). This works out of the box once you have an API key for any supported provider.

OpenClaw auto-detects your embedding provider from available API keys. If you have an OpenAI, Gemini, Voyage, or Mistral key configured, memory search is enabled automatically.

For details on how search works, tuning options, and provider setup, see [memory-search.md](memory-search.md).

---

## Memory Backends

Three backends are available:

| Backend | Description |
|---------|-------------|
| **Builtin (default)** | SQLite-based. Works out of the box with keyword search, vector similarity, and hybrid search. No extra dependencies. |
| **QMD** | Local-first sidecar with reranking, query expansion, and the ability to index directories outside the workspace. |
| **Honcho** | AI-native cross-session memory with user modeling, semantic search, and multi-agent awareness. Plugin install required. |

See each backend's dedicated doc for configuration details:
- [memory-builtin-engine.md](memory-builtin-engine.md) — default SQLite backend
- [memory-qmd-engine.md](memory-qmd-engine.md) — advanced local-first sidecar
- [memory-honcho.md](memory-honcho.md) — AI-native cross-session memory

---

## Automatic Memory Flush

Before [compaction](compaction-guide.md) summarizes your conversation, OpenClaw runs a silent turn that reminds the agent to save important context to memory files. This is **on by default** — you do not need to configure anything.

The memory flush prevents context loss during compaction. If your agent has important facts in the conversation that are not yet written to a file, they will be saved automatically before the summary happens.

---

## Dreaming (Experimental)

Dreaming is an optional background consolidation pass for memory. It collects short-term signals, scores candidates, and promotes only qualified items into long-term memory (`MEMORY.md`).

It is designed to keep long-term memory high signal:

- **Opt-in**: disabled by default
- **Scheduled**: when enabled, `memory-core` auto-manages one recurring cron job for a full dreaming sweep
- **Thresholded**: promotions must pass score, recall frequency, and query diversity gates
- **Reviewable**: phase summaries and diary entries are written to `DREAMS.md` for human review

See [dreaming.md](dreaming.md) for phase behavior, scoring signals, and Dream Diary details.

---

## CLI

```bash
openclaw memory status          # Check index status and provider
openclaw memory search "query"  # Search from the command line
openclaw memory index --force   # Rebuild the index
```

---

## Further Reading

- [memory-builtin-engine.md](memory-builtin-engine.md) — default SQLite backend
- [memory-qmd-engine.md](memory-qmd-engine.md) — advanced local-first sidecar
- [memory-honcho.md](memory-honcho.md) — AI-native cross-session memory
- [memory-search.md](memory-search.md) — search pipeline, providers, and tuning
- [dreaming.md](dreaming.md) — background promotion from short-term to long-term
- [memory-config-reference.md](memory-config-reference.md) — all config knobs
- [compaction-guide.md](compaction-guide.md) — how compaction interacts with memory
