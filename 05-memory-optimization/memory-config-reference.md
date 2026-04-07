# Memory Configuration Reference

**Last Updated**: 2026-04-07 (Session 8 — new document from official docs)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/memory-config

## Overview

This is the complete configuration reference for OpenClaw's memory search system. All settings live under `agents.defaults.memorySearch` in `openclaw.json` unless noted otherwise.

For conceptual overviews:
- Memory overview → `docs.openclaw.ai/concepts/memory`
- Builtin SQLite engine → `docs.openclaw.ai/concepts/memory-builtin`
- QMD engine → `docs.openclaw.ai/concepts/memory-qmd`
- Search pipeline/tuning → `docs.openclaw.ai/concepts/memory-search`

---

## Provider Selection

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `provider` | string | auto-detected | Embedding adapter: `openai`, `gemini`, `voyage`, `mistral`, `bedrock`, `ollama`, `local` |
| `model` | string | provider default | Embedding model name |
| `fallback` | string | `"none"` | Fallback adapter ID when primary fails |
| `enabled` | boolean | `true` | Enable/disable memory search entirely |

### Auto-detection order

When `provider` is not set, OpenClaw selects the first available:
1. `local` — if `memorySearch.local.modelPath` is configured and the file exists
2. `openai` — if an OpenAI key can be resolved
3. `gemini` — if a Gemini key can be resolved
4. `voyage` — if a Voyage key can be resolved
5. `mistral` — if a Mistral key can be resolved
6. `bedrock` — if AWS SDK credential chain resolves (instance role, access keys, profile, SSO, web identity, shared config)

`ollama` is supported but not auto-detected — set it explicitly.

### API key resolution

| Provider | Env var | Config key |
|----------|---------|------------|
| OpenAI | `OPENAI_API_KEY` | `models.providers.openai.apiKey` |
| Gemini | `GEMINI_API_KEY` | `models.providers.google.apiKey` |
| Voyage | `VOYAGE_API_KEY` | `models.providers.voyage.apiKey` |
| Mistral | `MISTRAL_API_KEY` | `models.providers.mistral.apiKey` |
| Bedrock | AWS credential chain | No API key needed |
| Ollama | `OLLAMA_API_KEY` (placeholder) | — |

Note: Codex OAuth covers chat/completions only — it does not satisfy embedding requests.

---

## Remote Endpoint Config

For custom OpenAI-compatible endpoints or overriding provider defaults:

| Key | Type | Description |
|-----|------|-------------|
| `remote.baseUrl` | string | Custom API base URL |
| `remote.apiKey` | string | Override API key |
| `remote.headers` | object | Extra HTTP headers (merged with provider defaults) |

```json5
{
  agents: {
    defaults: {
      memorySearch: {
        provider: "openai",
        model: "text-embedding-3-small",
        remote: {
          baseUrl: "https://api.example.com/v1/",
          apiKey: "YOUR_KEY",
        },
      },
    },
  },
}
```

---

## Gemini-Specific Config

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `model` | string | `gemini-embedding-001` | Also supports `gemini-embedding-2-preview` |
| `outputDimensionality` | number | 3072 | For Embedding 2: 768, 1536, or 3072 |

Changing `model` or `outputDimensionality` triggers an automatic full reindex.

---

## Bedrock Embedding Config

Bedrock uses the AWS SDK credential chain — no API keys needed.

