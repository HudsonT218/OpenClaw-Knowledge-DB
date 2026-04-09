# Migration and Upgrade Guide

**Last Updated**: 2026-04-08 (Cycle 16)
**Confidence**: Verified (upgrade command, breaking changes list) + Community-reported (specific issue workarounds)
**Sources**:
- https://blink.new/blog/openclaw-update-upgrade-guide-2026
- https://www.xugj520.cn/en/archives/openclaw-2026-migration-configuration-security-task-flow.html
- https://github.com/openclaw/openclaw/issues/35957
- https://github.com/openclaw/openclaw/issues/34810
- https://managemyclaw.com/blog/openclaw-update-survival-guide/

## Overview

OpenClaw releases multiple versions per week. Most updates are safe, but some carry breaking changes to config schema, tool permissions, or plugin APIs. This guide covers the safe upgrade procedure, breaking changes by version, and rollback steps.

---

## Standard Upgrade Procedure

```bash
# 1. Back up your state directory FIRST
openclaw backup create --verify

# 2. Run the built-in updater
openclaw update
```

`openclaw update` auto-detects your install type (npm, brew, source), downloads the latest release, runs config migration (`openclaw doctor`), and restarts the gateway.

### Alternative for npm installs

```bash
npm install -g openclaw@latest
openclaw doctor       # migrate config keys
openclaw gateway restart
```

### Pre-update backup (manual)

```bash
tar -czf openclaw-state-backup-$(date +%Y%m%d).tgz ~/.openclaw
```

Store this in an encrypted location (1Password, AWS Secrets Manager, encrypted S3) — it contains API keys and conversation history.

---

## Config Migration Commands

```bash
# Validate config before restart
openclaw config validate

# Auto-migrate deprecated keys
openclaw doctor
openclaw doctor --fix   # attempt auto-fix of known issues

# Check current profile
openclaw config get tools
openclaw config get agents
```

**Important**: `openclaw doctor --fix` does not always succeed. Known failure mode: it reports legacy config keys but does not rename them. Manual edits are sometimes required (see breaking changes below).

---

## Breaking Changes by Version

