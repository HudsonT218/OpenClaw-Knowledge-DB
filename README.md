# OpenClaw Knowledge Base

**Last Updated**: 2026-04-09 (Cycle 20 — Skill/plugin/model config audit: corrected custom provider format in fine-tuning-and-custom-models.md (type→api, models.providers wrapper); fixed flat plugins.* to plugins.entries.* in plugin-system.md and community-plugin-showcase.md per v2026.4.2+ schema; no v2026.4.10 or new CVEs; all 140 files verified for Related Topics sections)
**Maintainer**: OpenClaw Knowledge Builder Agent
**Source Repository**: https://github.com/openclaw/openclaw (350k stars)
**Official Docs**: https://docs.openclaw.ai
**Official Website**: https://openclaw.ai

---

## What is OpenClaw?

OpenClaw is an open-source personal AI assistant platform you run on your own devices. It answers you on the channels you already use (WhatsApp, Telegram, Slack, Discord, iMessage, Signal, and 20+ more), can speak/listen on macOS/iOS/Android, and supports a live Canvas UI. The Gateway is the control plane; the product is the always-on AI assistant.

**Tagline**: "Your own personal AI assistant. Any OS. Any Platform. The lobster way."

---

## Document Index

### 01 - Getting Started
| File | Description | Status |
|------|-------------|--------|
| [installation.md](01-getting-started/installation.md) | All install methods: script, npm, Docker, Nix, source | Complete |
| [initial-setup.md](01-getting-started/initial-setup.md) | Onboarding wizard, gateway startup, first run | Complete |
| [first-run-guide.md](01-getting-started/first-run-guide.md) | Step-by-step first run walkthrough | Complete |
| [architecture-overview.md](01-getting-started/architecture-overview.md) | System architecture, components, and request flow | Complete |
| [docker-deployment.md](01-getting-started/docker-deployment.md) | Docker/Podman/NAS deployment guide | Complete |
| [kubernetes-deployment.md](01-getting-started/kubernetes-deployment.md) | Kubernetes/Kustomize deployment: manifests, secrets, ingress, Kind local testing | Verified |
| [migration-guide.md](01-getting-started/migration-guide.md) | Safe upgrade procedure, breaking changes by version (v2026.3.2+, v2026.3.31, v2026.4.2+), rollback, Docker upgrade | Verified + Community |
| [windows-setup.md](01-getting-started/windows-setup.md) | Windows-specific setup and service configuration | Community-reported |
| [version-history.md](01-getting-started/version-history.md) | Feature availability matrix (v2026.3.31 Task Brain + v2026.4.9), version detective techniques, upgrade guide | Community-reported |
| [channel-configuration.md](01-getting-started/channel-configuration.md) | All 20+ channels with config examples: Telegram, WhatsApp, Discord, Slack, iMessage, Signal, Webhook | Verified + Community |
| [persona-files.md](01-getting-started/persona-files.md) | SOUL.md, AGENTS.md, USER.md — format, examples, and best practices | Verified + Community |
| [soul-md-personality-guide.md](01-getting-started/soul-md-personality-guide.md) | SOUL.md deep dive: canonical structure, token budget, trigger phrases, templates per use case | Verified + Community |
| [webhook-channel.md](01-getting-started/webhook-channel.md) | Webhook channel: config, payloads, sync mode, multiple endpoints, security, debugging | Verified + Community |
| [quick-start-recipes.md](01-getting-started/quick-start-recipes.md) | 5-minute setup recipes: personal assistant, coding helper, home automation, customer support, research | Verified + Community |
| [internationalization.md](01-getting-started/internationalization.md) | 12-language Control UI (v2026.4.5), agent language config, multilingual channels, RTL status | Verified + Community |
| [channel-discord.md](01-getting-started/channel-discord.md) | Discord channel: Developer Portal, OAuth2, intents, session isolation, multi-server, troubleshooting | Verified + Community |
| [channel-telegram.md](01-getting-started/channel-telegram.md) | Telegram channel: BotFather setup, polling vs webhook, multi-account, group config, stream mode | Verified + Community |
| [channel-slack.md](01-getting-started/channel-slack.md) | Slack channel: Socket Mode vs HTTP, app/bot tokens, multi-agent teammates, event subscriptions | Verified + Community |
| [channel-matrix-whatsapp.md](01-getting-started/channel-matrix-whatsapp.md) | Matrix (plugin, E2EE, self-hosted homeserver) and WhatsApp (Baileys QR auth, JID allowlist) | Verified + Community |
| [mobile-apps.md](01-getting-started/mobile-apps.md) | iOS + Android node apps: pairing, Canvas, camera, voice, Google Assistant, permissions, limitations | Verified |
| [macos-companion-app.md](01-getting-started/macos-companion-app.md) | macOS app: menu bar, Canvas (WKWebView), Voice Wake, Spotlight, deep links, keyboard shortcuts, notifications | Verified + Community |
| [acp-agent-client-protocol.md](01-getting-started/acp-agent-client-protocol.md) | ACP dispatch: runtime.type=acp, dispatch flow, ACP event types, SubAgent transport, registerHttpRoute() migration | Verified + Community |
| [channel-additional-plugins.md](01-getting-started/channel-additional-plugins.md) | Feishu, LINE, Nostr, WeChat, QQ Bot channels: config, auth, webhook/relay setup, multi-account, limitations | Verified + Community |
| [channel-extended-platforms.md](01-getting-started/channel-extended-platforms.md) | Signal, iMessage (legacy), IRC, Mattermost, Twitch, Zalo, Tlon/Urbit: full config, auth, limitations | Verified + Community |
| [nodes-reference.md](01-getting-started/nodes-reference.md) | Nodes deep dive: types, command surfaces (camera/canvas/exec/device), pairing, exec approvals, headless node hosts | Verified |

