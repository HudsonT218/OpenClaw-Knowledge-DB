# DREAMS.md Reference

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/memory
- https://docs.openclaw.ai/web/control-ui (Dream Diary reader panel)
- https://github.com/openclaw/openclaw/releases/tag/v2026.4.5

## Overview

`DREAMS.md` is an optional, experimental file in the agent's workspace that serves as the **dream diary** — a human-readable log of the dreaming system's consolidation decisions. It records what was promoted from short-term daily notes to the permanent `MEMORY.md`, what was reviewed and passed over, and the results of historical backfill operations.

**Introduced in**: v2026.4.5 (alongside the full dreaming system)
**Location**: `~/.openclaw/workspace/DREAMS.md` (or per-agent workspace)
**Written by**: The dreaming consolidation system automatically
**Read by**: Humans (for review), the Control UI Dream Diary reader panel

---

## Purpose and Role in the Memory System

The memory pipeline has three tiers:

```
Daily notes (memory/YYYY-MM-DD.md)
       ↓  [dreaming sweep scores candidates]
Short-term dreaming store
       ↓  [thresholded gates: score + frequency + diversity]
MEMORY.md (permanent)
       ↓  [human-reviewable log of all decisions]
DREAMS.md (audit trail)
```

DREAMS.md is the audit trail for this pipeline. It does NOT contain memory itself — it contains records of what was considered for promotion and why.

---

## How the Dreaming System Works

### Trigger

The dreaming sweep runs as a background scheduled job (auto-managed cron). Default schedule: nightly (community-observed: typically around 3:00 AM local time). The job is triggered via the cron system and runs as a "silent turn" — no visible chat activity.

### Process

1. **Collect**: Gather candidates from `memory/YYYY-MM-DD.md` daily notes and the short-term dreaming store
2. **Score**: Evaluate each candidate against three gates:
   - **Score gate**: Overall importance score (frequency of appearance, relevance)
   - **Recall frequency gate**: How often the item has been retrieved via `memory_search`
   - **Query diversity gate**: Breadth of different contexts/queries that surfaced this item
3. **Promote**: Items passing all three gates are appended to `MEMORY.md`
4. **Log**: DREAMS.md receives a summary of the sweep — promotions, rejections, and reasoning
5. **Grounded backfill** (if enabled): Replays historical daily notes through the scoring pipeline, staging results for human review before promoting

### Grounded Backfill

A special sub-feature that replays older `memory/YYYY-MM-DD.md` entries (not just recent ones) through the scoring process. Key behaviors:
- Results are **staged** first — they appear in DREAMS.md before reaching MEMORY.md
- Humans can review the staged entries and roll back any unwanted promotions without affecting normal operations
- Useful when first enabling the dreaming system on an existing long-running agent

---

## DREAMS.md File Format

The file follows an append-only diary format. Each sweep run adds a new dated entry:

```markdown
# DREAMS.md

## Dream Diary — [YYYY-MM-DD HH:MM]

### Sweep Summary
- Candidates evaluated: 23
- Promoted to MEMORY.md: 4
- Staged for review: 2
- Passed over: 17

### Promoted

**[YYYY-MM-DD]** User prefers Python over JavaScript for scripting tasks.
- Score: 0.87 | Recall frequency: 7 | Query diversity: 4 contexts
- Source: memory/2026-04-01.md, memory/2026-04-03.md, memory/2026-04-06.md

**[YYYY-MM-DD]** Primary work project is ~/projects/acme-api; PostgreSQL 16 on localhost.
- Score: 0.91 | Recall frequency: 12 | Query diversity: 6 contexts
- Source: memory/2026-03-28.md, memory/2026-04-02.md

### Staged for Review (Grounded Backfill)

**[2026-02-14]** User was working on the billing module refactor.
- Status: STAGED — verify if still relevant before promotion

### Passed Over (samples)

- "Discussed weather for Tuesday" — Score: 0.21 (below threshold)
- "Quick fix to sort a list" — Recall: 1 (below frequency threshold)
```

Note: The exact format may vary by version. The content above is based on the documented structure and community observations — the official docs confirm category structure but do not specify exact field names.

