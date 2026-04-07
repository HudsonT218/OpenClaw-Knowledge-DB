# Agent Bootstrapping

**Last Updated**: 2026-04-07 (Session 19)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/bootstrapping.md

---

## Overview

Bootstrapping is the **first-run** ritual that prepares an agent workspace and collects identity details. It happens after onboarding, when the agent starts for the first time.

---

## What Bootstrapping Does

On the first agent run, OpenClaw bootstraps the workspace (default `~/.openclaw/workspace`):

1. Seeds `AGENTS.md`, `BOOTSTRAP.md`, `IDENTITY.md`, `USER.md`
2. Runs a short Q&A ritual (one question at a time)
3. Writes identity + preferences to `IDENTITY.md`, `USER.md`, `SOUL.md`
4. Removes `BOOTSTRAP.md` when finished — so it only runs once

---

## Where It Runs

Bootstrapping always runs on the **gateway host**. If the macOS app connects to a remote Gateway, the workspace and bootstrapping files live on that remote machine.

**Important:** When the Gateway runs on another machine, edit workspace files on the gateway host (e.g., `user@gateway-host:~/.openclaw/workspace`).

---

## Related Docs

- [Agent Workspace](agent-workspace.md) — workspace layout
- [Persona Files](persona-files.md) — SOUL.md, AGENTS.md, USER.md format
- [CLI Onboarding](onboarding-cli.md) — the onboarding flow that precedes bootstrapping
