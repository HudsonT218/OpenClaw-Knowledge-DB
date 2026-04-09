# Memory Backends Comparison

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/memory-builtin
- https://docs.openclaw.ai/concepts/memory-qmd
- https://docs.openclaw.ai/concepts/memory-honcho
- https://docs.openclaw.ai/concepts/memory

## Overview

OpenClaw supports three memory backends, each with a distinct architecture and feature set. All three power the same `memory_search` and `memory_get` tools from the agent's perspective, but differ significantly in search quality, dependencies, and persistence scope.

---

## Quick Comparison Table

| Feature | Builtin (SQLite) | QMD | Honcho |
|---------|-----------------|-----|--------|
| Setup required | None | npm/bun + SQLite ext | Plugin install + API key |
| Dependencies | None | Bun, node-llama-cpp, SQLite w/ ext | `@honcho-ai/openclaw-honcho` |
| Storage | Local SQLite per agent | Local sidecar process | Cloud or self-hosted server |
| Vector search | Yes (API key or local GGUF) | Yes (node-llama-cpp) | Yes (semantic) |
| Keyword search | Yes (FTS5/BM25) | Yes (BM25) | Yes |
| Hybrid search | Yes | Yes | Yes |
| Reranking | No | Yes | Yes |
| Query expansion | No | Yes | No |
| External dir indexing | No | Yes | No |
| Session history indexing | No | Yes | No |
| Cross-session memory | No | No | Yes |
| User modeling | No | No | Yes |
| Multi-agent awareness | No | No | Yes |
| Offline capable | Yes | Yes | Self-hosted only |
| Fallback degradation | N/A | Falls back to Builtin | N/A |
| First-search latency | Fast | Slow (GGUF download ~2GB) | Network dependent |
| Ongoing search latency | Fast | Fast (after first run) | Network dependent |
| Windows support | Yes | WSL2 recommended | Yes |

---

## Builtin SQLite Backend

### What It Is

The default, zero-dependency backend. Stores a per-agent SQLite database at `~/.openclaw/memory/<agentId>.sqlite`. Ships with OpenClaw and requires no additional setup.

### Search Mechanics

- **Keyword search**: FTS5 full-text indexing with BM25 scoring; trigram tokenizer for CJK language support
- **Vector search**: Auto-enabled when an embedding provider API key exists (OpenAI, Gemini, Voyage, or Mistral — checked in that priority order); alternatively uses a local GGUF model (~0.6 GB)
- **Hybrid**: Combines both for best results (default when vector is available)
- **sqlite-vec**: Optional acceleration extension for in-database vector queries; falls back to in-process cosine similarity automatically if not installed

### Content Indexing

- Chunks content into ~400-token segments with 80-token overlap
- Reindexes on file changes (1.5-second debounce)
- Full index rebuilt automatically when embedding settings change
- Only workspace files indexed (no external directories)

### Configuration

```json5
{
  memory: {
    backend: "builtin",       // or omit — this is the default
    search: "hybrid",         // "keyword" | "vector" | "hybrid"
    embedding: {
      provider: "openai",     // auto-detected if omitted
      model: "text-embedding-3-small"  // optional override
    }
  }
}
```

### When to Use

- Most users (default recommendation)
- No external dependencies desired
- Simple setups where workspace-only indexing is sufficient
- Fast local queries without network dependencies

---

## QMD Backend

### What It Is

A local-first search sidecar process that combines BM25, vector search, and reranking in a single binary. Runs via Bun and `node-llama-cpp`. Designed for power users who need higher-quality search over extended content (beyond just the workspace).

### Key Advantages Over Builtin

- **Reranking**: Results are re-ranked after initial retrieval for higher precision
- **Query expansion**: Automatic synonym/paraphrase expansion improves recall
- **Extended indexing**: Can index external directories (notes, projects, documentation)
- **Session transcript indexing**: Searchable history across past conversation sessions

### Setup

**Requirements**: npm or bun, SQLite build with extension support, QMD binary on PATH.

```bash
# Install QMD (example — check current install instructions)
npm install -g @openclaw/qmd
# or
bun add -g @openclaw/qmd
```

Fully supported: macOS, Linux. Windows: use WSL2.

### Configuration

```json5
{
  memory: {
    backend: "qmd",
    qmd: {
      extraDirs: [
        "~/Documents/notes/",
        "~/projects/",
        "~/Documents/Obsidian/"
      ],
      includeSessions: true,      // index past conversation history
      indexIntervalMs: 300000,    // reindex every 5 minutes (default)
      timeoutMs: 8000,            // increase for slower hardware (default: 4000)
      searchMode: "search"        // "search" | "vsearch" | "query"
    }
  }
}
```

