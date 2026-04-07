# Gateway Authentication (Model Providers)

**Last Updated**: 2026-04-07 (Session 17 — API keys, OAuth, key rotation, auth order, troubleshooting)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/authentication.md (2026-04-07)

---

## Overview

This page covers **model provider** authentication (API keys, OAuth, Claude CLI reuse, and Anthropic setup-token).

For **gateway connection** authentication (token, password, trusted-proxy), see [Gateway Configuration](gateway-configuration.md) and [Trusted Proxy Auth](trusted-proxy-auth.md).

OpenClaw supports OAuth and API keys for model providers. For always-on gateway hosts, **API keys are usually the most predictable option**.

---

## Recommended Setup (API Key)

1. Create an API key in your provider console
2. Put it on the **gateway host** (the machine running `openclaw gateway`):

```bash
export <PROVIDER>_API_KEY="..."
openclaw models status
```

3. For systemd/launchd daemons, put the key in `~/.openclaw/.env` so the daemon can read it:

```bash
cat >> ~/.openclaw/.env <<'EOF'
<PROVIDER>_API_KEY=...
EOF
```

4. Restart the daemon and re-check:
```bash
openclaw models status
openclaw doctor
```

**Alternative:** Use `openclaw onboard` to store API keys interactively for daemon use.

---

## Anthropic Specifics

### API Key vs. Claude CLI Reuse

- **Anthropic API key** — most predictable setup for long-lived gateway hosts
- **Claude CLI reuse** (`claude -p` / Claude CLI login) — supported and sanctioned by Anthropic staff; preferred path when Claude CLI is available on the host

Anthropic setup-token auth is also supported as a legacy path.

### Manual Token Entry

For any provider (writes `auth-profiles.json` + updates config):
```bash
openclaw models auth paste-token --provider openrouter
```

### SecretRef Auth Profiles

For static credentials using SecretRef objects:
```json5
{
  auth: {
    profiles: {
      "anthropic:work": {
        mode: "api_key",
        keyRef: { source: "env", provider: "default", id: "ANTHROPIC_WORK_KEY" },
      },
    },
  },
}
```

Notes:
- `api_key` credentials can use `keyRef: { source, provider, id }`
- `token` credentials can use `tokenRef: { source, provider, id }`
- OAuth-mode profiles do **not** support SecretRef credentials

---

## Auth Status Commands

```bash
openclaw models status           # check auth status for all providers
openclaw models status --check   # exit 1 when expired/missing, 2 when expiring
openclaw models status --probe   # live auth probes for all providers
openclaw doctor                  # full health check including auth
```

**Probe notes:**
- Rows can come from auth profiles, env credentials, or `models.json`
- If explicit `auth.order.<provider>` omits a stored profile, probe reports `excluded_by_auth_order`
- If OpenClaw cannot resolve a probeable model candidate for a provider, probe reports `status: no_model`
- Rate-limit cooldowns can be model-scoped (a cooling down profile may still be usable for another model on the same provider)

---

## API Key Rotation (Gateway)

Some providers support retrying with alternative keys when an API call hits a rate limit.

**Priority order for multi-key rotation:**
1. `OPENCLAW_LIVE_<PROVIDER>_KEY` (single override)
2. `<PROVIDER>_API_KEYS` (comma-separated list)
3. `<PROVIDER>_API_KEY`
4. `<PROVIDER>_API_KEY_*` (numbered variants)
5. Google providers also check `GOOGLE_API_KEY` as additional fallback

Rules:
- Same key list is deduplicated before use
- OpenClaw retries with next key **only** for rate-limit errors (429, `rate_limit`, `quota`, `resource exhausted`, `ThrottlingException`, `concurrency limit reached`, `workers_ai ... quota limit exceeded`)
- Non-rate-limit errors are **not** retried with alternate keys
- If all keys fail, the final error from the last attempt is returned

---

## Controlling Which Credential Is Used

### Per-Session (Chat Command)

```
/model <alias-or-id>@<profileId>
```

Examples:
- `/model claude-sonnet-4-6@anthropic:work` — pin specific credential
- `/model` or `/model list` — compact picker
- `/model status` — full view with candidates and auth profiles

### Per-Agent (CLI Override)

Set explicit auth profile order for an agent (stored in `auth-state.json`):

```bash
openclaw models auth order get --provider anthropic
openclaw models auth order set --provider anthropic anthropic:default
openclaw models auth order clear --provider anthropic

# Target specific agent
openclaw models auth order get --provider anthropic --agent work
```

Debugging tips:
- `openclaw models status --probe` shows omitted profiles as `excluded_by_auth_order`
- Rate-limit cooldowns can be tied to one model ID rather than the whole provider profile

---

## Automation Scripts

Optional ops scripts for systemd/Termux auth monitoring are documented at `/help/scripts#auth-monitoring-scripts`.

```bash
# Check auth from automation (exits 1=expired/missing, 2=expiring)
openclaw models status --check
```

---

## Troubleshooting

### "No credentials found"

If the Anthropic profile is missing:
1. Configure an Anthropic API key on the **gateway host**
2. Or set up the Anthropic setup-token path
3. Re-check: `openclaw models status`

### Token Expiring/Expired

```bash
openclaw models status    # confirm which profile is expiring
```

If an Anthropic token profile is missing or expired: refresh via setup-token or migrate to an Anthropic API key.

### Rate Limit Cooldowns

If a provider profile is temporarily blocked due to rate limits or billing:
```bash
openclaw models status --probe   # shows cooldown state
openclaw doctor                  # reports auth profiles blocked by billing/credit failures
```

---

## Related Topics

- [Models and Providers](../06-models/models-providers-reference.md) — full provider list
- [Multi-Model Setups](../06-models/multi-model-setups.md) — fallback and routing
- [Delegate Architecture](../06-models/delegate-architecture.md) — Microsoft 365/Google Workspace OAuth delegation
- [Secrets Management](../04-security/secrets-management.md) — SecretRef credential storage
- [API Usage Costs](api-usage-costs.md) — monitoring usage and costs
