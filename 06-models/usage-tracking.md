# Provider Usage Tracking

**Last Updated**: 2026-04-07 (Session 11)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/usage-tracking

## Overview

OpenClaw pulls provider usage/quota **directly from provider endpoints** — no estimates, only real provider-reported windows. Output is normalized to `X% left` for consistent display across providers.

---

## Where It Shows Up

| Surface | What's Shown |
|---------|-------------|
| `/status` in chat | Emoji-rich status card with session tokens + estimated cost (API key only); provider usage as `X% left` for current model provider |
| `/usage off\|tokens\|full` in chat | Per-response usage footer (OAuth shows tokens only) |
| `/usage cost` in chat | Local cost summary aggregated from OpenClaw session logs |
| `openclaw status --usage` | Full per-provider breakdown in CLI |
| `openclaw channels list` | Same usage snapshot alongside provider config (use `--no-usage` to skip) |
| macOS menu bar | "Usage" section under Context (when available) |

### Session-Level Fallback

`/status` and `session_status` fall back to the latest transcript usage entry when the live session snapshot is sparse. That fallback:
- Fills missing token/cache counters
- Recovers the active runtime model label
- Prefers the larger prompt-oriented total when session metadata is missing
- Existing nonzero live values still win

---

## Per-Provider Details

### Anthropic (Claude)

- **Credential**: OAuth tokens in auth profiles
- **Window**: subscription quota

### GitHub Copilot

- **Credential**: OAuth tokens in auth profiles

### Gemini CLI

- **Credential**: OAuth tokens in auth profiles
- **Note**: JSON usage falls back to `stats`; `stats.cached` is normalized into `cacheRead`

### OpenAI Codex

- **Credential**: OAuth tokens in auth profiles; `accountId` used when present

### MiniMax

- **Credential**: API key or MiniMax OAuth auth profile
- **Surfaces**: `minimax`, `minimax-cn`, and `minimax-portal` are treated as the same quota surface
- **Preference order**: stored MiniMax OAuth → `MINIMAX_CODE_PLAN_KEY` → `MINIMAX_CODING_API_KEY` → `MINIMAX_API_KEY`
- **Inversion note**: MiniMax's raw `usage_percent`/`usagePercent` fields mean **remaining** quota — OpenClaw inverts them before display; count-based fields win when present
- Coding-plan window labels come from `window_hours`/`window_minutes` fields, then fall back to `start_time`/`end_time` span
- If `model_remains` is returned, OpenClaw prefers the chat-model entry and includes the model name in the plan label

### Xiaomi MiMo

- **Credential**: API key via env/config/auth store (`XIAOMI_API_KEY`)

### z.ai (GLM)

- **Credential**: API key via env/config/auth store

---

## When Usage Is Hidden

Usage is hidden when no usable provider usage auth can be resolved. Providers can supply plugin-specific usage auth logic; otherwise OpenClaw falls back to matching OAuth/API-key credentials from auth profiles, environment variables, or config.

---

## CLI Commands

```bash
# Full per-provider breakdown
openclaw status --usage

# Channel list with usage (skip usage with --no-usage)
openclaw channels list
openclaw channels list --no-usage

# JSON output for scripting
openclaw status --usage --json
openclaw channels list --json
```

---

## Related

- OAuth token management: [oauth-guide.md](oauth-guide.md)
- Model provider authentication: [provider-authentication.md](provider-authentication.md)
- Model routing: [model-routing.md](model-routing.md)