```json5
{
  agents: {
    defaults: {
      memorySearch: {
        provider: "bedrock",
        model: "amazon.titan-embed-text-v2:0",
      },
    },
  },
}
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `model` | string | `amazon.titan-embed-text-v2:0` | Any Bedrock embedding model ID |
| `outputDimensionality` | number | model default | Titan V2: 256, 512, or 1024 |

### Supported Bedrock models

| Model ID | Provider | Default Dims | Configurable Dims |
|----------|----------|--------------|-------------------|
| `amazon.titan-embed-text-v2:0` | Amazon | 1024 | 256, 512, 1024 |
| `amazon.titan-embed-text-v1` | Amazon | 1536 | — |
| `amazon.titan-embed-g1-text-02` | Amazon | 1536 | — |
| `amazon.titan-embed-image-v1` | Amazon | 1024 | — |
| `amazon.nova-2-multimodal-embeddings-v1:0` | Amazon | 1024 | 256, 384, 1024, 3072 |
| `cohere.embed-english-v3` | Cohere | 1024 | — |
| `cohere.embed-multilingual-v3` | Cohere | 1024 | — |
| `cohere.embed-v4:0` | Cohere | 1536 | 256–1536 |
| `twelvelabs.marengo-embed-3-0-v1:0` | TwelveLabs | 512 | — |
| `twelvelabs.marengo-embed-2-7-v1:0` | TwelveLabs | 1024 | — |

Throughput-suffixed variants (e.g., `amazon.titan-embed-text-v1:2:8k`) inherit the base model's config.

### Bedrock IAM permissions

```json
{
  "Effect": "Allow",
  "Action": "bedrock:InvokeModel",
  "Resource": "*"
}
```

Least-privilege: scope to specific model ARN:
```
arn:aws:bedrock:*::foundation-model/amazon.titan-embed-text-v2:0
```

---

## Local Embedding Config

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `local.modelPath` | string | auto-downloaded | Path to GGUF model file |
| `local.modelCacheDir` | string | node-llama-cpp default | Cache dir for downloaded models |

**Default model**: `embeddinggemma-300m-qat-Q8_0.gguf` (~0.6 GB, auto-downloaded).

**Requires native build**:
```bash
pnpm approve-builds
pnpm rebuild node-llama-cpp
```

---

## Hybrid Search Config

All under `memorySearch.query.hybrid`:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | boolean | `true` | Enable hybrid BM25 + vector search |
| `vectorWeight` | number | `0.7` | Weight for vector scores (0–1) |
| `textWeight` | number | `0.3` | Weight for BM25 scores (0–1) |
| `candidateMultiplier` | number | `4` | Candidate pool size multiplier |

### MMR (diversity re-ranking)

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `mmr.enabled` | boolean | `false` | Enable MMR re-ranking |
| `mmr.lambda` | number | `0.7` | 0 = max diversity, 1 = max relevance |

### Temporal decay (recency boost)

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `temporalDecay.enabled` | boolean | `false` | Enable recency boost |
| `temporalDecay.halfLifeDays` | number | `30` | Score halves every N days |

Evergreen files (`MEMORY.md`, non-dated files in `memory/`) are never decayed.

### Full hybrid example

```json5
{
  agents: {
    defaults: {
      memorySearch: {
        query: {
          hybrid: {
            vectorWeight: 0.7,
            textWeight: 0.3,
            mmr: { enabled: true, lambda: 0.7 },
            temporalDecay: { enabled: true, halfLifeDays: 30 },
          },
        },
      },
    },
  },
}
```

---

## Additional Memory Paths

| Key | Type | Description |
|-----|------|-------------|
| `extraPaths` | string[] | Additional directories or files to index |

```json5
{
  agents: {
    defaults: {
      memorySearch: {
        extraPaths: ["../team-docs", "/srv/shared-notes"],
      },
    },
  },
}
```

Paths can be absolute or workspace-relative. Directories are scanned recursively for `.md` files.

For agent-scoped cross-agent transcript search, use `agents.list[].memorySearch.qmd.extraCollections` instead of `memory.qmd.paths`.

---

## Multimodal Memory (Gemini Only)

Index images and audio alongside Markdown using Gemini Embedding 2:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `multimodal.enabled` | boolean | `false` | Enable multimodal indexing |
| `multimodal.modalities` | string[] | — | `["image"]`, `["audio"]`, or `["all"]` |
| `multimodal.maxFileBytes` | number | 10000000 | Max file size for indexing |

**Supported formats:**
- Images: `.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.heic`, `.heif`
- Audio: `.mp3`, `.wav`, `.ogg`, `.opus`, `.m4a`, `.aac`, `.flac`

**Requirements**: `gemini-embedding-2-preview`, `fallback: "none"`. Only applies to `extraPaths` — default memory roots stay Markdown-only.

---

## Embedding Cache

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `cache.enabled` | boolean | `false` | Cache chunk embeddings in SQLite |
| `cache.maxEntries` | number | 50000 | Max cached embeddings |

Prevents re-embedding unchanged text during reindex or transcript updates.

---

## Batch Indexing

Available for `openai`, `gemini`, and `voyage`:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `remote.batch.enabled` | boolean | `false` | Enable batch embedding API |
| `remote.batch.concurrency` | number | 2 | Parallel batch jobs |
| `remote.batch.wait` | boolean | `true` | Wait for batch completion |
| `remote.batch.pollIntervalMs` | number | — | Poll interval |
| `remote.batch.timeoutMinutes` | number | — | Batch timeout |

OpenAI batch is typically fastest and cheapest for large backfills.

---

## Session Memory Search (Experimental)

Index session transcripts and surface them via `memory_search`:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `experimental.sessionMemory` | boolean | `false` | Enable session indexing |
| `sources` | string[] | `["memory"]` | Add `"sessions"` to include transcripts |
| `sync.sessions.deltaBytes` | number | 100000 | Byte threshold for reindex |
| `sync.sessions.deltaMessages` | number | 50 | Message threshold for reindex |

Session indexing is opt-in and runs asynchronously. Results can be slightly stale. Treat filesystem access as the trust boundary.

---

## SQLite Vector Acceleration (sqlite-vec)

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `store.vector.enabled` | boolean | `true` | Use sqlite-vec for vector queries |
| `store.vector.extensionPath` | string | bundled | Override sqlite-vec path |

Falls back to in-process cosine similarity automatically when sqlite-vec is unavailable.

---

## Index Storage

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `store.path` | string | `~/.openclaw/memory/{agentId}.sqlite` | Index location (supports `{agentId}` token) |
| `store.fts.tokenizer` | string | `unicode61` | FTS5 tokenizer (`unicode61` or `trigram`) |

---

## QMD Backend Config

Set `memory.backend = "qmd"` to enable. All QMD settings live under `memory.qmd`:

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `command` | string | `qmd` | QMD executable path |
| `searchMode` | string | `search` | Search command: `search`, `vsearch`, `query` |
| `includeDefaultMemory` | boolean | `true` | Auto-index `MEMORY.md` + `memory/**/*.md` |
| `paths[]` | array | — | Extra paths: `{ name, path, pattern? }` |
| `sessions.enabled` | boolean | `false` | Index session transcripts |
| `sessions.retentionDays` | number | — | Transcript retention |
| `sessions.exportDir` | string | — | Export directory |

**Model overrides**: QMD model overrides stay on the QMD side. Override via env vars in the gateway runtime: `QMD_EMBED_MODEL`, `QMD_RERANK_MODEL`, `QMD_GENERATE_MODEL`.

### Update schedule

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `update.interval` | string | `5m` | Refresh interval |
| `update.debounceMs` | number | 15000 | Debounce file changes |
| `update.onBoot` | boolean | `true` | Refresh on startup |
| `update.waitForBootSync` | boolean | `false` | Block startup until refresh completes |
| `update.embedInterval` | string | — | Separate embed cadence |
| `update.commandTimeoutMs` | number | — | Timeout for QMD commands |

### Limits

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `limits.maxResults` | number | 6 | Max search results |
| `limits.maxSnippetChars` | number | — | Clamp snippet length |
| `limits.maxInjectedChars` | number | — | Clamp total injected chars |
| `limits.timeoutMs` | number | 4000 | Search timeout |

### Scope

Controls which sessions receive QMD search results. Default is DM-only:

```json5
{
  memory: {
    qmd: {
      scope: {
        default: "deny",
        rules: [{ action: "allow", match: { chatType: "direct" } }],
      },
    },
  },
}
```

### Citations

| Value | Behavior |
|-------|---------|
| `auto` (default) | Include `Source: <path#line>` footer in snippets |
| `on` | Always include footer |
| `off` | Omit footer (path still passed to agent internally) |

