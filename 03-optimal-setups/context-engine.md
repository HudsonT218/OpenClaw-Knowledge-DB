# Context Engine

**Last Updated**: 2026-04-07
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/context-engine.md

---

## Overview

A **context engine** controls how OpenClaw builds model context for each agent run. It decides which messages to include, how to summarize older history, and how to manage context across subagent boundaries.

OpenClaw ships with a built-in `legacy` engine. Plugins can register alternative engines that replace the active context-engine lifecycle.

---

## Quick Start

Check which engine is active:

```bash
openclaw doctor
# or inspect config directly:
cat ~/.openclaw/openclaw.json | jq '.plugins.slots.contextEngine'
```

### Installing a Context Engine Plugin

```bash
# Install from npm
openclaw plugins install @martian-engineering/lossless-claw

# Or install from a local path (for development)
openclaw plugins install -l ./my-context-engine
```

Then enable it in config:

```json5
// openclaw.json
{
  plugins: {
    slots: {
      contextEngine: "lossless-claw", // must match the plugin's registered engine id
    },
    entries: {
      "lossless-claw": {
        enabled: true,
        // Plugin-specific config goes here
      },
    },
  },
}
```

Restart the gateway after installing. To switch back to the built-in engine, set `contextEngine: "legacy"` or remove the key entirely.

---

## Lifecycle Points

Every time OpenClaw runs a model prompt, the context engine participates at four lifecycle points:

| Phase | Called When | Purpose |
|-------|------------|---------|
| **Ingest** | New message added to session | Store or index the message |
| **Assemble** | Before each model run | Return ordered messages fitting the token budget |
| **Compact** | Context window full or `/compact` run | Summarize older history to free space |
| **After turn** | After run completes | Persist state, trigger background compaction, update indexes |

### Subagent Lifecycle (Optional)

- **onSubagentEnded** — clean up when a subagent session completes or is swept
- **prepareSubagentSpawn** — part of the interface for future use (not yet invoked by runtime)

### System Prompt Addition

The `assemble` method can return a `systemPromptAddition` string. OpenClaw prepends this to the system prompt for the run. This allows engines to inject dynamic recall guidance, retrieval instructions, or context-aware hints without requiring static workspace files.

---

## The Legacy Engine

The built-in `legacy` engine preserves OpenClaw's original behavior:

| Phase | Behavior |
|-------|---------|
| **Ingest** | No-op (session manager handles message persistence directly) |
| **Assemble** | Pass-through (existing sanitize → validate → limit pipeline handles context assembly) |
| **Compact** | Delegates to built-in summarization compaction (single summary + keep recent messages) |
| **After turn** | No-op |

When `plugins.slots.contextEngine` is not set (or set to `"legacy"`), this engine is used automatically.

---

## Plugin Context Engines

A plugin can register a custom context engine using the plugin API:

```typescript
export default function register(api) {
  api.registerContextEngine("my-engine", () => ({
    info: {
      id: "my-engine",
      name: "My Context Engine",
      ownsCompaction: true,
    },

    async ingest({ sessionId, message, isHeartbeat }) {
      return { ingested: true };
    },

    async assemble({ sessionId, messages, tokenBudget }) {
      return {
        messages: buildContext(messages, tokenBudget),
        estimatedTokens: countTokens(messages),
        systemPromptAddition: "Use lcm_grep to search history...",
      };
    },

    async compact({ sessionId, force }) {
      return { ok: true, compacted: true };
    },
  }));
}
```

### The ContextEngine Interface

Required members:

| Member | Kind | Purpose |
|--------|------|---------|
| `info` | Property | Engine id, name, version, and `ownsCompaction` flag |
| `ingest(params)` | Method | Store a single message |
| `assemble(params)` | Method | Build context for a model run |
| `compact(params)` | Method | Summarize/reduce context |

`assemble` returns an `AssembleResult` with:
- `messages` — ordered messages to send to the model
- `estimatedTokens` (required) — OpenClaw uses this for compaction threshold decisions
- `systemPromptAddition` (optional) — prepended to the system prompt

Optional members:

| Member | Purpose |
|--------|---------|
| `bootstrap(params)` | Initialize engine state for a session (called once on first session encounter) |
| `ingestBatch(params)` | Ingest a completed turn as a batch (called after run completes) |
| `afterTurn(params)` | Post-run lifecycle work (persist state, trigger background compaction) |
| `prepareSubagentSpawn(params)` | Set up shared state for a child session (not yet invoked) |
| `onSubagentEnded(params)` | Clean up after a subagent ends |
| `dispose()` | Release resources (called on gateway shutdown or plugin reload) |

---

## ownsCompaction Flag

Controls whether OpenClaw's built-in auto-compaction stays enabled during agent runs:

- **`true`** — Engine owns compaction. OpenClaw disables built-in auto-compaction; the engine's `compact()` handles `/compact`, overflow recovery, and proactive compaction in `afterTurn()`.
- **`false` or unset** — OpenClaw's built-in auto-compaction may still run, but the engine's `compact()` is still called for `/compact` and overflow recovery.

**Two valid plugin patterns:**
1. **Owning mode** — implement your own compaction algorithm and set `ownsCompaction: true`
2. **Delegating mode** — set `ownsCompaction: false` and call `delegateCompactionToRuntime(...)` from `openclaw/plugin-sdk/core`

> A no-op `compact()` is unsafe for an active non-owning engine because it disables the normal `/compact` and overflow-recovery paths.

---

## Configuration Reference

```json5
{
  plugins: {
    slots: {
      // Select the active context engine. Default: "legacy"
      contextEngine: "legacy",
    },
  },
}
```

The slot is exclusive — only one registered context engine is resolved per run. Other enabled `kind: "context-engine"` plugins can still load and register; `plugins.slots.contextEngine` selects which engine id is resolved at runtime.

---

## Relationship to Other Systems

| System | How it relates |
|--------|---------------|
| **Compaction** | One responsibility of the context engine. Legacy engine delegates to built-in summarization. Plugin engines can implement any compaction strategy. |
| **Memory plugins** (`plugins.slots.memory`) | Separate from context engines. Memory plugins provide search/retrieval; context engines control what the model sees. They can work together — a context engine might use memory plugin data during assembly. |
| **Session pruning** | Still runs regardless of which context engine is active (trims old tool results in-memory). |

---

## Tips

- Use `openclaw doctor` to verify your engine is loading correctly.
- If switching engines, existing sessions continue with their current history. The new engine takes over for future runs.
- Engine errors are logged and surfaced in diagnostics. If the engine fails to register or the selected id cannot be resolved, runs fail until you fix the plugin or switch back to `"legacy"`.
- For development, use `openclaw plugins install -l ./my-engine` to link a local plugin directory.

---

## Related Documents

- [Compaction](../05-memory-optimization/context-window-optimization.md)
- [Session Pruning](../05-memory-optimization/session-pruning.md)
- [Plugin Manifest](../07-skills/plugin-manifest.md)
- [Plugin Architecture](../07-skills/plugin-architecture.md)
