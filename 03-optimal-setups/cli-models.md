# CLI: `openclaw models`

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/cli/models.md

---

## Overview

Model discovery, scanning, and configuration (default model, fallbacks, auth profiles).

Related:
- [Providers Reference](../06-models/providers-reference.md)
- [Best Models Ranked](../06-models/best-models-ranked.md)

---

## Common Commands

```bash
openclaw models status
openclaw models list
openclaw models set <model-or-alias>
openclaw models scan
```

---

## `models status`

Shows resolved default/fallbacks plus auth overview.

```bash
openclaw models status
openclaw models status --json
openclaw models status --probe
openclaw models status --check
openclaw models status --agent work
```

When provider usage snapshots are available, includes usage windows and quota snapshots. Current usage-window providers: Anthropic, GitHub Copilot, Gemini CLI, OpenAI Codex, MiniMax, Xiaomi, and z.ai.

**Options:**

| Flag | Description |
|------|-------------|
| `--json` | JSON output with `auth.providers` (env/config/store-aware) and `auth.oauth` (auth-store profile health) |
| `--plain` | Plain text output |
| `--check` | Exit 1=expired/missing, 2=expiring |
| `--probe` | Live probe of configured auth profiles (real requests — may consume tokens) |
| `--probe-provider <name>` | Probe one provider |
| `--probe-profile <id>` | Repeat or comma-separated profile ids |
| `--probe-timeout <ms>` | Probe timeout |
| `--probe-concurrency <n>` | Parallel probe count |
| `--probe-max-tokens <n>` | Max tokens per probe request |
| `--agent <id>` | Inspect a specific agent's model/auth state |

### Probe Status Buckets

| Status | Meaning |
|--------|---------|
| `ok` | Auth working |
| `auth` | Auth failure |
| `rate_limit` | Rate limited |
| `billing` | Billing issue |
| `timeout` | Request timed out |
| `format` | Unexpected response format |
| `unknown` | Unknown error |
| `no_model` | Provider auth exists but no probeable model candidate |

### Probe Detail Codes

| Code | Meaning |
|------|---------|
| `excluded_by_auth_order` | Profile exists but explicit `auth.order.<provider>` omitted it |
| `missing_credential` | Profile present but not eligible |
| `invalid_expires` | Credential has invalid expiry |
| `expired` | Credential expired |
| `unresolved_ref` | SecretRef not resolvable |
| `no_model` | Provider auth exists, no probeable model candidate |

---

## `models set`

```bash
openclaw models set anthropic/claude-opus-4-6
openclaw models set my-alias
```

**Resolution order:**
1. Alias
2. Unique configured-provider match for exact model ID
3. Configured default provider (deprecated fallback)

Model refs are parsed by splitting on the **first** `/`. For OpenRouter-style IDs: `openrouter/moonshotai/kimi-k2`.

---

## Aliases and Fallbacks

```bash
openclaw models aliases list
openclaw models fallbacks list
```

---

## Auth Profiles

```bash
openclaw models auth add
openclaw models auth login --provider <id>
openclaw models auth list
openclaw models auth remove --profile <id>
```

---

## Notes

- `models status` may show `marker(<value>)` in auth output for non-secret placeholders (e.g. `OPENAI_API_KEY`, `secretref-managed`, `minimax-oauth`, `oauth:chutes`, `ollama-local`) instead of masking them as secrets.
- Use `--agent <id>` to inspect a configured agent's model/auth state. When omitted, uses `OPENCLAW_AGENT_DIR`/`PI_CODING_AGENT_DIR` if set, otherwise the configured default agent.
