# Version History and Release Notes

**Last Updated**: 2026-04-06 (Session 3 — expanded with upgrade guidance and version detective techniques)
**Confidence**: Community-reported (inferred from docs features) + Unconfirmed (exact version numbers)
**Sources**:
- https://github.com/openclaw/openclaw/releases
- https://github.com/openclaw/openclaw (README)
- https://docs.openclaw.ai (feature references implying version timeline)

## Overview

This document tracks OpenClaw version releases, major feature introductions, and breaking changes. Keeping track of versions is critical for troubleshooting — many errors are version-specific.

The live GitHub releases list is the authoritative source: **https://github.com/openclaw/openclaw/releases**

Subscribe to receive release notifications:
1. Go to https://github.com/openclaw/openclaw
2. Click "Watch" → "Custom" → check "Releases only"

---

## Update Instructions

### Update to Latest

```bash
# If installed via install script (recommended)
openclaw update

# If installed via npm/pnpm/bun
npm update -g openclaw
pnpm update -g openclaw
bun update -g openclaw

# If installed from source
cd ~/openclaw-source
git pull
npm install
npm run build
```

### Check Current Version

```bash
openclaw --version
openclaw version
```

### Downgrade (if needed)

```bash
# Install specific version via npm
npm install -g openclaw@<version>

# Or via install script with version flag
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --version <version>
```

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

## Feature Availability Matrix

All features below are confirmed present in the current release (as of 2026-04-06). Use this to verify a feature exists before filing a bug report.

| Feature | Config Key / Command | Notes |
|---------|---------------------|-------|
| Multi-agent support | `agents.list[]` | Multiple named agents with independent workspaces |
| Skills system (AgentSkills) | `openclaw skills install` | SKILL.md-based system prompt extensions |
| ClawHub integration | `openclaw skills install <slug>` | Official skills registry at clawhub.ai |
| Auth profile rotation | `auth.profiles[]` | Multiple keys per provider with failover |
| Session stickiness | `auth.order` | Pins auth profile per session |
| Model failover chains | `model.fallbacks[]` | Ordered fallback list; `FallbackSummaryError` on exhaustion |
| Custom Control UI | `gateway.controlUi.root` | Replace built-in dashboard with custom build |
| Cross-agent memory search | `sessions_history` tool (cross-agent) | QMD: bounded, sanitized view across agents |
| VirusTotal skill scanning | Automatic on ClawHub installs | Partnership-based; not a guarantee of safety |
| `context1m` parameter | `model.params.context1m` | 1M context beta for eligible Anthropic credentials |
| `openclaw doctor --fix` | `openclaw doctor --fix` / `--yes` | Auto-repair workspace, config, auth profiles |
| Config hot-reload | Most config keys | Gateway watches config file; few keys require restart |
| Cron jobs | `cron.jobs[]` | Standard 5-field cron syntax |
| Free OpenRouter model scan | `openclaw models list --scan-openrouter-free` | Enumerates free-tier OpenRouter models |
| Heartbeat system | `agents.defaults.heartbeat` | Proactive check-ins via HEARTBEAT.md |
| Quiet hours (heartbeat) | `heartbeat.quiet` | Skip window in `"HH:MM-HH:MM"` format |
| Sandbox mode | `agents.list[].sandbox` | Process-level sandboxing |
| Per-agent skill allowlists | `agents.list[].skills: []` | Restrict which skills each agent loads |
| `OPENCLAW_PROFILE` env var | `OPENCLAW_PROFILE=work openclaw …` | Multiple workspace profiles per install |
| Config schema introspection | `openclaw config schema lookup <path>` | Get field-level docs from CLI |
| Tailscale Serve integration | External — Tailscale daemon required | Secure remote access without public ports |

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