### 02 - Error Fixes
| File | Description | Status |
|------|-------------|--------|
| [common-errors.md](02-error-fixes/common-errors.md) | Quick-reference error catalog with Bedrock-specific errors and real-world runbooks | Complete |
| [installation-errors.md](02-error-fixes/installation-errors.md) | Install-time errors and fixes | Complete |
| [runtime-errors.md](02-error-fixes/runtime-errors.md) | Gateway and agent runtime errors | Complete |
| [connection-errors.md](02-error-fixes/connection-errors.md) | Channel and network connectivity errors | Complete |
| [model-errors.md](02-error-fixes/model-errors.md) | Model selection, auth, and failover errors | Complete |
| [performance-errors.md](02-error-fixes/performance-errors.md) | Slow responses, high RAM, rate limits, timeouts, CPU usage | Verified + Community |
| [debug-mode.md](02-error-fixes/debug-mode.md) | Debug logging, verbose mode, diagnostic ladder, component testing | Verified + Community |
| [github-known-issues.md](02-error-fixes/github-known-issues.md) | 8 major GitHub issues: filesystem tools loss, silent failures, Ollama timeouts, gateway crash, config migration | Verified |
| [network-proxy-troubleshooting.md](02-error-fixes/network-proxy-troubleshooting.md) | Corporate proxy setup, SSL/TLS config, firewall rules, Docker port hardening, trusted-proxy auth, Tailscale issues | Verified + Community |
| [error-codes-reference.md](02-error-fixes/error-codes-reference.md) | Complete error code catalog: HTTP status, auth codes, provider errors, tool errors, channel errors, node codes | Verified |

