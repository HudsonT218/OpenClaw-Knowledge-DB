# Token Use and Costs

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/token-use.md

---

## Overview

OpenClaw tracks **tokens**, not characters. Tokens are model-specific, but most OpenAI-style models average ~4 characters per token for English text.

Understanding token usage helps you reduce costs, avoid context limit errors, and tune performance for long-running sessions.

---

## What's in the System Prompt

OpenClaw assembles its own system prompt on every run. It includes:

| Section | Notes |
|---------|-------|
| Tool list + short descriptions | All enabled tools |
| Skills list (metadata only) | Instructions loaded on demand via `read` |
| Self-update instructions | Always present |
| Workspace files | `AGENTS.md`, `SOUL.md`, `TOOLS.md`, `IDENTITY.md`, `USER.md`, `HEARTBEAT.md`, `BOOTSTRAP.md` (first run), `MEMORY.md` (if present) |
| Time | UTC + user timezone |
| Reply tags + heartbeat behavior | Runtime behavior |
| Runtime metadata | Host/OS/model/thinking |

**Limits:**
- Per-file: `agents.defaults.bootstrapMaxChars` (default: 20,000)
- Total bootstrap: `agents.defaults.bootstrapTotalMaxChars` (default: 150,000)
- `memory/*.md` files are NOT auto-injected — only loaded via memory tools on demand

See full breakdown in [System Prompt Guide](../03-optimal-setups/system-prompt-guide.md).

---

## What Counts in the Context Window

Everything the model receives counts toward the context limit:

- System prompt (all sections above)
- Conversation history (user + assistant messages)
- Tool calls and tool results
- Attachments/transcripts (images, audio, files)
- Compaction summaries and pruning artifacts
- Provider wrappers or safety headers

**Images**: OpenClaw downscales transcript/tool image payloads before provider calls. Tune with `agents.defaults.imageMaxDimensionPx` (default: `1200`).

For a breakdown by file, use `/context list` or `/context detail` in chat.

---

## Viewing Token Usage

### In-chat commands

| Command | Output |
|---------|--------|
| `/status` | Status card with session model, context usage, last response tokens, estimated cost (API key only) |
| `/usage off\|tokens\|full` | Append a per-response usage footer to every reply (persists per session) |
| `/usage cost` | Show a local cost summary from OpenClaw session logs |

Note: OAuth auth **hides cost** (shows tokens only, not dollars).

### CLI

```bash
openclaw status --usage       # Usage for current session
openclaw channels list         # Provider quota windows (X% left)
```

Quota window tracking: Anthropic, GitHub Copilot, Gemini CLI, OpenAI Codex, MiniMax, Xiaomi, z.ai.

---

## Cost Estimation

Costs are estimated from model pricing config:

```
models.providers.<provider>.models[].cost
```

Fields (USD per 1M tokens):
- `input`
- `output`
- `cacheRead`
- `cacheWrite`

If pricing is missing, OpenClaw shows tokens only. OAuth tokens never show dollar cost.

---

## Context Usage vs Token Usage

- **Context usage** (`/status`, `/context list`): what the model *receives* this turn — system prompt + history + current message
- **Token usage** (`/usage`, `/status` response section): what was consumed — input tokens + output tokens

Use `/context detail` to see which files and sections are contributing to prompt size.

---

## Tips for Reducing Token Pressure

| Strategy | Command / Config |
|----------|-----------------|
| Summarize long sessions | `/compact` |
| Trim images in sessions | Lower `agents.defaults.imageMaxDimensionPx` |
| Reduce skill metadata | Keep skill descriptions short |
| Use smaller models for exploration | `/model gpt-4o-mini` |
| Enable cache-TTL pruning | `contextPruning.mode: "cache-ttl"` |
| Prune old tool results | `contextPruning` settings |
| Remove unused workspace files | Delete/shorten TOOLS.md, HEARTBEAT.md |

---

## Anthropic 1M Context Beta

OpenClaw can inject the required `anthropic-beta` header for the Anthropic 1M context window beta:

```yaml
agents:
  defaults:
    models:
      "anthropic/claude-opus-4-6":
        params:
          context1m: true
```

Maps to `context-1m-2025-08-07` beta header. Requirements:
- Credential must be eligible for long-context usage
- Does **not** work with OAuth/subscription tokens (`sk-ant-oat-*`)

---

## Cache and Token Cost Interaction

Prompt caching significantly reduces effective input token costs:

- **Anthropic**: cache reads are cheaper than input tokens; cache writes are billed at a higher multiplier
- **OpenAI**: cached tokens (from `prompt_tokens_details.cached_tokens`) reduce effective input cost

Keep heartbeat at ~55 minutes to stay within the 1-hour cache TTL and avoid repeated cache write costs.

See [Prompt Caching](prompt-caching.md) for full caching configuration.

---

## Related

- [Prompt Caching](prompt-caching.md) — reduce costs with prompt caching
- [Context Window Optimization](context-window-optimization.md) — context management
- [System Prompt Guide](../03-optimal-setups/system-prompt-guide.md) — what's in the system prompt
- [Usage Tracking](../06-models/usage-tracking.md) — per-provider quota tracking
