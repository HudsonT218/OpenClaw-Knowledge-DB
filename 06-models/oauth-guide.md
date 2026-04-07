# OAuth Guide

**Last Updated**: 2026-04-07 (Session 11)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/oauth

## Overview

OpenClaw supports "subscription auth" via OAuth for providers that offer it. This page covers how the OAuth token exchange works, where tokens are stored, and how to handle multiple accounts.

**Current provider support:**
- **Anthropic**: Claude CLI reuse + `claude -p` usage (Anthropic staff have confirmed this is allowed again). For production, prefer an Anthropic API key
- **OpenAI Codex (ChatGPT OAuth)**: explicitly supported for external tools including OpenClaw
- **GitHub Copilot**: OAuth login via `openclaw models auth login-github-copilot`
- **Gemini CLI**: OAuth tokens via auth profiles

---

## The Token Sink (Why It Exists)

OAuth providers commonly mint a **new refresh token** during login/refresh flows. Some providers can invalidate older refresh tokens when a new one is issued for the same user/app.

**Problem:** Log in via OpenClaw *and* via Claude Code / Codex CLI → one of them randomly gets logged out.

**Solution:** OpenClaw treats `auth-profiles.json` as a **token sink**:
- The runtime reads credentials from one place
- Multiple profiles can be kept and routed deterministically
- When credentials are reused from an external CLI (e.g., Codex CLI), OpenClaw mirrors them with provenance and re-reads that external source instead of rotating the refresh token itself

---

## Storage (Where Tokens Live)

Secrets are stored **per-agent**:

```
~/.openclaw/agents/<agentId>/agent/auth-profiles.json   # main store
~/.openclaw/agents/<agentId>/agent/auth.json             # legacy (api_key entries scrubbed on discovery)
~/.openclaw/credentials/oauth.json                       # legacy import-only (migrated to auth-profiles on first use)
```

All paths also respect `$OPENCLAW_STATE_DIR`.

---

## Anthropic (Claude)

### Current Status

Anthropic staff confirmed OpenClaw-style Claude CLI usage is allowed. OpenClaw treats Claude CLI reuse and `claude -p` usage as sanctioned unless Anthropic publishes a new policy.

**Setup-token remains available** as a supported token-auth path, but OpenClaw now **prefers Claude CLI reuse and `claude -p`** when available.

### Anthropic Setup-Token Flow

1. Run `openclaw onboard` or `openclaw models auth add --provider anthropic`
2. Choose "Anthropic setup-token" or "paste-token" 
3. OpenClaw stores the resulting credential in an auth profile
4. Model selection stays on `anthropic/...`

### Subscription Plan Docs (Anthropic)

For direct Claude Code plan limits:
- Pro/Max plan: `support.claude.com/en/articles/11145838-using-claude-code-with-your-pro-or-max-plan`
- Team/Enterprise: `support.anthropic.com/en/articles/11845131-using-claude-code-with-your-team-or-enterprise-plan`

---

## OpenAI Codex (ChatGPT OAuth)

OpenAI Codex OAuth is explicitly supported for use in external tools like OpenClaw.

### PKCE Flow

1. Generate PKCE verifier/challenge + random `state`
2. Open `https://auth.openai.com/oauth/authorize?...`
3. Try to capture callback on `http://127.0.0.1:1455/auth/callback`
4. If callback can't bind (remote/headless), paste the redirect URL/code
5. Exchange at `https://auth.openai.com/oauth/token`
6. Extract `accountId` from the access token and store `{ access, refresh, expires, accountId }`

Wizard path: `openclaw onboard` → auth choice `openai-codex`

---

## GitHub Copilot

```bash
openclaw models auth login-github-copilot [--yes]
```

---

## Refresh + Expiry

Profiles store an `expires` timestamp. At runtime:
- `expires` in the future → use stored access token
- Expired → refresh under a file lock and overwrite stored credentials
- **Exception:** reused external CLI credentials stay externally managed; OpenClaw re-reads the CLI auth store and never spends the copied refresh token itself

Refresh is **automatic** — no manual token management needed.

---

## Multiple Accounts (Profiles + Routing)

### Option 1: Separate Agents (Preferred)

If "personal" and "work" must never interact, use isolated agents:

```bash
openclaw agents add work
openclaw agents add personal
# Configure auth per-agent via wizard, route chats to the right agent
```

### Option 2: Multiple Profiles in One Agent (Advanced)

`auth-profiles.json` supports multiple profile IDs for the same provider.

**Pick which profile is used:**
- Globally via config ordering (`auth.order`)
- Per-session via `/model ...@<profileId>`

**Session override example:**
```
/model Opus@anthropic:work
```

**List existing profile IDs:**
```bash
openclaw channels list --json    # shows auth[] with profileIds
openclaw models status --json    # shows all configured profiles
```

---

## Provider Auth Commands

```bash
# Interactive login
openclaw models auth add                               # guided wizard

# Provider-specific
openclaw models auth login --provider <name>
openclaw models auth login-github-copilot --yes
openclaw models auth setup-token --provider <name>    # interactive TTY
openclaw models auth paste-token --provider <name>    # paste manually

# View/manage auth order
openclaw models auth order get --provider anthropic
openclaw models auth order set --provider anthropic profile-a profile-b
openclaw models auth order clear --provider anthropic
```

---

## Related

- Model failover + rotation: [../06-models/provider-authentication.md](provider-authentication.md)
- Secrets management (SecretRefs): [../04-security/secrets-management.md](../04-security/secrets-management.md)
- Provider usage tracking: [usage-tracking.md](usage-tracking.md)
