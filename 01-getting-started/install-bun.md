# Bun Runtime (Experimental)

**Last Updated**: 2026-04-07 (Session 22)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/bun.md (2026-04-07)

---

## Overview

Bun can be used as an optional local TypeScript runtime for building and testing the OpenClaw codebase. It is **not recommended for production gateway use** due to known compatibility issues.

> **Warning**: Bun is **not recommended for the gateway runtime**. Known issues with WhatsApp and Telegram channels. Use Node.js for production deployments.

---

## What Bun Can Do

- Execute TypeScript directly without compilation
- Act as a package manager (alternative to npm/pnpm)
- Run build commands (`bun run build`)
- Run tests (`bun run vitest run`)

## What Bun Cannot Replace

- **Package management**: pnpm remains the default. Bun **does not support pnpm lockfiles** (`pnpm-lock.yaml` is ignored entirely when using Bun as the package manager).
- **Docs/UI tasks**: Several scripts require pnpm specifically — documentation building and UI-related tasks are not fully supported with Bun.

---

## Installation

```bash
# Install dependencies with Bun
bun install

# Optional: skip lockfile generation
bun install --no-save
```

---

## Development Usage

```bash
# Build
bun run build

# Run tests
bun run vitest run
```

---

## Lifecycle Script Restrictions

Bun restricts lifecycle scripts by default. Two commonly blocked scripts are:
- `@whiskeysockets/baileys` preinstall
- `protobufjs` postinstall

These scripts are **not essential** for the repository but can be explicitly trusted if you encounter runtime issues:

```bash
bun install --trust-scripts @whiskeysockets/baileys protobufjs
```

---

## When to Use Bun

| Use Case | Recommendation |
|----------|---------------|
| TypeScript development locally | OK |
| Running tests | OK |
| Gateway production runtime | **Do not use** — use Node.js |
| WhatsApp or Telegram channels | **Do not use** — known bugs |
| Production deployments | **Do not use** — use Node.js |

---

## Related Topics

- [installation.md](installation.md) — All install methods including Node.js (recommended)
- [linux-setup.md](linux-setup.md) — Linux gateway setup with Node.js