### Performance Notes

- **First search**: Triggers automatic GGUF model download (~2 GB) — expect significant latency (minutes)
- **Subsequent searches**: Fast after model is cached
- **Slow hardware**: Increase `timeoutMs` beyond the default 4000ms; timeout triggers automatic fallback to Builtin
- **Index startup**: OpenClaw creates collections and runs embeddings on startup, then every 5 minutes

### Fallback Behavior

QMD degrades gracefully: if the sidecar is unavailable or times out, OpenClaw automatically falls back to the Builtin SQLite engine. No data is lost.

### When to Use

- Higher-quality search results are important
- Need to search external documentation, Obsidian vaults, project files, etc.
- Want to search across past conversation history
- Fully local operation required (no cloud API keys for search)
- Running on macOS or Linux with reasonable hardware (~8+ GB RAM recommended)

---

## Honcho Backend

### What It Is

An AI-native, cross-session memory system with user modeling and multi-agent awareness. Unlike the file-based backends, Honcho maintains structured user and agent profiles that evolve over time and persist across session resets, compaction, and channel switches.

### Key Advantages

- **Cross-session persistence**: Memory survives session resets and compaction — context carries across all interactions
- **User modeling**: Builds a model of user preferences, behaviors, and patterns over time
- **Multi-agent awareness**: Parent agents track spawned sub-agents with observer access; agents can share memory
- **Semantic search over observations**: Search not just files, but past conversation observations

### Available Tools

| Tool | Type | Description |
|------|------|-------------|
| `honcho_context` | Fast | Retrieve relevant context for current conversation |
| `honcho_search_conclusions` | Fast | Search derived conclusions from past sessions |
| `honcho_search_messages` | Fast | Search raw message history semantically |
| `honcho_session` | Fast | Access session-level metadata |
| `honcho_ask` | LLM-powered | Synthesize information about the user (slower) |

### Installation

```bash
# Install the plugin
openclaw plugins install @honcho-ai/openclaw-honcho

# Run interactive setup (creates workspace, gets API key)
openclaw honcho setup

# Force restart to activate
openclaw gateway --force
```

### Configuration

```json5
{
  plugins: {
    entries: {
      "openclaw-honcho": {
        enabled: true,
        config: {
          apiKey: "${HONCHO_API_KEY}",      // managed cloud
          workspaceId: "your-workspace-id",
          baseUrl: "https://api.honcho.dev"  // or self-hosted URL
        }
      }
    }
  }
}
```

### Self-Hosted Option

For full control and offline operation:
```json5
{
  plugins: {
    entries: {
      "openclaw-honcho": {
        config: {
          // No apiKey needed for local deployment
          baseUrl: "http://localhost:8000"
        }
      }
    }
  }
}
```

Deploy Honcho server locally (see honcho-ai GitHub for deployment instructions).

### Coexistence with Local Memory

Honcho and the builtin/QMD backends can coexist:
- Local MEMORY.md files continue to function normally
- Honcho handles cross-session persistence on top
- No conflict — they serve different memory tiers

### When to Use

- Multi-agent environments where agents need shared memory
- Long-running personal assistants where session continuity across resets matters
- Teams or enterprise setups with multiple users/agents
- Want user modeling to improve responses over time

---

## Decision Guide

```
Q: Do you need memory that persists across session resets/compaction?
   YES → Honcho
   NO  → Continue below

Q: Do you need to search external files (Obsidian, project docs, notes)?
   YES → QMD
   NO  → Continue below

Q: Do you need higher-quality reranked search results?
   YES → QMD
   NO  → Continue below

Q: Is zero external setup important?
   YES → Builtin (default)
   NO  → Consider QMD for improved quality
```

---

## Backend-Specific Storage Locations

| Backend | Index/State Location |
|---------|---------------------|
| Builtin | `~/.openclaw/memory/<agentId>.sqlite` |
| QMD | QMD sidecar data dir (determined by QMD install) |
| Honcho | `api.honcho.dev` (managed) or self-hosted server |

---

## Related Topics

- [memory-system.md](memory-system.md) — Memory system overview and configuration
- [dreams-md-reference.md](dreams-md-reference.md) — Dreaming system and DREAMS.md
- [context-window-optimization.md](context-window-optimization.md) — Context management
- [../07-skills/clawhub-catalog.md](../07-skills/clawhub-catalog.md) — Memory Wiki plugin (structured knowledge layer)
