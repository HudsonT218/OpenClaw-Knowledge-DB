# Secrets Apply Plan Contract

**Last Updated**: 2026-04-07 (Session 35)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/gateway/secrets-plan-contract.md (2026-04-07)

---

## Overview

The `openclaw secrets apply` command enforces strict validation rules before modifying configuration files. It requires a plan file in JSON format that describes the credential targets to write.

This document describes the plan contract, validation rules, and execution controls.

---

## Plan File Structure

```json
{
  "version": 1,
  "protocolVersion": 1,
  "targets": [
    {
      "type": "models.providers.apiKey",
      "path": "models.providers.openai.apiKey",
      "pathSegments": ["models", "providers", "openai", "apiKey"],
      "providerId": "openai",
      "ref": {
        "source": "env",
        "provider": "openai",
        "id": "OPENAI_API_KEY"
      }
    }
  ]
}
```

### Fields

| Field | Value | Description |
|-------|-------|-------------|
| `version` | 1 | Plan format version |
| `protocolVersion` | 1 | Protocol version |
| `targets` | Array | List of credential targets to apply |

### Target Fields

| Field | Required | Description |
|-------|----------|-------------|
| `type` | Yes | Credential category identifier |
| `path` | Yes | Dot-notation path to the credential |
| `pathSegments` | No | Array form of the path (optional) |
| `providerId` or `accountId` | Yes | Provider/account identifier |
| `ref` | Yes | Source reference (source type, provider, ID) |
| `agentId` | Conditional | Required for `auth-profiles.json` targets |

---

## Supported Target Types

Plan targets are limited to credential paths defined in the [SecretRef Credential Surface](secretref-credential-surface.md) reference:

| Type | Description |
|------|-------------|
| `models.providers.apiKey` | Model provider API key |
| `skills.entries.apiKey` | Skill API key |
| `channels.googlechat.serviceAccount` | Google Chat service account |
| `auth-profiles.api_key.key` | Auth profile API key (requires `agentId`) |

---

## Validation Requirements

Each target must satisfy all these checks before any configuration changes occur:

1. **Type recognized**: Must be a known credential type
2. **Type-path alignment**: Must match the normalized path structure for that type
3. **Non-empty path**: Dot-notation path must not be blank
4. **No forbidden segments**: `__proto__`, `prototype`, `constructor` are rejected
5. **Normalized path match**: Must align with the registered credential shape
6. **Provider/account consistency**: `providerId`/`accountId` must match path encoding
7. **Agent ID for auth-profiles**: Targets writing to `auth-profiles.json` require `agentId`

Invalid targets trigger immediate failure with descriptive error messages. No partial writes occur.

---

## Execution Provider Controls

| Mode | Behavior |
|------|----------|
| Default dry-run | Skips exec checks |
| Default write | Rejects exec providers unless `--allow-exec` is set |
| Dry-run + exec | Requires explicit `--allow-exec` |
| Write + exec | Requires explicit `--allow-exec` |

---

## Operator Commands

```bash
# Validation without changes
openclaw secrets apply --from <plan.json> --dry-run

# Apply changes
openclaw secrets apply --from <plan.json>

# For plans containing executable providers
openclaw secrets apply --from <plan.json> --dry-run --allow-exec
openclaw secrets apply --from <plan.json> --allow-exec
```

---

## Generating Plans

Use the configure wizard to generate plans automatically:

```bash
openclaw secrets configure
```

This creates a valid plan file that can be passed to `secrets apply`. Manual path corrections must align with the validation rules above.

---

## Operator Loop

Complete secrets operator workflow:

```bash
# 1. Check current status
openclaw secrets audit

# 2. Generate plan
openclaw secrets configure

# 3. Dry-run validation
openclaw secrets apply --from <plan.json> --dry-run

# 4. Apply
openclaw secrets apply --from <plan.json>

# 5. Reload (no restart required)
openclaw secrets reload
```

---

## Related Docs

- [Secrets Management](secrets-management.md) — SecretRef providers and credential types
- [SecretRef Credential Surface](secretref-credential-surface.md) — full list of supported credential paths
- [CLI Security & Secrets](../03-optimal-setups/cli-security-secrets.md) — `openclaw secrets` and `openclaw security` CLI reference
