# Version History and Release Notes

**Last Updated**: 2026-04-07 (Session 38 — version naming conventions added from reference/RELEASING.md)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/install/updating (primary — scraped directly)
- https://github.com/openclaw/openclaw/releases (primary — scraped directly, v2026.4.5)
- https://docs.openclaw.ai/reference/RELEASING.md (2026-04-07 — version naming, release lanes, cadence)
- https://docs.openclaw.ai (feature references)

## Overview

This document tracks OpenClaw version releases, major feature introductions, and breaking changes. Keeping track of versions is critical for troubleshooting — many errors are version-specific.

The live GitHub releases list is the authoritative source: **https://github.com/openclaw/openclaw/releases**

---

## Version Naming Conventions

OpenClaw uses a date-based versioning scheme:

| Release Type | Format | Example |
|-------------|--------|---------|
| Stable release | `YYYY.M.D` | `2026.4.7` |
| Stable correction | `YYYY.M.D-N` | `2026.4.7-1` |
| Beta prerelease | `YYYY.M.D-beta.N` | `2026.4.7-beta.1` |

- Month and day are **not** zero-padded (`2026.4.7`, not `2026.04.07`)
- Git tags use a `v` prefix: `v2026.4.7`, `v2026.4.7-1`, `v2026.4.7-beta.1`
- `latest` on npm = the current promoted stable release
- `beta` on npm = the current beta install target

### Three Release Lanes

| Lane | npm tag | Purpose |
|------|---------|---------|
| `stable` | `latest` (after promotion) or `beta` (default) | Vetted, production-ready |
| `beta` | `beta` | Pre-release; validated before stable promotion |
| `dev` | — | Moving head of `main`; no automatic apply |

**Release cadence**: Stable releases move beta-first. A beta build is validated, then promoted to stable. Every release ships the npm package and macOS app together.

Subscribe to receive release notifications:
1. Go to https://github.com/openclaw/openclaw
2. Click "Watch" → "Custom" → check "Releases only"

---

## Update Instructions

### Recommended: `openclaw update`

The fastest way to update. Detects your install type (npm or git), fetches the latest version, runs `openclaw doctor`, and restarts the gateway:

```bash
openclaw update
```

To switch channels or target a specific version:

```bash
openclaw update --channel beta
openclaw update --tag main
openclaw update --dry-run   # preview without applying
```

`--channel beta` prefers beta, but falls back to stable/latest when the beta tag is missing or older than latest stable. Use `--tag beta` for a one-off package update with the raw npm beta dist-tag.

### Alternative: Re-run the Installer

```bash
curl -fsSL https://openclaw.ai/install.sh | bash
# Add --no-onboard to skip onboarding
# Add --install-method git --no-onboard for source installs
```

### Alternative: Manual npm/pnpm/bun

```bash
npm i -g openclaw@latest
pnpm add -g openclaw@latest
bun add -g openclaw@latest
```

### After Updating

Always run these steps after any update:

```bash
openclaw doctor    # migrates config, audits DM policies, checks gateway health
openclaw gateway restart
openclaw health
```

### Check Current Version

```bash
openclaw --version
openclaw version --verbose
```

### Rollback

```bash
# Pin a specific version (npm)
npm i -g openclaw@<version>
openclaw doctor
openclaw gateway restart

# Tip: check current published version
npm view openclaw version
```

For source installs:

```bash
git fetch origin
git checkout "$(git rev-list -n 1 --before="2026-01-01" origin/main)"
pnpm install && pnpm build
openclaw gateway restart
# Return to latest: git checkout main && git pull
```

---

## Auto-Updater

The auto-updater is off by default. Enable it in `~/.openclaw/openclaw.json`:

```json5
{
  update: {
    channel: "stable",
    auto: {
      enabled: true,
      stableDelayHours: 6,
      stableJitterHours: 12,
      betaCheckIntervalHours: 1,
    },
  },
}
```

| Channel | Auto-update Behavior |
|---------|---------------------|
| `stable` | Waits `stableDelayHours`, then applies with deterministic jitter across `stableJitterHours` (spread rollout) |
| `beta` | Checks every `betaCheckIntervalHours` (default: hourly) and applies immediately |
| `dev` | No automatic apply — use `openclaw update` manually |

The gateway also logs an update hint on startup. Disable with `update.checkOnStart: false`.

