# Node + tsx Crash: `__name is not a function`

**Last Updated**: 2026-04-07 (Session 40)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/debug/node-issue.md

---

## Overview

Running OpenClaw via Node.js with `tsx` fails at startup with a `TypeError: __name is not a function` error. This is a known Node.js/tsx compatibility issue triggered by esbuild's `keepNames` transform behavior.

---

## Symptom

```
[openclaw] Failed to start CLI: TypeError: __name is not a function
    at createSubsystemLogger (.../src/logging/subsystem.ts:203:25)
    at .../src/agents/auth-profiles/constants.ts:25:20
```

---

## Environment

| Factor | Value |
|--------|-------|
| Node version | v22.x or v25.x (observed on v25.3.0 and v22.22.0) |
| tsx version | 4.21.0 |
| OS | macOS (likely reproduced on other platforms) |
| Trigger | Switched dev scripts from Bun to `tsx` (commit `2871657e`, 2026-01-06) |

---

## Root Cause

`tsx` uses esbuild to transform TypeScript/ESM. esbuild's `keepNames` option emits a `__name` helper and wraps function definitions with `__name(...)`. This helper is not correctly resolved at runtime under certain Node.js versions.

The issue appeared when the project switched from Bun to `tsx` as the dev runtime — the same code worked under Bun because Bun handles the transform differently.

---

## Repro Steps

```bash
# In repo root
node --version
pnpm install
node --import tsx src/entry.ts status
```

**Minimal repro:**
```bash
node --import tsx scripts/repro/tsx-name-repro.ts
```

---

## Node Version Matrix

| Node Version | Result |
|-------------|--------|
| 25.3.0 | Fails |
| 22.22.0 (Homebrew `node@22`) | Fails |
| 24.x | Requires verification |

---

## Fix

**Use a supported Node.js version:** OpenClaw requires **Node v22.14+** with **v24 recommended** for dev/source builds. Node v25.x is not officially supported and may exhibit this and other issues.

```bash
# Check current version
node --version

# Install Node 24 with fnm (recommended)
fnm install 24
fnm use 24

# Or with nvm
nvm install 24
nvm use 24

# Or with mise
mise use node@24
```

See [Node.js Requirements](../01-getting-started/node-js-requirements.md) for full installation instructions.

**If running packaged OpenClaw:** The installer bundles its own Node.js runtime, so you should not encounter this error unless running from a source checkout with a custom Node version.

---

## Related Docs

- [Node.js Requirements](../01-getting-started/node-js-requirements.md) — supported versions and install methods
- [Runtime Errors](runtime-errors.md) — general runtime error reference
- [Installation Errors](installation-errors.md) — install-phase troubleshooting