### 03 - Optimal Setups
| File | Description | Status |
|------|-------------|--------|
| [hardware-recommendations.md](03-optimal-setups/hardware-recommendations.md) | Recommended hardware for running OpenClaw | Complete |
| [software-config.md](03-optimal-setups/software-config.md) | Optimal software configuration | Complete |
| [environment-variables.md](03-optimal-setups/environment-variables.md) | All environment variable references | Complete |
| [performance-tuning.md](03-optimal-setups/performance-tuning.md) | Performance and latency tuning tips | Complete |
| [heartbeat-configuration.md](03-optimal-setups/heartbeat-configuration.md) | Full heartbeat config, skip reasons, HEARTBEAT.md format, tiered alerts, token cost guide | Verified + Community |
| [gateway-administration.md](03-optimal-setups/gateway-administration.md) | Complete gateway CLI reference: lifecycle, config, agents, sessions, logs, backup/restore | Verified |
| [cron-and-automation.md](03-optimal-setups/cron-and-automation.md) | Cron job configuration and scheduling reference | Verified + Community |
| [tools-reference.md](03-optimal-setups/tools-reference.md) | All built-in tools with config examples | Complete |
| [cli-reference.md](03-optimal-setups/cli-reference.md) | Comprehensive CLI command reference: all subcommands, flags, exit codes, in-chat slash commands | Verified + Community |
| [plugin-system.md](03-optimal-setups/plugin-system.md) | Plugin architecture: install, manage, notable plugins, custom plugin authoring, security | Community-reported |
| [voice-and-speech.md](03-optimal-setups/voice-and-speech.md) | TTS/STT configuration: providers, local vs cloud, voice workflows, channel support | Community-reported |
| [cost-optimization.md](03-optimal-setups/cost-optimization.md) | Cost management: tiered models, subscription routing, local models, token reduction | Verified + Community |
| [multi-tenant-deployments.md](03-optimal-setups/multi-tenant-deployments.md) | Multi-user setups: family, team, dev environments, routing, isolation | Community-reported |
| [backup-and-recovery.md](03-optimal-setups/backup-and-recovery.md) | Full backup/restore: modular backup, scheduling, migration, verification | Verified + Community |
| [monitoring-and-observability.md](03-optimal-setups/monitoring-and-observability.md) | Health endpoints, uptime monitoring, log shipping, alerting recipes | Verified + Community |
| [rate-limiting.md](03-optimal-setups/rate-limiting.md) | Provider rate limits, gateway throttling, channel limits, failover on 429, auth rotation, per-user hook-based limiting | Verified + Community |
| [integration-patterns.md](03-optimal-setups/integration-patterns.md) | Webhook integrations: Zapier, CI/CD, monitoring, databases, Slack, file-based | Verified + Community |
| [external-automation-integrations.md](03-optimal-setups/external-automation-integrations.md) | n8n, Zapier, Make.com deep-dive: concrete workflows, idempotency, structured responses, rate limit patterns | Verified + Community |
| [docker-compose-full-stack.md](03-optimal-setups/docker-compose-full-stack.md) | Full Docker Compose stacks: OpenClaw + Ollama + Redis + PostgreSQL + Prometheus/Grafana; networking, ops | Verified + Community |
| [hooks-system.md](03-optimal-setups/hooks-system.md) | Hooks: 13 event types, HOOK.md format, handler.ts, bundled hooks, 5 production patterns | Verified |
| [task-flow.md](03-optimal-setups/task-flow.md) | Task Flow (v2026.4.2): managed/mirrored modes, standing orders, sticky cancel, CLI | Verified |
| [infer-cli.md](03-optimal-setups/infer-cli.md) | openclaw infer (v2026.4.7): model/image/audio/tts/video/web/embedding CLI reference | Verified |
| [production-deployment.md](03-optimal-setups/production-deployment.md) | Multi-instance patterns, blue/green upgrades, Docker cluster, Kubernetes operator, ClawHost, HA strategy | Verified + Community |
| [cost-tracking-and-billing.md](03-optimal-setups/cost-tracking-and-billing.md) | Usage commands, token tracking, quota windows, budget alerting (external), cost estimation config | Verified |
| [control-ui-dashboard.md](03-optimal-setups/control-ui-dashboard.md) | Control UI web dashboard: panels, auth, Tailscale access, custom builds, all feature areas | Verified |
| [config-schema-reference.md](03-optimal-setups/config-schema-reference.md) | Complete openclaw.json schema: all top-level sections with fields, types, and defaults | Verified |
| [environment-variables.md](03-optimal-setups/environment-variables.md) | All env vars: path overrides, security vars, provider API keys, shell env import, TUI settings | Verified |
| [voice-and-speech.md](03-optimal-setups/voice-and-speech.md) | Full voice stack: TTS (4 providers), STT/transcription (8+ providers), talk mode, voice wake, macOS/iOS/Android | Verified |
| [remote-access.md](03-optimal-setups/remote-access.md) | Remote gateway access: SSH tunneling, Tailscale patterns, auth precedence, TLS pinning, LaunchAgent persistence | Verified |