---

## How to Identify Your Version

```bash
# Basic version
openclaw --version

# Full version with build info
openclaw version --verbose

# Check for available updates
openclaw update --check
```

---

## Latest Release: v2026.4.5 (2026-04-06)

Key additions in the current release:

| Area | Change |
|------|--------|
| **Video generation** | Built-in `video_generate` tool; xAI, Alibaba Wan, Runway providers |
| **Music generation** | Built-in `music_generate` tool; Google Lyria, MiniMax, ComfyUI providers |
| **ComfyUI** | Bundled `comfy` workflow media plugin for local and cloud ComfyUI |
| **New providers** | Qwen, Fireworks AI, StepFun, MiniMax TTS/Search, Ollama Web Search, Amazon Bedrock Mantle |
| **Memory/dreaming** | Weighted short-term recall, Dreams UI, `/dreaming` command, multilingual tagging |
| **Memory/dreaming** | REM, deep, and light phases with independent schedules |
| **Prompt caching** | Improved cache stability across compaction, images, tool ordering |
| **ClawHub in Control UI** | Search, detail, and install flows directly in the Skills panel |
| **iOS exec approvals** | APNs notification-based approval modal |
| **Matrix exec approvals** | Native Matrix exec approval prompts |
| **Multilingual UI** | 12 languages added to Control UI |
| **Context visibility** | Per-channel `contextVisibility` (`all`, `allowlist`, `allowlist_quote`) |
| **Amazon Bedrock** | Mantle support, inference-profile discovery, IAM bearer token auto-detection |
| **Config schema** | `openclaw config schema` now includes field titles and descriptions |

Breaking changes in v2026.4.5:
- Legacy config aliases removed: `talk.voiceId`, `talk.apiKey`, `agents.*.sandbox.perSession`, `browser.ssrfPolicy.allowPrivateNetwork`, `hooks.internal.handlers`, channel/group `allow` toggles. Use `openclaw doctor --fix` to migrate.

---

## Feature Availability Matrix

All features below are confirmed present in the current release (as of 2026-04-06). Use this to verify a feature exists before filing a bug report.

| Feature | Config Key / Command | Notes |
|---------|---------------------|-------|
| Multi-agent support | `agents.list[]` | Multiple named agents with independent workspaces |
| Skills system (AgentSkills) | `openclaw skills install` | SKILL.md-based system prompt extensions |
| ClawHub integration | `openclaw skills install <slug>` | Official skills registry at clawhub.ai; also in Control UI |
| Auth profile rotation | `auth.profiles[]` | Multiple keys per provider with failover |
| Session stickiness | `auth.order` | Pins auth profile per session |
| Model failover chains | `model.fallbacks[]` | Ordered fallback list; `FallbackSummaryError` on exhaustion |
| Custom Control UI | `gateway.controlUi.root` | Replace built-in dashboard with custom build |
| Cross-agent memory search | `sessions_history` tool (cross-agent) | QMD: bounded, sanitized view across agents |
| VirusTotal skill scanning | Automatic on ClawHub installs | Partnership-based; not a guarantee of safety |
| `context1m` parameter | `model.params.context1m` | 1M context beta for eligible Anthropic credentials |
| `openclaw doctor --fix` | `openclaw doctor --fix` / `--yes` | Auto-repair workspace, config, auth profiles |
| Config hot-reload | Most config keys | Gateway watches config file; few keys require restart |
| Cron jobs | `openclaw cron add` CLI | `--at`, `--every`, `--cron` schedule types |
| Free OpenRouter model scan | `openclaw models list --scan-openrouter-free` | Enumerates free-tier OpenRouter models |
| Heartbeat system | `agents.defaults.heartbeat` | Proactive check-ins via HEARTBEAT.md |
| Heartbeat active hours | `heartbeat.activeHours` | `{ start, end, timezone }` — NOT `heartbeat.quiet` |
| Sandbox mode | `agents.list[].sandbox` | Process-level sandboxing (docker/ssh/openshell backends) |
| OpenShell sandbox backend | `sandbox.backend: "openshell"` | Remote managed sandbox; mirror and remote workspace modes |
| Per-agent skill allowlists | `agents.list[].skills: []` | Restrict which skills each agent loads |
| `OPENCLAW_PROFILE` env var | `OPENCLAW_PROFILE=work openclaw …` | Multiple workspace profiles per install |
| Config schema introspection | `openclaw config schema lookup <path>` | Get field-level docs from CLI |
| Tailscale Serve integration | External — Tailscale daemon required | Secure remote access without public ports |
| Memory dreaming | `memory.dreaming.enabled: true` | Weighted recall promotion; `/dreaming` command |
| Video generation | `video_generate` tool | xAI, Alibaba Wan, Runway, ComfyUI providers |
| Music generation | `music_generate` tool | Google Lyria, MiniMax, ComfyUI providers |
| Security audit | `openclaw security audit` | Built-in audit with `--fix`, `--deep`, `--json` flags |
| Hooks system | `openclaw hooks` CLI | `session-memory`, `boot-md`, `bootstrap-extra-files`, `command-logger` |
| Webhook triggers | `hooks.enabled: true` | `/hooks/wake`, `/hooks/agent` endpoints for external triggers |

