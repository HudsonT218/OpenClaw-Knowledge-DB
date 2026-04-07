# Transcript Hygiene

**Last Updated**: 2026-04-07 (Session 36 — added historical behavior section)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/transcript-hygiene.md

---

## Overview

Transcript hygiene applies **in-memory adjustments** to conversation transcripts before context building, satisfying provider requirements without rewriting stored JSONL files. The on-disk transcript is always preserved; adjustments happen only at runtime.

---

## What It Covers

- Tool call sanitization and validation
- Tool result pairing repair
- Turn ordering fixup
- Thought/reasoning signature handling
- Image payload sanitization (downscale/recompress)
- User-input provenance tagging (inter-session messages)

---

## Universal Rules (All Providers)

### Image Sanitization

Image payloads are always sanitized to prevent provider-side rejection due to size limits. Oversized base64 images are downscaled and recompressed.

Configuration:
```json5
{
  agents: {
    defaults: {
      imageMaxDimensionPx: 1200   // default
    }
  }
}
```

### Malformed Tool Calls

Assistant tool-call blocks missing both `input` and `arguments` are dropped before context building to prevent provider rejections.

### Inter-Session Provenance

When an agent sends a prompt via `sessions_send`, the created user turn is persisted with:
- `message.provenance.kind = "inter_session"`

The model receives a prepended `[Inter-session message]` marker (in-memory only).

---

## Provider-Specific Adjustments

| Provider | Key Actions |
|----------|------------|
| **OpenAI / Codex** | Image sanitization only; drop orphaned reasoning signatures |
| **Google / Gemini** | Tool ID sanitization (alphanumeric), result pairing repair, turn validation, ordering fixup |
| **Anthropic / Minimax** | Result pairing repair, synthetic tool results, consecutive user turn merging |
| **Mistral** | Strict tool ID sanitization (9-char alphanumeric max) |
| **OpenRouter Gemini** | Strip non-base64 `thought_signature` values |

---

## Implementation Details

| Component | File |
|-----------|------|
| Policy selection | `src/agents/transcript-policy.ts` |
| Sanitization | `sanitizeSessionHistory` in Google runner |
| Session repair (pre-load) | `repairSessionFileIfNeeded` in `src/agents/session-file-repair.ts` |

---

## Session File Repair

Before loading a session, OpenClaw runs `repairSessionFileIfNeeded` to fix any structural issues in the stored JSONL. This is separate from runtime in-memory hygiene and only runs when needed.

---

## Notes

- All hygiene is **in-memory only** — stored JSONL is never modified by runtime hygiene
- File repair (`repairSessionFileIfNeeded`) may write to disk but only to fix structural corruption
- Hygiene runs before every LLM call, not just on first load

---

## Historical Behavior (Pre-2026.1.22)

Before the 2026.1.22 release, OpenClaw applied multiple layers of transcript hygiene:

- A **transcript-sanitize extension** ran on every context build and could:
  - Repair tool use/result pairing
  - Sanitize tool call IDs (including a non-strict mode that preserved `_`/`-`)
- The runner also performed provider-specific sanitization, which duplicated work
- Additional mutations occurred outside the provider policy, including:
  - Stripping `<final>` tags from assistant text before persistence
  - Dropping empty assistant error turns
  - Trimming assistant content after tool calls

This complexity caused cross-provider regressions (notably `openai-responses` `call_id|fc_id` pairing). The 2026.1.22 cleanup removed the extension, centralized logic in the runner, and made OpenAI **no-touch** beyond image sanitization.

---

## Related Docs

- [session-management.md](../01-getting-started/session-management.md) — Session lifecycle
- [context-guide.md](context-guide.md) — Context window management
- [token-usage-guide.md](../05-memory-optimization/token-use.md) — Token usage and image costs