### 04 - Security
| File | Description | Status |
|------|-------------|--------|
| [hardening-guide.md](04-security/hardening-guide.md) | Security hardening checklist | Complete |
| [api-key-management.md](04-security/api-key-management.md) | API key storage and rotation | Complete |
| [network-security.md](04-security/network-security.md) | Network and port security | Complete |
| [access-control.md](04-security/access-control.md) | Pairing, allowlists, DM policy, role tiers, operator scopes, multi-user setups, audit logging | Complete |
| [rbac-and-permissions.md](04-security/rbac-and-permissions.md) | RBAC deep dive: commands.useAccessGroups, 4 permission layers, tool profiles, operator scopes, privilege escalation prevention | Verified + Community |
| [vulnerability-notes.md](04-security/vulnerability-notes.md) | 20 CVEs tracked in detail; 4 new CVEs (fixed v2026.3.11); ClawHavoc supply chain attack; 138 CVEs total | Verified |
| [logging-and-audit-trails.md](04-security/logging-and-audit-trails.md) | Log paths, config, GDPR/HIPAA implementation, SIEM integration, session audit, retention policies | Verified + Community |
| [sandboxing.md](04-security/sandboxing.md) | Full sandboxing: mode/scope/backend/workspaceAccess, Docker binds, SSH, browser — verified config | Verified |
| [prompt-injection-defense.md](04-security/prompt-injection-defense.md) | Prompt injection attack vectors and defenses | Verified |

### 05 - Memory Optimization
| File | Description | Status |
|------|-------------|--------|
| [context-window-optimization.md](05-memory-optimization/context-window-optimization.md) | Context window and token management | Complete |
| [caching-strategies.md](05-memory-optimization/caching-strategies.md) | Session caching and prompt caching | Complete |
| [resource-monitoring.md](05-memory-optimization/resource-monitoring.md) | Monitoring resource usage | Complete |
| [session-history-management.md](05-memory-optimization/session-history-management.md) | Session lifecycle, compaction, cross-agent search | Complete |
| [workspace-management.md](05-memory-optimization/workspace-management.md) | Workspace structure, key files, multi-workspace patterns, Obsidian integration | Verified + Community |
| [memory-system.md](05-memory-optimization/memory-system.md) | Memory: file-based arch, MEMORY.md + daily notes, 3 backends, memory-wiki, dreaming system | Verified |
| [conversation-management.md](05-memory-optimization/conversation-management.md) | Session lifecycle, storage, compaction triggers, reset mechanisms, dmScope, export, search, CLI | Verified |
| [dreams-md-reference.md](05-memory-optimization/dreams-md-reference.md) | DREAMS.md: format, dreaming system mechanics, grounded backfill, configuration, Control UI reader | Verified |
| [memory-backends-comparison.md](05-memory-optimization/memory-backends-comparison.md) | SQLite vs QMD vs Honcho: feature matrix, setup, performance notes, when-to-use decision tree | Verified |

### 06 - Models
| File | Description | Status |
|------|-------------|--------|
| [best-models-ranked.md](06-models/best-models-ranked.md) | Community-recommended model rankings | Complete |
| [model-comparison.md](06-models/model-comparison.md) | Provider and model comparison table | Complete |
| [multi-model-setups.md](06-models/multi-model-setups.md) | Multi-model and failover configurations | Complete |
| [model-routing.md](06-models/model-routing.md) | Routing logic and per-agent model settings | Complete |
| [local-vs-cloud.md](06-models/local-vs-cloud.md) | Local model vs cloud provider tradeoffs | Complete |
| [providers-reference.md](06-models/providers-reference.md) | All 40+ providers with config notes and tradeoffs | Complete |
| [provider-deepdives.md](06-models/provider-deepdives.md) | Anthropic (cache_control, context1m, thinking), OpenAI (Codex, transport), Together AI, Fireworks, LM Studio custom provider | Verified |
| [multi-agent-patterns.md](06-models/multi-agent-patterns.md) | 6 named multi-agent patterns: work/personal split, specialist agents, monitoring stack, subagents | Verified + Community |
| [advanced-agent-architectures.md](06-models/advanced-agent-architectures.md) | SubAgent depth-bounded delegation, 3-tier collaboration, A2A file handoffs, governance, AGENTS.md | Verified + Community |
| [provider-authentication.md](06-models/provider-authentication.md) | All auth types: API key, OAuth, subscription tokens; cooldowns; error reference | Verified |
| [fine-tuning-and-custom-models.md](06-models/fine-tuning-and-custom-models.md) | Fine-tuned models via OpenAI/Anthropic/Ollama; LM Studio, vLLM, Together AI integration | Community-reported |
| [openclaw-vs-alternatives.md](06-models/openclaw-vs-alternatives.md) | OpenClaw vs Nanobot/AnythingLLM/SuperAGI/NanoClaw/memU/OpenAI Assistants + migration paths | Community-reported |
| [per-channel-model-routing.md](06-models/per-channel-model-routing.md) | Channel-level model routing via agents.routing + bindings: cost-aware, latency-aware, privacy-aware patterns | Verified + Community |

