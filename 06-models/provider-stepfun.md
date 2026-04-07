# StepFun Provider

**Last Updated**: 2026-04-07 (Session 25)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/providers/stepfun.md (2026-04-07)

---

## Overview

StepFun provides the Step-3.5 model family via two provider prefixes: `stepfun` (standard API) and `stepfun-plan` (Step Plan — separate endpoint). Both are bundled with OpenClaw. China and global regional endpoints are available.

---

## Provider Details

| Field | Value |
|-------|-------|
| Provider prefixes | `stepfun`, `stepfun-plan` |
| Auth env var | `STEPFUN_API_KEY` |
| Standard endpoint (China) | `https://api.stepfun.com/v1` |
| Standard endpoint (Global) | `https://api.stepfun.ai/v1` |
| Step Plan endpoint (China) | `https://api.stepfun.com/step_plan/v1` |
| Step Plan endpoint (Global) | `https://api.stepfun.ai/step_plan/v1` |

---

## CLI Setup

Four auth choices for regional × service-type combinations:

```bash
# China Standard
openclaw onboard --auth-choice stepfun-api-key

# Global Standard
openclaw onboard --auth-choice stepfun-global-api-key

# China Step Plan
openclaw onboard --auth-choice stepfun-plan-api-key

# Global Step Plan
openclaw onboard --auth-choice stepfun-plan-global-api-key
```

Non-interactive:

```bash
openclaw onboard --non-interactive \
  --mode local \
  --auth-choice stepfun-api-key \
  --stepfun-api-key "$STEPFUN_API_KEY"
```

---

## Config Snippet

```json5
{
  env: { STEPFUN_API_KEY: "your-key" },
  agents: {
    defaults: {
      model: { primary: "stepfun/step-3.5-flash" },
    },
  },
}
```

---

## Built-in Catalog

| Model ref | Context | Max output | Notes |
|-----------|---------|------------|-------|
| `stepfun/step-3.5-flash` | 262,144 | 65,536 | Available on both `stepfun` and `stepfun-plan` |
| `stepfun-plan/step-3.5-flash-2603` | 262,144 | 65,536 | Step Plan only |

---

## Notes

- A single `STEPFUN_API_KEY` provisions both `stepfun` and `stepfun-plan` simultaneously.
- `step-3.5-flash-2603` is exposed exclusively on the `stepfun-plan` endpoint.
- Both models support reasoning capabilities.

---

## See Also

- [Providers Reference](providers-reference.md)
- [Model Routing](model-routing.md)
- [Provider Authentication](provider-authentication.md)