Always check for `BREAKING CHANGE:` labels on the [GitHub Releases](https://github.com/openclaw/openclaw/releases) page before any production upgrade.

---

### v2026.3.31 — "Task Brain" — 6 Security-Critical Breaking Changes

This release introduced the centralized task control plane and the most significant security hardening since v2026.3.2. All six breaking changes are security-motivated.

**1. Semantic Approval Categories (replaces name-based allowlisting)**

The exec approval system no longer allows-by-name. The new model:
- Read-only operations (`search`, `read`) auto-approve
- Tools with indirect execution capabilities (e.g., `eval` in awk/find/xargs, `tsx`, `jiti`) require explicit confirmation

Symptom: Existing "always allow" rules may no longer fire. Commands that previously auto-approved prompt for confirmation.

Fix: Review and update `exec-approvals.json`. Run `openclaw doctor --fix` to migrate what can be automated.

**2. Fail-Closed Plugin Installation**

Dangerous code patterns in plugins now block installation by default.

Symptom: `openclaw skills install <slug>` fails with a dangerous code detection error.

Fix: If you trust the plugin, use:
```bash
openclaw skills install <slug> --dangerously-force-unsafe-install
```

Do not use this flag without reviewing the plugin source.

**3. Gateway Authentication Tightened**

- Mixed shared token configurations are eliminated
- Node (device) commands are restricted to post-pairing only
- Node-triggered task surfaces are reduced

Symptom: Node devices that previously issued certain commands receive auth errors.

Fix: Re-pair affected node devices after updating.

**4. Environment Variable Injection Blocked**

Request-level environment variables can no longer override:
- Docker endpoints
- TLS root certificates
- Python package indexes (`PIP_INDEX_URL`, etc.)
- Compiler paths

Symptom: Custom plugins or hooks that set these variables via request-level injection stop working.

Fix: Move such overrides to gateway-level config or system environment.

**5. Approval Bypass Closed (caffeinate, sandbox-exec)**

The `caffeinate` and `sandbox-exec` macOS utilities were previously exploitable as approval bypass vectors. Both now require explicit exec approval.

**6. Inline eval Detection**

Inline `eval` patterns in command carriers (awk, find, xargs, make) are now detected and blocked by the exec approval system.

**Post-upgrade checklist for v2026.3.31:**
1. `openclaw doctor --fix`
2. Review `exec-approvals.json` — approval categories changed
3. Test that installed skills still load: `openclaw skills list`
4. Re-pair any node devices that show auth errors
5. Review custom plugin HTTP routes for scope changes

**Security patches**: CVE-2026-32978, CVE-2026-32987, CVE-2026-32916, CVE-2026-32973 are all fixed in v2026.3.11 (the sub-version leading to this release).

---

### v2026.4.2

**xAI Search config path moved:**

| Old path | New path |
|----------|----------|
| `tools.web.x_search.*` | `plugins.entries.xai.config.xSearch.*` |

Auth now uses `XAI_API_KEY` env var or `plugins.entries.xai.config.webSearch.apiKey`.

**Firecrawl web fetch path moved:**

| Old path | New path |
|----------|----------|
| `tools.web.fetch.firecrawl.*` | `plugins.entries.firecrawl.config.webFetch.*` |

**Security hardening (may affect existing configs):**
- `PATH`, `PYTHONPATH`, and language runtime paths can no longer be overridden via env injection
- `.env` files cannot redirect `OPENCLAW_PINNED_PYTHON`
- Local file paths are now strictly restricted to designated roots
- Webhook handlers require `safeEqualSecret` helper (affects custom plugin code)

**Exec permission defaults changed:**
- Review `exec-approvals.json` for any invalid enum values
- Fields: `security`, `ask`, `askFallback`

**New `openclaw flows` commands (Task Flow):**
```bash
openclaw flows                        # list all Task Flow states
openclaw flows recover <flow-id>      # recover after abnormal interrupt
```

**Post-upgrade checklist for v2026.4.2:**
1. `openclaw doctor --fix`
2. Test xAI and Firecrawl with a sample query
3. Review `exec-approvals.json` for invalid enum values
4. Run `openclaw flows` to verify Task Flow states
5. Test Telegram button rendering and WhatsApp push if applicable

---

### v2026.3.2 — Three Simultaneous Breaking Changes

This version is widely considered the most disruptive single release. Three breaking changes landed at once:

**1. Tool profile changed to `messaging` by default**

New local installs default `tools.profile` to `"messaging"`, stripping read, write, and exec access.

Symptom: Agent says it has no filesystem tools, cannot create files or run commands.

Fix:
```bash
openclaw config set tools.profile "coding"
# Or edit openclaw.json directly:
# tools: { profile: "coding" }
openclaw gateway restart
```

See GitHub issue #34810 for full details.

**2. ACP dispatch enabled by default**

Automatic routing via ACP became enabled. If you are not using ACP (most users), this causes unexpected behavior.

Fix:
```bash
openclaw config set acp.dispatch.enabled false
```

**3. Plugin API: `registerHttpHandler()` removed**

The function was replaced with `registerHttpRoute({ path, auth, handler })`. Affects any custom plugins that register HTTP endpoints. Update plugin code accordingly.

---

### v2026.3.3 — Config Schema Mismatch

Immediately following v2026.3.2, some config keys from 3.2 were rejected in 3.3:

- `autoApproveDevices` — rejected
- `requirePairing` — rejected

These were renamed. `openclaw doctor --fix` did not always handle the rename correctly.

Manual fix: Rename `allow` → `enabled` in relevant sections, and nest TTS provider configs under `providers`.

---

### v2026.3.8 and v2026.3.13

Both introduced runtime and channel reliability failures within 24 hours of release. If you experienced widespread channel failures or gateway crashes after upgrading to these versions, roll back to the previous stable version.

---

## Rollback Procedure

```bash
# 1. Identify the previous stable version
# Check: https://github.com/openclaw/openclaw/releases

# 2. Reinstall
npm install -g openclaw@<version>
# Or:
brew install openclaw@<version>  # if using Homebrew

# 3. Restore backup
tar -xzf openclaw-state-backup-$(date +%Y%m%d).tgz -C /

# 4. Migrate and restart
openclaw doctor
openclaw gateway restart

# 5. Clear version mismatch warning if needed
openclaw config unset meta.lastTouchedVersion
```

---

## Docker Upgrade Notes

For Docker deployments, skills baked into image layers are wiped during image rebuild. Always manage skills via mounted volumes:

```yaml
volumes:
  - ~/.openclaw/skills:/root/.openclaw/skills
```

To upgrade a Docker deployment:
```bash
docker pull openclaw/openclaw:latest
docker compose down
docker compose up -d
docker exec -it openclaw openclaw doctor
```

---

## Skill Persistence Across Upgrades

| Install type | Custom skills survive? |
|-------------|----------------------|
| npm/brew/source | Yes — `~/.openclaw/skills/` is not touched |
| Docker (image layers) | No — use volume mounts |
| Docker (mounted volumes) | Yes |

---

## Known Issues Introduced by Specific Versions

| Version | Issue | Fix |
|---------|-------|-----|
| v2026.3.2 | Tools profile reset to `messaging` | Set `tools.profile: "coding"` |
| v2026.3.3 | Config keys renamed, doctor --fix insufficient | Manual key rename |
| v2026.4.5 | Missing `@buape/carbon` npm dependency on some installs | `npm install -g @buape/carbon` |
| v2026.4.5 | Gateway crashes with "Agent listener invoked outside active run" | Downgrade or wait for patch |

---

## Related Topics

- [installation.md](installation.md) — Initial install options
- [version-history.md](version-history.md) — Full version history
- [../02-error-fixes/runtime-errors.md](../02-error-fixes/runtime-errors.md) — Post-upgrade errors
- [../09-faq/troubleshooting-faq.md](../09-faq/troubleshooting-faq.md) — Common problems after updates