### Full QMD example

```json5
{
  memory: {
    backend: "qmd",
    citations: "auto",
    qmd: {
      includeDefaultMemory: true,
      update: { interval: "5m", debounceMs: 15000 },
      limits: { maxResults: 6, timeoutMs: 4000 },
      scope: {
        default: "deny",
        rules: [{ action: "allow", match: { chatType: "direct" } }],
      },
      paths: [{ name: "docs", path: "~/notes", pattern: "**/*.md" }],
    },
  },
}
```

---

## Dreaming (Experimental)

Dreaming config lives under `plugins.entries.memory-core.config.dreaming` — **not** under `agents.defaults.memorySearch`.

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | boolean | `false` | Enable or disable dreaming |
| `frequency` | string | `0 3 * * *` | Cron cadence for dreaming sweep |

```json5
{
  plugins: {
    entries: {
      "memory-core": {
        config: {
          dreaming: {
            enabled: true,
            frequency: "0 3 * * *",
          },
        },
      },
    },
  },
}
```

**Key behaviors:**
- Writes machine state to `memory/.dreams/`
- Writes human-readable narrative to `DREAMS.md` (or existing `dreams.md`)
- Light/deep/REM phase policy and thresholds are internal — not user-configurable

For the conceptual model and slash commands, see [dreaming.md](dreaming.md).

---

## Related Topics
- [dreaming.md](dreaming.md) — Memory consolidation phases, /dreaming commands, Dreams UI
- [session-history-management.md](session-history-management.md) — Session lifecycle and session memory
- [context-window-optimization.md](context-window-optimization.md) — Compaction and context management
- [caching-strategies.md](caching-strategies.md) — Prompt caching and embedding cache
