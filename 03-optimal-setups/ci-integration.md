# CI Pipeline Integration

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/ci.md

## Overview

OpenClaw's CI pipeline runs on every push to the main branch and every pull request, using intelligent scope detection to skip expensive jobs when only unrelated areas changed.

---

## Pipeline Structure

The CI pipeline includes **16 distinct jobs** organized in a fail-fast order — inexpensive verification steps complete before resource-intensive operations begin.

### Job Categories

| Category | Description |
|---------|-------------|
| **preflight** | Initiates scope detection; determines which downstream jobs to run |
| **build-artifacts** | Creates reusable build outputs for downstream processes |
| **Type check / lint** | `pnpm check` — fast code quality gate |
| **Unit tests** | `pnpm test` — standard test suite |
| **Docs validation** | `pnpm check:docs` — documentation consistency checks |
| **Platform: Windows** | Windows-specific tests on Windows runners |
| **Platform: macOS** | Apple ecosystem tests on macOS runners |
| **Platform: Android** | Android companion tests |
| **Security checks** | Vulnerability and credential scanning |

---

## Scope Detection

CI uses intelligent scope detection to skip expensive jobs when only unrelated areas changed:

- **Logic**: Lives in `scripts/ci-changed-scope.mjs`
- **Tests**: Covered by unit tests in `src/scripts/ci-changed-scope.test.ts`
- **Effect**: Avoids running macOS or Android jobs when only documentation changed, for example

---

## Runner Infrastructure

| Runner Type | Used For |
|-------------|---------|
| **Ubuntu** | Most Linux-based jobs (default) |
| **Windows** | Platform-specific Windows tests |
| **macOS** | Apple ecosystem testing (app signing, Xcode, etc.) |

---

## Running CI Checks Locally

Replicate CI checks before pushing:

```bash
# Type checking and linting
pnpm check

# Unit tests
pnpm test

# Documentation validation
pnpm check:docs

# Build artifacts (for downstream testing)
pnpm build
```

---

## Scope Logic for Contributors

When modifying the CI pipeline or scope logic:

```bash
# Test scope detection changes locally
node scripts/ci-changed-scope.mjs

# Run scope detection unit tests
pnpm test -- src/scripts/ci-changed-scope.test.ts
```

---

## Related

- [version-history.md](version-history.md) — Release process and version channels
- [plugin-building-guide.md](../07-skills/plugin-building-guide.md) — Plugin development with tests
- [plugin-sdk-testing.md](../07-skills/plugin-sdk-testing.md) — Plugin testing utilities