### 07 - Skills
| File | Description | Status |
|------|-------------|--------|
| [best-skills.md](07-skills/best-skills.md) | Top community-recommended skills | Complete |
| [skill-pairing-guide.md](07-skills/skill-pairing-guide.md) | Combining skills for powerful workflows | Complete |
| [custom-skill-creation.md](07-skills/custom-skill-creation.md) | How to write custom SKILL.md files | Complete |
| [skill-troubleshooting.md](07-skills/skill-troubleshooting.md) | Debugging skill loading and behavior | Complete |
| [clawhub-catalog.md](07-skills/clawhub-catalog.md) | ClawHub catalog, skill anatomy, SKILL.md format, per-agent scoping, publishing workflow | Verified + Community |
| [skill-development-workflow.md](07-skills/skill-development-workflow.md) | End-to-end skill authoring: plan, write, test, iterate, scope, version, publish | Verified + Community |
| [skill-library-patterns.md](07-skills/skill-library-patterns.md) | Skill organization: flat, scoped, versioned repo, bundle, naming, token budget | Community-reported |
| [community-plugin-showcase.md](07-skills/community-plugin-showcase.md) | Top 12 ClawHub skills reviewed with configs: Capability Evolver, GOG, Firecrawl, memory-wiki, and more | Community-reported |
| [tool-development.md](07-skills/tool-development.md) | Custom tool creation via plugins (TypeScript SDK) and MCP servers; tool registration, permissions, serve mode | Verified |
| [clawhub-publishing-guide.md](07-skills/clawhub-publishing-guide.md) | ClawHub publishing: CLI workflow, versioning, metadata, bulk sync, plugin publishing, discovery signals | Verified |

### 08 - Creative Use Cases
| File | Description | Status |
|------|-------------|--------|
| [automation.md](08-creative-use-cases/automation.md) | Cron, heartbeat, and automation patterns | Complete |
| [development-workflows.md](08-creative-use-cases/development-workflows.md) | Dev assistant workflows with Claude Code/Codex | Complete |
| [research-assistant.md](08-creative-use-cases/research-assistant.md) | Using OpenClaw as a research tool | Complete |
| [home-automation.md](08-creative-use-cases/home-automation.md) | Home automation integrations | Complete |
| [community-showcase.md](08-creative-use-cases/community-showcase.md) | Notable community use case examples | Complete |
| [personal-finance.md](08-creative-use-cases/personal-finance.md) | Finance/business automation — autonomous dispute resolution, etc. | Community-reported |
| [content-creation.md](08-creative-use-cases/content-creation.md) | Blog, newsletter, podcast, social media, long-form writing workflows | Community-reported |
| [education-and-learning.md](08-creative-use-cases/education-and-learning.md) | Tutoring, language learning, exam prep, personal knowledge base | Community-reported |
| [enterprise-workflows.md](08-creative-use-cases/enterprise-workflows.md) | Business process automation: client comms, invoicing, CI/CD, competitive intel, support triage | Community-reported |
| [productivity-workflows.md](08-creative-use-cases/productivity-workflows.md) | 15+ community-proven workflows: morning briefing, second brain, email, CRM, market research | Community-reported |
| [edge-deployment.md](08-creative-use-cases/edge-deployment.md) | Raspberry Pi + ARM: hardware guide, systemd service, offline Ollama, Pi variants, GPIO patterns | Verified + Community |
| [canvas-ui.md](08-creative-use-cases/canvas-ui.md) | Canvas visual workspace (macOS): A2UI, agent API, panel behavior, storage, deep links, patterns | Verified |
| [data-pipelines.md](08-creative-use-cases/data-pipelines.md) | ETL and data processing: cron/TaskFlow/webhook pipelines, batch LLM classification, openclaw infer in scripts, checkpoint state | Community-reported |

