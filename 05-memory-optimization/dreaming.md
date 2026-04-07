# Dreaming (Experimental)

**Last Updated**: 2026-04-07 (Session 7)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/dreaming

## Overview

Dreaming is the **background memory consolidation** system in the `memory-core` plugin. It helps OpenClaw move strong short-term signals into durable long-term memory (`MEMORY.md`) while keeping the process explainable and reviewable.

**Dreaming is opt-in and disabled by default.**

---

## What Dreaming Writes

Two kinds of output:

| Output | Location | Purpose |
|--------|----------|---------|
| Machine state | `memory/.dreams/` | Recall store, phase signals, ingestion checkpoints, locks |
| Human-readable | `DREAMS.md` (+ optional phase reports) | Dream diary for review in Dreams UI |

Long-term promotion writes only to `MEMORY.md`. Phase reports go to `memory/dreaming/<phase>/YYYY-MM-DD.md`.

---

## Three-Phase Model

| Phase | Purpose | Writes to MEMORY.md |
|-------|---------|---------------------|
| Light | Sort and stage recent short-term material | No |
| Deep | Score and promote durable candidates | Yes |
| REM | Reflect on themes and recurring ideas | No |

Each full sweep runs phases in order: **light → REM → deep**.

### Light Phase

- Reads recent daily memory signals and recall traces
- Deduplicates and stages candidate lines
- Records reinforcement signals for deep ranking
- Writes a managed `## Light Sleep` block to `DREAMS.md`

### Deep Phase

- Ranks candidates using weighted scoring and threshold gates
- Requires `minScore`, `minRecallCount`, and `minUniqueQueries` to pass
- Rehydrates snippets from live daily files (skips stale/deleted entries)
- Appends promoted entries to `MEMORY.md`
- Writes a `## Deep Sleep` summary to `DREAMS.md`

### REM Phase

- Builds theme and reflection summaries from recent traces
- Writes a managed `## REM Sleep` block to `DREAMS.md`
- Records REM reinforcement signals used by deep ranking

---

## Deep Ranking Signals

Deep phase uses six weighted base signals plus phase reinforcement:

| Signal | Weight | Description |
|--------|--------|-------------|
| Relevance | 0.30 | Average retrieval quality for the entry |
| Frequency | 0.24 | How many short-term signals the entry accumulated |
| Query diversity | 0.15 | Distinct query/day contexts that surfaced it |
| Recency | 0.15 | Time-decayed freshness score |
| Consolidation | 0.10 | Multi-day recurrence strength |
| Conceptual richness | 0.06 | Concept-tag density from snippet/path |

Light and REM phase hits add a small recency-decayed boost from `memory/.dreams/phase-signals.json`.

---

## Scheduling

When enabled, `memory-core` auto-manages one cron job for a full dreaming sweep.

| Setting | Default |
|---------|---------|
| `dreaming.frequency` | `0 3 * * *` (3 AM daily) |

---

## Quick Start

Enable with default 3 AM sweep:

```json5
{
  "plugins": {
    "entries": {
      "memory-core": {
        "config": {
          "dreaming": {
            "enabled": true
          }
        }
      }
    }
  }
}
```

Enable with custom cadence and timezone:

```json5
{
  "plugins": {
    "entries": {
      "memory-core": {
        "config": {
          "dreaming": {
            "enabled": true,
            "timezone": "America/Los_Angeles",
            "frequency": "0 */6 * * *"
          }
        }
      }
    }
  }
}
```

---

## Chat Commands

```
/dreaming status   (show current state)
/dreaming on
/dreaming off
/dreaming help
```

---

## CLI Commands

```bash
# Preview what would be promoted (dry run)
openclaw memory promote

# Apply promotions to MEMORY.md
openclaw memory promote --apply

# Limit to top 5 candidates
openclaw memory promote --limit 5

# Deep status with candidate details
openclaw memory status --deep

# Explain why a specific entry would/would not promote
openclaw memory promote-explain "router vlan"
openclaw memory promote-explain "router vlan" --json

# Preview REM reflections and candidate truths without writing
openclaw memory rem-harness
openclaw memory rem-harness --json
```

---

## Key Defaults

All settings under `plugins.entries.memory-core.config.dreaming`:

| Key | Default |
|-----|---------|
| `enabled` | `false` |
| `frequency` | `0 3 * * *` |
| `timezone` | (gateway local) |

Phase policy, thresholds, and storage behavior are internal (not user-facing config). See [Memory configuration reference](https://docs.openclaw.ai/reference/memory-config#dreaming-experimental) for the full key list.

---

## Dreams UI

When enabled, the Gateway **Dreams** tab shows:

- Current dreaming enabled state
- Phase-level status and managed-sweep presence
- Short-term, long-term, and promoted-today counts
- Next scheduled run timing
- Expandable Dream Diary reader backed by `doctor.memory.dreamDiary`

---

## Dream Diary

After each phase has enough material, `memory-core` runs a best-effort background subagent turn and appends a short diary entry to `DREAMS.md`. This is for human reading in the Dreams UI — not a promotion source.

---

## Related

- [Session History Management](session-history-management.md) — session lifecycle and reset
- [Context Window Optimization](context-window-optimization.md) — compaction and pruning