---

## Key Version Milestones (Inferred from Docs)

These milestones are inferred from documentation feature references, not confirmed release dates. Verify at: https://github.com/openclaw/openclaw/releases

### Approximate Feature Introduction Order

Based on complexity and cross-references, these features appear to have been introduced roughly in this order (oldest → newest):

1. Core gateway + single-agent setup
2. Multi-channel support (Telegram, WhatsApp, Discord, iMessage, Signal, etc.)
3. Skills system (AgentSkills SKILL.md format)
4. ClawHub skills registry at clawhub.ai
5. Multi-agent support (named agents with separate workspaces)
6. Heartbeat system with HEARTBEAT.md
7. Cron jobs for scheduled automation
8. Auth profile rotation and session stickiness
9. Model failover chains with `FallbackSummaryError`
10. Cross-agent memory search (QMD)
11. VirusTotal partnership for skill scanning
12. `context1m` parameter for Anthropic 1M context
13. Custom Control UI (`controlUi.root`)
14. Sandbox mode (`agents.list[].sandbox`)
15. `openclaw doctor --fix` auto-repair
16. `openclaw models list --scan-openrouter-free`

---

## "Version Detective" Techniques

If you're not sure whether your version has a specific feature, use these approaches:

```bash
# Check if a config key exists
openclaw config schema lookup agents.defaults.sandbox

# Check if a command exists
openclaw --help | grep sandbox

# Check if a specific option exists
openclaw skills --help

# View what version introduced config keys
openclaw version --verbose

# If schema lookup returns "unknown path", the feature may not be in your version
```

---

## Breaking Changes to Watch For

When upgrading, these areas are most likely to cause regressions:

### Config Schema Changes
OpenClaw strictly validates its JSON5 config. New versions occasionally add required fields or deprecate old config keys. After any major upgrade:

```bash
openclaw doctor
```

If the doctor shows errors, the upgrade likely changed the config schema. Fix before restarting.

### Node.js Requirements
- Minimum: **Node 22.14+**
- Recommended: **Node 24+**

If you upgrade OpenClaw and see Node-related errors, check your Node version first:
```bash
node --version
```

### Auth Profile Migration
Auth profile storage format may change between major versions. The `openclaw doctor --fix` command handles profile migration automatically.

### Skill Format Changes
If `SKILL.md` frontmatter format changes, old skills may fail to load silently. Run `openclaw skills list` after upgrade to verify all skills still load.

---

## Checking for Version-Specific Issues

```bash
# Get full version info
openclaw version --verbose

# Check for known issues
openclaw doctor

# View recent changelog (if available in local install)
cat "$(openclaw --prefix)/CHANGELOG.md" 2>/dev/null || echo "No local changelog"
```

---

## GitHub Releases Link

Full release history: **https://github.com/openclaw/openclaw/releases**

Subscribe to GitHub releases for update notifications:
1. Go to https://github.com/openclaw/openclaw
2. Click "Watch" → "Custom" → check "Releases"

---

## Related Topics
- [installation.md](installation.md) — Install guide
- [initial-setup.md](initial-setup.md) — Setup after fresh install
- [../02-error-fixes/installation-errors.md](../02-error-fixes/installation-errors.md) — Upgrade errors
- [../09-faq/technical-faq.md](../09-faq/technical-faq.md) — Config and version questions
