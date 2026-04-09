# Version History and Release Notes

**Last Updated**: 2026-04-08 (Cycle 16)
**Confidence**: Verified (v2026.4.1 through v2026.4.9 from live release data) + Community-reported (earlier history)
**Sources**:
- https://github.com/openclaw/openclaw/releases (live scrape 2026-04-08)
- https://releasebot.io/updates/openclaw (April 2026 release summaries)
- https://newreleases.io/project/github/openclaw/openclaw/release/v2026.4.7
- https://blockchain.news/ainews/openclaw-v2026-4-2-release-durable-task-flow-orchestration-provider-hardening-and-tighter-plugin-boundaries-latest-analysis
- https://github.com/openclaw/openclaw (README)
- https://docs.openclaw.ai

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

All features below are confirmed present in the current release (as of 2026-04-08). Use this to verify a feature exists before filing a bug report.

| Feature | Config Key / Command | Introduced | Notes |
|---------|---------------------|-----------|-------|
| Multi-agent support | `agents.list[]` | Early | Multiple named agents with independent workspaces |
| Skills system (AgentSkills) | `openclaw skills install` | Early | SKILL.md-based system prompt extensions |
| ClawHub integration | `openclaw skills install <slug>` | Early | Official skills registry at clawhub.ai |
| Auth profile rotation | `auth.profiles[]` | Early | Multiple keys per provider with failover |
| Session stickiness | `auth.order` | Early | Pins auth profile per session |
| Model failover chains | `model.fallbacks[]` | Early | Ordered fallback list; `FallbackSummaryError` on exhaustion |
| Custom Control UI | `gateway.controlUi.root` | Mid | Replace built-in dashboard with custom build |
| Cross-agent memory search | `sessions_history` tool (cross-agent) | Mid | QMD: bounded, sanitized view across agents |
| VirusTotal skill scanning | Automatic on ClawHub installs | Mid | Partnership-based; not a guarantee of safety |
| `context1m` parameter | `model.params.context1m` | Mid | 1M context beta for eligible Anthropic credentials |
| `openclaw doctor --fix` | `openclaw doctor --fix` / `--yes` | Mid | Auto-repair workspace, config, auth profiles |
| Config hot-reload | Most config keys | Early | Gateway watches config file; few keys require restart |
| Cron jobs | `cron.jobs[]` | Early | Standard 5-field cron syntax |
| Free OpenRouter model scan | `openclaw models list --scan-openrouter-free` | Mid | Enumerates free-tier OpenRouter models |
| Heartbeat system | `agents.defaults.heartbeat` | Early | Proactive check-ins via HEARTBEAT.md |
| Quiet hours (heartbeat) | `heartbeat.quiet` | Mid | Skip window in `"HH:MM-HH:MM"` format |
| Sandbox mode | `agents.list[].sandbox` | Mid | Process-level sandboxing |
| Per-agent skill allowlists | `agents.list[].skills: []` | Mid | Restrict which skills each agent loads |
| `OPENCLAW_PROFILE` env var | `OPENCLAW_PROFILE=work openclaw …` | Mid | Multiple workspace profiles per install |
| Config schema introspection | `openclaw config schema lookup <path>` | Mid | Get field-level docs from CLI |
| Tailscale Serve integration | External — Tailscale daemon required | Mid | Secure remote access without public ports |
| `cacheRetention` config key | `agents.defaults.params.cacheRetention` | Mid | `"none"/"short"/"long"` prompt cache TTL control; per-agent override |
| Centralized task control plane | `openclaw flows list\|show\|cancel` | v2026.3.31 | SQLite-backed; unifies ACP subtasks, cron, CLI, subagents |
| QQ Bot channel | `channels.qqbot` | v2026.3.31 | Bundled, multi-account support |
| Semantic exec approval categories | `exec.approvals` (behavior change) | v2026.3.31 | Read-only ops auto-approve; execution ops require explicit confirm |
| Fail-closed plugin install | `--dangerously-force-unsafe-install` | v2026.3.31 | Dangerous code detection blocks install by default |
| Task Flow orchestration | `openclaw tasks flow` | v2026.4.2 | Durable multi-step workflow with managed/mirrored sync modes |
| `/tasks` in-chat command | `/tasks` | v2026.4.1 | Background task board for current session |
| Android Google Assistant | App Actions entrypoint | v2026.4.2 | Android assistant role with Google Assistant integration |
| Voice Wake (macOS) | Talk Mode trigger | v2026.4.1 | Wake word to trigger Talk Mode on macOS |
| Video generation tool | `video_generate` | v2026.4.5 | Built-in tool; multiple provider backends |
| Music generation tool | `music_generate` | v2026.4.5 | Built-in tool; `google/*`, `minimax/*` |
| ComfyUI media plugin | Bundled plugin | v2026.4.5 | Local and cloud ComfyUI workflows |
| Multilingual Control UI | Automatic | v2026.4.5 | 12+ languages incl. Chinese, Japanese, Korean, German, etc. |
| Memory dreaming system | `agents.defaults.dreaming` | v2026.4.5 | Weighted recall, REM phases; `dreams.md` at top-level |
| `openclaw infer` CLI | `openclaw infer ...` | v2026.4.7 | Unified CLI hub for provider-backed inference (model/image/audio/video/web/embed) |
| Memory-wiki stack | Built-in plugin | v2026.4.7 | Claim/evidence fields, digest retrieval, staleness dashboards |
| Webhook ingress plugin | Bundled plugin | v2026.4.7 | External automation can create and drive TaskFlows via HTTP |
| Persisted compaction checkpoints | Automatic | v2026.4.7 | Session recovery after crashes; Sessions UI shows recovery actions |
| Pluggable compaction provider | `compaction.provider` | v2026.4.7 | Replace built-in summarizer with custom pipeline |
| Ollama vision auto-detection | Automatic | v2026.4.7 | Detects vision capabilities on local Ollama models |
| iOS APNs exec approvals | APNs integration | v2026.4.5 | In-app exec approval modal on iOS |
| Matrix exec approval prompts | Matrix channel | v2026.4.5 | Account-scoped approvers, room-thread aware |
| SearXNG web search plugin | Bundled plugin | v2026.4.1 | Self-hosted privacy web search |
| Amazon Bedrock Guardrails | `bedrock.guardrails` | v2026.4.1 | Content policy enforcement via Bedrock |
| Gemma 4 model support | `google/gemma-4-*` | v2026.4.7 | Google Gemma 4 via Ollama or direct |
| REM dreaming backfill | `agents.defaults.dreaming` | v2026.4.9 | Grounded historical replay into Dreams without second memory stack |
| Control UI Dream Diary timeline | Control UI → Memory → Dream Diary | v2026.4.9 | Timeline navigation, backfill/reset controls, grounded Scene lane |
| Provider auth aliases | `providerAuthAliases` in plugin manifest | v2026.4.9 | Share authentication config across provider variants |
| iOS CalVer pinning | `apps/ios/version.json` | v2026.4.9 | Explicit CalVer version management for iOS builds |
| Character-vibes QA reports | Live QA tooling | v2026.4.9 | Candidate behavior comparison for character/persona evaluation |