---

## Configuration

Dreaming is enabled and tuned via the memory plugin config:

```json5
{
  plugins: {
    entries: {
      "memory-core": {
        enabled: true,
        dreaming: {
          enabled: true,
          // Gate thresholds (exact parameter names are community-observed;
          // verify with `openclaw config schema` for authoritative names)
          scoreThreshold: 0.7,      // minimum importance score (0.0–1.0)
          recallFrequency: 3,       // minimum times recalled in memory_search
          queryDiversity: 2,        // minimum distinct query contexts
          // Schedule as cron expression
          schedule: "0 3 * * *",    // nightly at 3:00 AM
          // Grounded backfill
          groundedBackfill: {
            enabled: false,          // enable to replay historical notes
            stageFirst: true         // stage for human review before promoting
          }
        }
      }
    }
  }
}
```

**Important**: The exact configuration parameter names (`scoreThreshold`, `recallFrequency`, `queryDiversity`) are based on documentation descriptions. Run `openclaw config schema` to get the authoritative JSON Schema with exact field names.

---

## Reviewing DREAMS.md

### Via CLI

```bash
# Read the full dream diary
cat ~/.openclaw/workspace/DREAMS.md

# Review recent dream entries (last 50 lines)
tail -50 ~/.openclaw/workspace/DREAMS.md

# Count total promotions logged
grep -c "Promoted" ~/.openclaw/workspace/DREAMS.md

# Review for a specific date
grep -A 30 "2026-04-08" ~/.openclaw/workspace/DREAMS.md
```

### Via Control UI

The Control UI includes a **Dream Diary reader panel** under the Memory section:
- Browse DREAMS.md entries chronologically
- Review promotion decisions
- Inspect what was promoted to MEMORY.md

Access at: `http://127.0.0.1:18789/` → Memory → Dream Diary

---

## Relationship to MEMORY.md

DREAMS.md and MEMORY.md serve different purposes:

| File | Purpose | Written by | Read by |
|------|---------|------------|---------|
| `MEMORY.md` | Permanent durable facts | Agent + dreaming system | Agent (every session) |
| `memory/YYYY-MM-DD.md` | Daily short-term notes | Agent | Agent (today + yesterday) |
| `DREAMS.md` | Audit log of consolidation decisions | Dreaming system only | Humans |

DREAMS.md does NOT get loaded into agent context automatically. It is for human oversight only.

---

## Practical Recommendations

1. **Review weekly**: Scan DREAMS.md weekly to verify promotions make sense
2. **Prune stale entries**: Old DREAMS.md entries can be archived or deleted — the file is an audit log, not a knowledge base
3. **Check staged items**: After enabling grounded backfill, review staged entries before they promote
4. **Roll back bad promotions**: If DREAMS.md shows a bad promotion made it to MEMORY.md, edit MEMORY.md directly to remove it
5. **Tune thresholds**: If too much is being promoted (noise), raise `scoreThreshold`; if too little, lower it

---

## Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| DREAMS.md never created | Dreaming not enabled | Set `dreaming.enabled: true` in plugin config |
| DREAMS.md empty after enabling | No qualifying candidates yet | Lower thresholds or wait for more daily notes to accumulate |
| Too much noise promoted | Thresholds too low | Increase `scoreThreshold` (try 0.8+) |
| Too little promoted | Thresholds too high | Lower `scoreThreshold` or `recallFrequency` |
| Dreaming not running | Cron job not registered | Check `openclaw cron status` for dream job |

```bash
# Check if dreaming cron job is scheduled
openclaw cron status | grep dream

# Manually trigger a dreaming sweep
openclaw cron run dream-consolidation
```

---

## Related Topics

- [memory-system.md](memory-system.md) — Full memory system overview
- [../03-optimal-setups/cron-and-automation.md](../03-optimal-setups/cron-and-automation.md) — Cron system (dreaming schedule)
- [../03-optimal-setups/control-ui-dashboard.md](../03-optimal-setups/control-ui-dashboard.md) — Dream Diary panel in Control UI
- [workspace-management.md](workspace-management.md) — Workspace file layout
