# Auth Credential Semantics

**Last Updated**: 2026-04-07 (Session 29 — new doc from official auth-credential-semantics reference)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/auth-credential-semantics.md

## Overview

This page documents how OpenClaw resolves, validates, and selects credentials for provider authentication. Understanding this is essential for multi-key setups, SecretRef usage, and diagnosing `missing_credential` or `excluded_by_auth_order` errors.

---

## Credential Sources

Credentials are resolved from three sources, in this priority order:

1. **Auth profiles** — explicit entries in `auth.profiles` in `openclaw.json`
2. **Environment variables** — e.g., `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`
3. **models.json** — legacy per-provider credential store

---

## Credential Types

### API Key (type: `"api_key"`)

Stores a raw token value. Two storage mechanisms:

| Mechanism | Field | Description |
|-----------|-------|-------------|
| Inline | `token` | The key value directly in config |
| Reference | `tokenRef` | Pointer to an external secret (SecretRef) |

At least one of `token` or `tokenRef` must be present. Both absent → profile skipped as ineligible.

### OAuth (type: `"oauth"`)

OAuth credentials use a separate flow and **cannot** use SecretRef-backed `keyRef` or `tokenRef` inputs. Violations cause a hard startup failure rather than graceful degradation.

---

## Expiration Handling

Credentials may include an `expires` timestamp (epoch milliseconds). Validation rules:

| Condition | Result |
|-----------|--------|
| Valid timestamp in the future | Profile is eligible |
| Timestamp in the past | Profile marked `expired` |
| Invalid value (NaN, 0, negative, non-finite, wrong type) | Profile marked `invalid_expires` |
| No `expires` field | No expiry check |

Reference-backed tokens do **not** bypass expiration checks.

---

## Auth Profile Resolution Order

The `auth.order.<provider>` config field controls which profiles are tried and in what sequence:

```json5
{
  auth: {
    order: {
      anthropic: ["key1", "key2", "key3"],
    },
    profiles: [
      { provider: "anthropic", id: "key1", type: "api_key", token: "sk-ant-..." },
      { provider: "anthropic", id: "key2", type: "api_key", tokenRef: { type: "env", name: "ANTHROPIC_KEY2" } },
    ],
  },
}
```

Profiles **omitted** from `auth.order` are not silently attempted as fallbacks — they are skipped with reason code `excluded_by_auth_order`. This ensures predictable, deterministic credential selection.

---

## Reason Codes

The credential probe mechanism returns structured reason codes:

| Code | Meaning |
|------|---------|
| `missing_credential` | No matching credential found for the provider |
| `unresolved_ref` | A `tokenRef` SecretRef could not be resolved |
| `expired` | Credential has passed its `expires` timestamp |
| `invalid_expires` | The `expires` field has an invalid value |
| `excluded_by_auth_order` | Profile exists but was not included in `auth.order` |
| `no_model` | No model is configured for this provider |

---

## SecretRef Constraints

SecretRef objects (for pulling secrets from env vars, files, or secret managers) are **only** supported for static credentials (`type: "api_key"`). Constraints:

- ✅ `tokenRef: { type: "env", name: "MY_API_KEY" }` — valid
- ✅ `tokenRef: { type: "file", path: "/run/secrets/api_key" }` — valid
- ❌ OAuth profiles with `keyRef` or `tokenRef` — causes hard startup failure
- See [secretref-credential-surface.md](secretref-credential-surface.md) for the full credential path map

---

## Multi-Key Rotation

For high-volume setups, list multiple profiles and configure `auth.order` to use them round-robin:

```json5
{
  auth: {
    order: {
      anthropic: ["key1", "key2", "key3"],
    },
    profiles: [
      { provider: "anthropic", id: "key1", type: "api_key", token: "sk-ant-abc" },
      { provider: "anthropic", id: "key2", type: "api_key", token: "sk-ant-def" },
      { provider: "anthropic", id: "key3", type: "api_key", token: "sk-ant-ghi" },
    ],
  },
}
```

OpenClaw selects the oldest-used profile within each type (round-robin on age). See also [model-failover.md](../03-optimal-setups/model-failover.md) for failover behavior.

---

## Related Topics
- [api-key-management.md](api-key-management.md) — Managing API keys
- [secretref-credential-surface.md](secretref-credential-surface.md) — Full SecretRef credential path map
- [model-failover.md](../03-optimal-setups/model-failover.md) — Failover and backoff behavior
- [oauth-guide.md](../03-optimal-setups/oauth-guide.md) — OAuth credential setup
- [provider-authentication.md](../06-models/provider-authentication.md) — Per-provider auth setup