---

## Verified Release Notes (2026)

### v2026.3.31 (March 31, 2026)

The "Task Brain" release — the most substantial architectural revision since v2026.3.2. Introduced a centralized task control plane and implemented 6 breaking security changes. 104 contributors.

- **New**: SQLite-backed centralized task control plane that unifies ACP subtasks, cron jobs, CLI background executions, and subagent spawns under one management layer
- **New**: `openclaw flows list|show|cancel` — unified lifecycle management for all task flows
- **New**: Heartbeat monitoring and automatic task recovery in the flows layer
- **New**: Parent-child task tracing across orchestration workflows
- **New**: QQ Bot channel (bundled, multi-account support)
- **New**: WhatsApp emoji reactions
- **New**: Matrix in-place streaming updates
- **New**: LINE media support
- **New**: Microsoft Teams Graph API integration
- **Breaking**: Semantic approval categories replace name-based allowlisting — only read-only operations (search, read) auto-approve; tools with indirect execution capabilities now require explicit confirmation
- **Breaking**: Fail-closed plugin installation — dangerous code detection blocks installs by default; override requires `--dangerously-force-unsafe-install`
- **Breaking**: Gateway authentication tightened — mixed shared token configurations eliminated, node commands restricted pre-pairing, node-triggered task surfaces reduced
- **Breaking**: Environment variable injection blocked — Docker endpoints, TLS roots, Python package indexes, and compiler paths cannot be overwritten via request-level variables
- **Security fix**: Approval bypass closed for `caffeinate` and `sandbox-exec`
- **Security fix**: Inline `eval` detection in command carriers (awk, find, xargs, make)
- **Bug fix**: CJK character length calculation corrected