### 09 - FAQ
| File | Description | Status |
|------|-------------|--------|
| [general-faq.md](09-faq/general-faq.md) | General questions about OpenClaw | Complete |
| [technical-faq.md](09-faq/technical-faq.md) | Technical Q&A from official docs | Complete |
| [troubleshooting-faq.md](09-faq/troubleshooting-faq.md) | Troubleshooting-focused FAQ | Complete |
| [api-reference.md](09-faq/api-reference.md) | Gateway REST API: 12 endpoints, auth, WebSocket protocol, port map, OpenAI-compat endpoint | Verified + Community |
| [api-client-libraries.md](09-faq/api-client-libraries.md) | Client SDKs: REST/OpenAI-compat/WebSocket/CLI integration, community libraries (JS/Python/Go/Rust/PHP), minimal DIY client | Verified + Community |
| [troubleshooting-decision-tree.md](09-faq/troubleshooting-decision-tree.md) | Master diagnostic flowchart: 8 symptom categories, error code quick-reference, escalation guide | Verified + Community |

### 10 - Tips and Tricks
| File | Description | Status |
|------|-------------|--------|
| [power-user-tips.md](10-tips-and-tricks/power-user-tips.md) | Power user CLI and config tips | Complete |
| [hidden-features.md](10-tips-and-tricks/hidden-features.md) | Lesser-known features and capabilities | Complete |
| [community-wisdom.md](10-tips-and-tricks/community-wisdom.md) | Community-sourced tips from X/Twitter | Complete |
| [advanced-config-patterns.md](10-tips-and-tricks/advanced-config-patterns.md) | Env var interpolation, named auth profiles, tool allow/deny, multi-account channels, hot-reload guide | Verified + Community |
| [chat-commands-reference.md](10-tips-and-tricks/chat-commands-reference.md) | Complete in-chat slash commands: session, model, debug, skill commands; channel-specific notes | Verified + Community |
| [testing-and-cicd.md](10-tips-and-tricks/testing-and-cicd.md) | Config validation in CI, skill testing with ClawSec, ci-gen skill, GitHub Actions integration | Community-reported |
| [discord-community-patterns.md](10-tips-and-tricks/discord-community-patterns.md) | Community-discovered configs: tapes proxy, rubber duck SOUL.md, silent monitor, bot-to-bot patterns | Community-reported |
| [accessibility-guide.md](10-tips-and-tricks/accessibility-guide.md) | Control UI a11y: localization (12 langs), keyboard nav, screen reader status, RTL gap, CLI fallback | Verified + Community |
| [notification-systems.md](10-tips-and-tricks/notification-systems.md) | 7 notification patterns: heartbeat alerts, hooks, agent_send, webhook→channel pipelines, escalation | Verified + Community |
| [advanced-webhook-patterns.md](10-tips-and-tricks/advanced-webhook-patterns.md) | HMAC security, retry logic, idempotency, payload transform, webhooks plugin TaskFlow actions, debugging | Verified + Community |
| [automated-agent-testing.md](10-tips-and-tricks/automated-agent-testing.md) | Agent testing: 3-tier test suite (unit/E2E/live), SOUL.md regression patterns, live model smoke tests, CI/CD | Verified |
| [prompt-engineering.md](10-tips-and-tricks/prompt-engineering.md) | Prompt engineering for OpenClaw: all 5 prompt surfaces, load order, specificity principle, SOUL/AGENTS/USER/SKILL/HEARTBEAT patterns, token budget | Verified + Community |
| [community-governance.md](10-tips-and-tricks/community-governance.md) | Project governance: BDFL model, RFC process, contribution guide, release cadence, roadmap signals, security reporting, ClawHub governance | Verified + Community |

### Sources
| File | Description |
|------|-------------|
| [_sources/source-log.md](_sources/source-log.md) | All sources consulted with dates |

---

## Quick Links

- **Install**: `curl -fsSL https://openclaw.ai/install.sh | bash`
- **Onboard**: `openclaw onboard --install-daemon`
- **Status check**: `openclaw status`
- **Repair**: `openclaw doctor`
- **Discord**: https://discord.gg/clawd
- **GitHub**: https://github.com/openclaw/openclaw
- **Skills registry**: https://clawhub.ai