**Migration notes**:
1. Run `openclaw doctor --fix` — the semantic approval category change may invalidate existing exec-approvals.json entries
2. Review custom plugins that register HTTP routes — they may need scope adjustments due to the synthetic client privilege reduction
3. The `--dangerously-force-unsafe-install` flag must be used explicitly for any existing workflows that installed plugins with detected dangerous patterns

**Security patches in this release**: CVE-2026-32978, CVE-2026-32987, CVE-2026-32916, CVE-2026-32973 (all fixed in v2026.3.11, the build preceding v2026.3.31's release)

**Sources**: https://openclawai.io/blog/openclaw-task-brain-v2026-3-31-control-plane-security

---

### v2026.4.9 (April 9, 2026)

- **New**: Grounded REM backfill lane — historical daily notes replay into Dreams and durable memory; no second memory stack required
- **New**: Control UI Dream Diary structured interface with timeline navigation, backfill/reset controls, traceable dreaming summaries, and grounded Scene lane
- **New**: Character-vibes QA evaluation reports for live behavior comparison across persona candidates
- **New**: `providerAuthAliases` in provider plugin manifests — share authentication settings across provider variants
- iOS CalVer pinning via `apps/ios/version.json`
- Security fixes: browser interaction hardening, environment variable sanitization
- Stability fixes: Slack media handling, Matrix gateway stability
- 21 community contributors

**Note**: v2026.4.9 was tagged April 9, 2026 (the day after v2026.4.8). Verify with `openclaw --version` or `openclaw update --check`.

### v2026.4.8 (April 8, 2026)
- Bug fixes for Telegram/bundled channel setup contracts
- Slack Socket Mode proxy support improvements
- Network fetch guard DNS pinning adjustments

### v2026.4.7 (April 8, 2026)
- **New**: `openclaw infer` command — unified CLI for provider-backed inference (model, image, audio, TTS, video, web, embedding)
- Restored memory-wiki stack with structured claim/evidence fields
- Added webhook ingress plugin for external TaskFlow automation
- Gemma 4 model support + Google provider improvements
- Enhanced Claude CLI integration with MCP bridge
- Substantial security hardening: execution, browser, and network boundaries

### v2026.4.5 (April 6, 2026)
- **Breaking**: Removed legacy config aliases — run `openclaw doctor --fix` to migrate
- **New**: Built-in video and music generation tools
- **New**: Multilingual Control UI (Chinese, Portuguese, German, Spanish, Japanese, Korean, French, Turkish, Indonesian, Polish, Ukrainian)
- **New**: Memory dreaming system with weighted recall and REM phases
- Expanded providers: Qwen, Fireworks AI, StepFun, Amazon Bedrock Mantle
- Prompt caching stability improvements

**Migration**: `openclaw doctor --fix` then `openclaw doctor` to verify.

### v2026.4.2 (April 2, 2026)
- **New**: Task Flow substrate — durable multi-step workflow orchestration (`openclaw tasks flow`)
- **New**: Android Google Assistant integration
- Feishu Drive comment threading
- Matrix spec-compliant mentions
- Centralized provider transport policy (HTTP, stream, websocket)
- Plugin hook: `before_agent_reply` for synthetic replies without LLM invocation

**Breaking**: xAI Search and Firecrawl config paths moved to plugin-owned paths. Run `openclaw doctor --fix`.

### v2026.4.1 (April 1, 2026)
- **New**: `/tasks` in-chat command for background task board visibility
- SearXNG web search provider plugin
- Amazon Bedrock Guardrails support
- Voice Wake trigger for Talk Mode (macOS)
- Configurable chat history truncation limits

### v2026.1.29 (January 29, 2026)
- **Critical security patch**: CVE-2026-25253 (CVSS 8.8 RCE via WebSocket)
- Gateway URL confirmation modal before connecting to new gateway URLs
- **Update immediately if running earlier versions**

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
17. Task Flow orchestration — v2026.4.2
18. `openclaw infer` CLI — v2026.4.7
19. Memory dreaming system — v2026.4.5
20. Multilingual Control UI — v2026.4.5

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
- [migration-guide.md](migration-guide.md) — Upgrade and breaking change migration
- [../02-error-fixes/installation-errors.md](../02-error-fixes/installation-errors.md) — Upgrade errors
- [../04-security/vulnerability-notes.md](../04-security/vulnerability-notes.md) — CVE tracker and patched versions
- [../09-faq/technical-faq.md](../09-faq/technical-faq.md) — Config and version questions
- [../03-optimal-setups/config-schema-reference.md](../03-optimal-setups/config-schema-reference.md) — Config schema (version-dependent)
