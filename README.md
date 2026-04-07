# OpenClaw Knowledge Base

**Last Updated**: 2026-04-07 (Session 49 — Qwen plan endpoints table (4 endpoints incl. intl) + coder model context windows; BytePlus Seedance video gen model ID; Together exact context windows; prior Session 48 updates: Anthropic fast-mode override note + service_tier response field + 1M context beta header/legacy auth warning; DeepSeek non-interactive setup + V3.2 model desc; Groq audio config path fix; Mistral adjustable reasoning for mistral-small-latest + non-interactive; Moonshot web search config path fix + config aliases; Qwen wan2.7-r2v + video limits + multimodal note; Together non-interactive example)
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
| [docker-deployment.md](01-getting-started/docker-deployment.md) | Docker/Podman/NAS deployment guide | Verified |
| [windows-setup.md](01-getting-started/windows-setup.md) | Windows-specific setup, WSL2, service config, LAN portproxy | Verified |
| [version-history.md](01-getting-started/version-history.md) | Update guide, auto-updater config, channels, version detective techniques | Verified |
| [migration-and-backup.md](01-getting-started/migration-and-backup.md) | Migrating to new machine, backup strategy, multiple profiles | Verified |
| [channel-configuration.md](01-getting-started/channel-configuration.md) | All 20+ channels with config examples: Telegram, WhatsApp, Discord, Slack, iMessage, Signal, Webhook | Verified + Community |
| [persona-files.md](01-getting-started/persona-files.md) | SOUL.md, AGENTS.md, USER.md — format, examples, Molty Prompt template, quality standards | Verified |
| [nodes-guide.md](01-getting-started/nodes-guide.md) | Node hosts (iOS/Android/macOS/headless): pairing, canvas, camera, screen recording, location, Android features, exec routing | Verified |
| [macos-companion.md](01-getting-started/macos-companion.md) | macOS menu bar app: local/remote mode, launchd, node capabilities, exec approvals, deep links, SSH tunnels | Verified |
| [ios-companion.md](01-getting-started/ios-companion.md) | iOS companion node: canvas, voice wake, discovery paths, relay-backed push, APNs config, common errors | Verified |
| [android-companion.md](01-getting-started/android-companion.md) | Android companion node: canvas, camera, notification forwarding, SMS/contacts/calendar, assistant entrypoints | Verified |
| [linux-setup.md](01-getting-started/linux-setup.md) | Linux gateway: VPS quick path, systemd user unit, service install options, Node vs Bun note | Verified |
| [canvas-guide.md](01-getting-started/canvas-guide.md) | Canvas panel (macOS app): WKWebView workspace, agent API, A2UI v0.8, deep links, security notes | Verified |
| [control-ui-guide.md](01-getting-started/control-ui-guide.md) | Control UI browser dashboard: quick access, device pairing, chat/channels/sessions/cron/config, Tailnet access, WebChat | Verified |
| [agent-workspace.md](01-getting-started/agent-workspace.md) | Agent workspace: default location, file map (AGENTS.md/SOUL.md/USER.md/etc.), git backup, multi-agent workspaces | Verified |
| [channel-routing.md](01-getting-started/channel-routing.md) | Channel routing rules: session key shapes, routing priority (8 levels), bindings config, DM route pinning | Verified |
| [broadcast-groups.md](01-getting-started/broadcast-groups.md) | Broadcast groups: run multiple agents per WhatsApp peer, parallel/sequential strategy, session isolation | Verified |
| [audio-voice-notes.md](01-getting-started/audio-voice-notes.md) | Audio transcription: auto-detection order, provider config (OpenAI/Deepgram/Mistral/CLI), group mention preflight | Verified |
| [talk-mode.md](01-getting-started/talk-mode.md) | Talk mode: continuous voice conversation loop, interrupt-on-speech, voice directives, macOS/iOS/Android | Verified |
| [voice-wake.md](01-getting-started/voice-wake.md) | Voice wake words: global gateway-owned trigger list, RPC protocol, per-platform behavior | Verified |
| [install-kubernetes.md](01-getting-started/install-kubernetes.md) | Kubernetes deployment: Kustomize manifests, Kind local testing, secrets, expose beyond port-forward | Verified |
| [install-railway.md](01-getting-started/install-railway.md) | Railway deployment: one-click template, Blueprint config, persistent volume, Control UI access | Verified |
| [install-digitalocean.md](01-getting-started/install-digitalocean.md) | DigitalOcean deployment: Droplet setup, Node.js install, systemd daemon, SSH tunnel / Tailscale access | Verified |
| [install-render.md](01-getting-started/install-render.md) | Render deployment: Blueprint YAML, plan options, persistent disk, health check, custom domain | Verified |
| [channel-matrix.md](01-getting-started/channel-matrix.md) | Matrix channel: matrix-js-sdk, E2EE, DMs, rooms, autoJoin config, env vars, multi-account, credential storage | Verified |
| [channel-mattermost.md](01-getting-started/channel-mattermost.md) | Mattermost channel: bot token setup, chat modes, threading, native slash commands, interactive buttons, HMAC | Verified |
| [channel-msteams.md](01-getting-started/channel-msteams.md) | Microsoft Teams channel: Azure Bot setup, App ID/password, SharePoint file sending, Adaptive Cards polls | Verified |
| [channel-irc.md](01-getting-started/channel-irc.md) | IRC channel: TLS setup, access control (2 gates), mention-gating, tool restrictions per sender, NickServ | Verified |
| [channel-discord.md](01-getting-started/channel-discord.md) | Discord channel: bot setup, guild/channel routing, DMs, thread-bound subagents, preview streaming, reactions, multi-guild | Verified |
| [channel-telegram.md](01-getting-started/channel-telegram.md) | Telegram channel: BotFather setup, pairing flow, group chat, slash commands, preview streaming, voice notes, multi-account | Verified |
| [channel-slack.md](01-getting-started/channel-slack.md) | Slack channel: Socket Mode, bot/app tokens, scopes, slash commands, preview streaming, multi-workspace, Enterprise Grid | Verified |
| [channel-whatsapp.md](01-getting-started/channel-whatsapp.md) | WhatsApp channel: QR pairing, group config, voice notes, media handling, session persistence, broadcast groups | Verified |
| [channel-webhook.md](01-getting-started/channel-webhook.md) | Webhook channel: POST format, signature validation, stateful/stateless sessions, CI/CD patterns, alert routing | Verified |
| [channel-line.md](01-getting-started/channel-line.md) | LINE channel: Messaging API webhook setup, access control, Flex/template messages, quick replies, ACP support | Verified |
| [channel-twitch.md](01-getting-started/channel-twitch.md) | Twitch channel: IRC connection, token setup/refresh, role-based access, multi-account, troubleshooting | Verified |
| [session-management.md](01-getting-started/session-management.md) | Session management: routing table, dmScope options, session lifecycle, maintenance, inspection commands | Verified |
| [channel-signal.md](01-getting-started/channel-signal.md) | Signal channel: signal-cli setup (QR link + SMS register paths), access control, reactions, delivery targets | Verified |
| [channel-nostr.md](01-getting-started/channel-nostr.md) | Nostr channel: keypair setup, relay config, NIP-04 DMs, profile metadata, access control, NIP support table | Verified |
| [channel-zalo.md](01-getting-started/channel-zalo.md) | Zalo channel: Bot API, long-poll vs webhook, DM access control, capabilities table, config reference | Verified |
| [channel-nextcloud-talk.md](01-getting-started/channel-nextcloud-talk.md) | Nextcloud Talk channel: webhook bot setup, room allowlist, DM pairing, capabilities, config reference | Verified |
| [channel-feishu.md](01-getting-started/channel-feishu.md) | Feishu/Lark channel: WebSocket events, app creation, access control, ACP sessions, Drive comments, multi-agent routing | Verified |
| [install-raspberry-pi.md](01-getting-started/install-raspberry-pi.md) | Raspberry Pi deployment: OS flash, Node.js 24, swap setup, daemon, Control UI access, performance tips, ARM troubleshooting | Verified |
| [install-hetzner.md](01-getting-started/install-hetzner.md) | Hetzner VPS: Docker deployment, persistent ~/.openclaw state, env vars, security notes | Verified |
| [install-gcp.md](01-getting-started/install-gcp.md) | GCP Compute Engine: Docker deployment, gcloud CLI, SSH tunnel, cost notes (e2-small/medium) | Verified |
| [install-azure.md](01-getting-started/install-azure.md) | Azure Linux VM: NSG hardening, Azure Bastion SSH, no public IP, full Azure CLI walkthrough | Verified |
| [install-fly.md](01-getting-started/install-fly.md) | Fly.io deployment: persistent volume, fly.toml config, secrets setup, private hardened deployment option | Verified |
| [onboarding-cli.md](01-getting-started/onboarding-cli.md) | CLI onboarding: QuickStart vs Advanced mode, all 7 steps, remote mode, re-run behavior, non-interactive flags | Verified |
| [bootstrapping.md](01-getting-started/bootstrapping.md) | Agent bootstrapping: first-run workspace seeding, Q&A ritual, AGENTS.md/SOUL.md/USER.md creation | Verified |
| [lore.md](01-getting-started/lore.md) | OpenClaw lore: project history, name evolution (Clawd→Molty→OpenClaw), The Great Molt, key figures, community philosophy, name etymology (CLAW+TARDIS), core contributors | Verified |
| [onboarding-overview.md](01-getting-started/onboarding-overview.md) | Onboarding overview: CLI vs macOS App paths, what gets configured, custom providers, next steps | Verified |
| [channel-imessage.md](01-getting-started/channel-imessage.md) | iMessage channel (legacy): imsg JSON-RPC integration, local and remote Mac setup, access control, pairing | Verified |
| [channel-bluebubbles.md](01-getting-started/channel-bluebubbles.md) | BlueBubbles channel (recommended iMessage): HTTP server setup, webhook auth, full feature matrix, Tailscale setup | Verified |
| [channel-googlechat.md](01-getting-started/channel-googlechat.md) | Google Chat channel: service account setup, webhook exposure (Tailscale/Caddy/Cloudflare), session routing, troubleshooting | Verified |
| [install-northflank.md](01-getting-started/install-northflank.md) | Northflank deployment: one-click template, persistent volume, Control UI access, comparison with other cloud platforms | Verified |
| [install-ansible.md](01-getting-started/install-ansible.md) | Ansible deployment: openclaw-ansible playbook, UFW + Tailscale + Docker hardening, idempotent provisioning | Verified |
| [install-bun.md](01-getting-started/install-bun.md) | Bun runtime (experimental): dev/test use only, not for production gateway, pnpm lockfile incompatibility, lifecycle scripts | Verified |
| [install-exe-dev.md](01-getting-started/install-exe-dev.md) | exe.dev deployment: Shelley automated setup, manual nginx proxy config, VM access pattern | Verified |
| [install-macos-vm.md](01-getting-started/install-macos-vm.md) | macOS VM deployment: Lume-based Apple Silicon VMs, iMessage via BlueBubbles, hybrid VPS+Mac setup | Verified |
| [channel-tlon.md](01-getting-started/channel-tlon.md) | Tlon (Urbit) channel: bundled plugin, DMs + group channels + threads, allowlist access control, private network opt-in | Verified |
| [install-podman.md](01-getting-started/install-podman.md) | Podman deployment: rootless container, host CLI control plane, persistent ~/.openclaw state, Quadlet systemd service, SELinux support | Verified |
| [channel-qqbot.md](01-getting-started/channel-qqbot.md) | QQ Bot channel: AppID/AppSecret auth, three message target types (c2c/group/guild), multi-account, built-in commands | Verified |
| [nodes-camera.md](01-getting-started/nodes-camera.md) | Camera capture: camera.snap/clip/list commands, all params, iOS/Android/macOS support, 5MB payload limit | Verified |
| [nodes-location-command.md](01-getting-started/nodes-location-command.md) | Location command: location.get params, response payload, error codes, platform support (iOS/Android/macOS) | Verified |
| [nodes-media-understanding.md](01-getting-started/nodes-media-understanding.md) | Media understanding: auto-detection hierarchy, provider matrix (image/audio/video), attachment policy, scope gating | Verified |
| [workspace-templates.md](01-getting-started/workspace-templates.md) | Workspace template files: AGENTS.md/SOUL.md/USER.md/IDENTITY.md/TOOLS.md/HEARTBEAT.md/BOOT.md/BOOTSTRAP.md full reference | Verified |
| [install-oracle.md](01-getting-started/install-oracle.md) | Oracle Cloud free-tier ARM deployment: Ubuntu 24.04, Tailscale-only access, UFW hardening, Node.js install | Verified |
| [channel-synology-chat.md](01-getting-started/channel-synology-chat.md) | Synology Chat channel: webhook setup, access control (allowlist/open/disabled), multi-account, outbound messaging | Verified |
| [channel-location-handling.md](01-getting-started/channel-location-handling.md) | Location message handling: Telegram/WhatsApp/Matrix location parsing, context fields, live location support | Verified |
| [install-clawdock.md](01-getting-started/install-clawdock.md) | ClawDock Docker helper: short command aliases for start/stop/logs/shell/token/pairs/approve/update operations | Verified |
| [peekaboo-bridge.md](01-getting-started/peekaboo-bridge.md) | Peekaboo Bridge (macOS): OpenClaw as lightweight UI automation broker for peekaboo CLI, TCC permissions, socket security | Verified |
| [install-uninstall.md](01-getting-started/install-uninstall.md) | Uninstall guide: `openclaw uninstall` CLI, manual steps (launchd/systemd/Task Scheduler), remote deployment cleanup | Verified |
| [install-vps.md](01-getting-started/install-vps.md) | VPS deployment guide: provider comparison, quick setup, security defaults, ARM optimization, systemd, team isolation | Verified |
| [platforms-linux.md](01-getting-started/platforms-linux.md) | Linux platform guide: service management, Control UI access via SSH/TUI/Tailscale, feature matrix vs macOS | Verified |
| [install-nix.md](01-getting-started/install-nix.md) | Nix/Home Manager installation: nix-openclaw module, declarative setup, launchd service, rollback, Nix mode | Verified |
| [channel-pairing.md](01-getting-started/channel-pairing.md) | Channel pairing: DM approval (pairing codes, 1hr expiry), node device pairing, CLI commands, storage paths | Verified |
| [channel-group-messages.md](01-getting-started/channel-group-messages.md) | Group messages: activation modes (mention/always), session isolation, context formatting, mention patterns | Verified |
| [channel-troubleshooting.md](01-getting-started/channel-troubleshooting.md) | Channel troubleshooting: diagnostic sequence, platform-specific fixes (WhatsApp/Telegram/Discord/Slack/Signal/Matrix/QQ) | Verified |
| [install-docker-vm-runtime.md](01-getting-started/install-docker-vm-runtime.md) | Docker VM runtime: building custom images with external binaries, persistence architecture, ARM notes, update workflow | Verified |
| [macos-permissions.md](01-getting-started/macos-permissions.md) | macOS permissions: stable identity requirements, permission types, troubleshooting missing dialogs, TCC reset, file access | Verified |
| [macos-overview.md](01-getting-started/macos-overview.md) | macOS platform overview: local/remote modes, core capabilities, launchd management, deep links, version compatibility | Verified |
| [macos-bundled-gateway.md](01-getting-started/macos-bundled-gateway.md) | macOS Gateway setup: external CLI requirement, LaunchAgent management, version compatibility, smoke check | Verified |
| [macos-signing.md](01-getting-started/macos-signing.md) | macOS app signing: package script, build metadata, ad-hoc signing caveats, TCC permission stability | Verified |
| [macos-voice-overlay.md](01-getting-started/macos-voice-overlay.md) | macOS voice overlay: session coordinator, wake-word + push-to-talk adoption, cooldown, debugging | Verified |
| [macos-xpc-ipc.md](01-getting-started/macos-xpc-ipc.md) | macOS IPC (XPC): Unix socket architecture, exec approval flow, PeekabooBridge, security measures | Verified |
| [macos-health.md](01-getting-started/macos-health.md) | macOS health checks: menu bar indicators, Settings health card, channels tab, probe mechanism | Verified |
| [macos-logging.md](01-getting-started/macos-logging.md) | macOS diagnostics logging: rolling file log, unified logging private data, plist config, log locations | Verified |
| [macos-remote-control.md](01-getting-started/macos-remote-control.md) | macOS remote control: SSH tunnel vs direct WS, setup steps, WebChat, TCC requirements for remote node | Verified |
| [macos-webchat.md](01-getting-started/macos-webchat.md) | macOS native WebChat: SwiftUI component, connection modes, session behavior, Gateway WS methods | Verified |
| [channel-groups-policy.md](01-getting-started/channel-groups-policy.md) | Channel group access policies: groupPolicy (open/allowlist/disabled), mention gating, per-group customization | Verified |
| [install-development-channels.md](01-getting-started/install-development-channels.md) | Development/beta release channels: stable/beta/dev, --channel flag, --tag one-time, dry-run, plugin sync | Verified |
| [install-migrating-matrix.md](01-getting-started/install-migrating-matrix.md) | Matrix plugin migration: in-place upgrade, auto migration, encrypted state recovery, common messages | Verified |
| [nodes-troubleshooting.md](01-getting-started/nodes-troubleshooting.md) | Node troubleshooting: command ladder, three-layer auth, foreground requirements, permissions matrix, error codes | Verified |
| [macos-canvas.md](01-getting-started/macos-canvas.md) | macOS Canvas panel: WKWebView, URL scheme, agent API (show/hide/navigate/eval/snapshot), A2UI v0.8 | Verified |
| [macos-gateway-lifecycle.md](01-getting-started/macos-gateway-lifecycle.md) | macOS Gateway lifecycle: launchd default, attach-only mode, unsigned dev builds, remote mode | Verified |
| [macos-icon.md](01-getting-started/macos-icon.md) | macOS menu bar icon states: idle/paused/voice-trigger/working animations, wiring points | Verified |
| [macos-skills.md](01-getting-started/macos-skills.md) | macOS skills via Gateway: install actions, installer preference, API key config, remote mode | Verified |
| [macos-voice-wake.md](01-getting-started/macos-voice-wake.md) | macOS voice wake & push-to-talk: timing params, overlay invariants, sticky overlay fix, forwarding | Verified |
| [nodes-images.md](01-getting-started/nodes-images.md) | Node image/media handling: outbound resize/size limits, inbound context vars (MediaPath/MediaUrl/Transcript), understanding limits, Docker isolation, photos.latest | Verified |
| [release-policy.md](01-getting-started/release-policy.md) | Release policy: stable/beta/dev channels, YYYY.M.D versioning (not zero-padded), beta-first strategy, preflight, npm workflow | Verified |
| [personal-assistant-quickstart.md](01-getting-started/personal-assistant-quickstart.md) | Personal assistant quickstart: two-phone WhatsApp architecture, allowFrom config, workspace templates, heartbeat, media handling | Verified |
| [onboarding-wizard-reference.md](01-getting-started/onboarding-wizard-reference.md) | Onboarding wizard reference: all 7 steps, non-interactive flags, 12+ provider examples, SecretRef mode, multi-agent setup | Verified |
| [macos-menu-bar.md](01-getting-started/macos-menu-bar.md) | macOS menu bar status logic: session priority model, IconState enum, glyph mapping, activity types, debug override | Verified |
| [macos-dev-setup.md](01-getting-started/macos-dev-setup.md) | macOS developer setup from source: Xcode 26.2+ prereqs, build steps, ad-hoc signing, permission crash fix | Verified |
| [pi-dev-workflow.md](01-getting-started/pi-dev-workflow.md) | Pi integration development: quality gates, test patterns, live provider testing, interactive dev tools, state directory | Verified |
| [features-overview.md](01-getting-started/features-overview.md) | Full feature list: channels (built-in + bundled plugins), agent, providers, media generation matrix, apps, tools | Verified |
| [soul-md-guide.md](01-getting-started/soul-md-guide.md) | SOUL.md personality guide: what belongs, the Molty prompt, good vs bad rules, one warning | Verified |
| [installer-internals.md](01-getting-started/installer-internals.md) | Installer scripts: install.sh/install-cli.sh/install.ps1 — full flow, all flags, env vars, CI usage, troubleshooting | Verified |
| [updating-guide.md](01-getting-started/updating-guide.md) | Updating guide: openclaw update command, channel flags, auto-updater config, post-update steps, rollback | Verified |
| [matrix-migration.md](01-getting-started/matrix-migration.md) | Matrix migration full reference: auto migration, encrypted state recovery, complete error message catalog, starting fresh | Verified |
| [workspace-templates-reference.md](01-getting-started/workspace-templates-reference.md) | Workspace templates reference: full default template content for AGENTS/BOOT/BOOTSTRAP/HEARTBEAT/IDENTITY/SOUL/TOOLS/USER | Verified |
| [default-agents-personal-assistant.md](01-getting-started/default-agents-personal-assistant.md) | Default AGENTS.md personal assistant: full skill roster (mcporter/Peekaboo/camsnap/oracle/imsg/wacli/gog/sag/etc), safety defaults, session start, usage notes, backup tip | Verified |
| [node-js-requirements.md](01-getting-started/node-js-requirements.md) | Node.js requirements and install guide: version requirements, per-platform install (Homebrew/nodesource/winget), version managers, PATH troubleshooting | Verified |
| [pi-integration-architecture.md](01-getting-started/pi-integration-architecture.md) | Pi SDK integration architecture: embedded AgentSession, package dependencies, core flow (runEmbeddedPiAgent), key source files, tool injection, failover | Verified |
| [agent-runtime.md](01-getting-started/agent-runtime.md) | Agent Runtime overview: workspace, bootstrap files, built-in tools, skills loading order, session storage, steering/queue modes, block streaming, model ref parsing | Verified |
| [device-models-database.md](01-getting-started/device-models-database.md) | Device Model Database: macOS app Apple device friendly names, vendored JSON, updating/pinning upstream commits | Verified |

### 02 - Error Fixes
| File | Description | Status |
|------|-------------|--------|
| [common-errors.md](02-error-fixes/common-errors.md) | Quick-reference error catalog | Complete |
| [installation-errors.md](02-error-fixes/installation-errors.md) | Install-time errors and fixes | Complete |
| [runtime-errors.md](02-error-fixes/runtime-errors.md) | Gateway and agent runtime errors | Complete |
| [connection-errors.md](02-error-fixes/connection-errors.md) | Channel and network connectivity errors | Complete |
| [model-errors.md](02-error-fixes/model-errors.md) | Model selection, auth, and failover errors | Complete |
| [node-tsx-crash.md](02-error-fixes/node-tsx-crash.md) | Node + tsx `__name is not a function` crash: esbuild keepNames issue, Node version matrix, fix (use Node 24) | Verified |

### 03 - Optimal Setups
| File | Description | Status |
|------|-------------|--------|
| [hardware-recommendations.md](03-optimal-setups/hardware-recommendations.md) | Recommended hardware for running OpenClaw | Complete |
| [software-config.md](03-optimal-setups/software-config.md) | Optimal software configuration | Complete |
| [environment-variables.md](03-optimal-setups/environment-variables.md) | All environment variable references | Complete |
| [performance-tuning.md](03-optimal-setups/performance-tuning.md) | Performance and latency tuning tips | Complete |
| [heartbeat-configuration.md](03-optimal-setups/heartbeat-configuration.md) | Full heartbeat config (activeHours, isolatedSession, lightContext, tasks: blocks, manual wake, visibility controls) | Verified |
| [gateway-administration.md](03-optimal-setups/gateway-administration.md) | Complete gateway CLI reference: lifecycle, config, agents, sessions, logs, backup/restore | Verified |
| [cron-and-automation.md](03-optimal-setups/cron-and-automation.md) | Cron jobs, hooks, standing orders, webhooks, Gmail PubSub — full official reference | Verified |
| [tools-reference.md](03-optimal-setups/tools-reference.md) | All built-in tools with config examples; BTW side questions, loop detection, tool groups | Verified |
| [background-tasks-and-taskflow.md](03-optimal-setups/background-tasks-and-taskflow.md) | Background task ledger (what creates tasks, lifecycle, CLI, audit) and Task Flow orchestration | Verified |
| [timezone-configuration.md](03-optimal-setups/timezone-configuration.md) | Timezone/envelope config: envelopeTimezone, userTimezone, timeFormat; full date-time reference | Verified |
| [lobster-workflows.md](03-optimal-setups/lobster-workflows.md) | Lobster workflow engine: deterministic pipelines, approval gates, resume tokens, LLM Task plugin | Verified |
| [slash-commands-reference.md](03-optimal-setups/slash-commands-reference.md) | Full slash command reference: all commands, directives, config, model selection, /debug, /config, /mcp, /plugins | Verified |
| [agent-send-cli.md](03-optimal-setups/agent-send-cli.md) | `openclaw agent` CLI: scripted agent turns, session targeting, channel delivery, all flags | Verified |
| [pdf-tool.md](03-optimal-setups/pdf-tool.md) | PDF tool: native mode (Anthropic/Google), extraction fallback, input params, config, error behavior | Verified |
| [diffs-plugin.md](03-optimal-setups/diffs-plugin.md) | Diffs plugin: view/file/both modes, input reference, artifact lifecycle, security model, config | Verified |
| [apply-patch-tool.md](03-optimal-setups/apply-patch-tool.md) | apply_patch tool: structured patch format, operations (add/update/delete/move), config, workspace policy | Verified |
| [reactions-tool.md](03-optimal-setups/reactions-tool.md) | Reactions tool: react/remove emoji reactions, per-channel behavior matrix, reactionLevel config | Verified |
| [code-execution-tool.md](03-optimal-setups/code-execution-tool.md) | code_execution tool: xAI remote Python sandbox, setup, use cases, limits | Verified |
| [browser-tool.md](03-optimal-setups/browser-tool.md) | Browser tool: OpenClaw-managed Chromium profile, remote CDP providers, profiles, security, config | Verified |
| [tts-guide.md](03-optimal-setups/tts-guide.md) | TTS deep dive: 4 providers (ElevenLabs/OpenAI/Microsoft/MiniMax), auto modes, config, model directives, per-user prefs, channel output formats | Verified |
| [thinking-levels.md](03-optimal-setups/thinking-levels.md) | Thinking levels: all levels, directives, fast mode, verbose, reasoning visibility, web chat picker, config reference | Verified |
| [mcp-integration.md](03-optimal-setups/mcp-integration.md) | MCP integration via mcporter bridge: why bridge model, setup, call syntax, OAuth, integration patterns, exec config | Verified |
| [cli-reference.md](03-optimal-setups/cli-reference.md) | Complete CLI reference: all commands with flags, global options, command tree, RPC calls, browser/node/models/cron/security commands | Verified |
| [typing-indicators.md](03-optimal-setups/typing-indicators.md) | Typing indicators: modes (never/instant/thinking/message), typingIntervalSeconds config, per-session override | Verified |
| [bonjour-discovery.md](03-optimal-setups/bonjour-discovery.md) | Bonjour/mDNS discovery: LAN auto-discovery, wide-area over Tailscale, TXT keys, debugging, common failures | Verified |
| [web-search-guide.md](03-optimal-setups/web-search-guide.md) | Web Search: 12 providers (Brave/DDG/Exa/Firecrawl/Gemini/Grok/Kimi/MiniMax/Ollama/Perplexity/SearXNG/Tavily), x_search, web_fetch, auto-detection order, config | Verified |
| [tool-tavily.md](03-optimal-setups/tool-tavily.md) | Tavily: web_search provider + dedicated tavily_search/tavily_extract plugin tools, config, search/extract depth, parameter reference | Verified |
| [tool-firecrawl.md](03-optimal-setups/tool-firecrawl.md) | Firecrawl: web_search provider + firecrawl_search/firecrawl_scrape tools, web_fetch fallback, bot-protection proxy strategy, extraction order | Verified |
| [context-guide.md](03-optimal-setups/context-guide.md) | Context window concepts: /context commands, what counts toward window, slash command types, injected files, history/compaction/pruning, context engine plugin | Verified |
| [oauth-authentication.md](03-optimal-setups/oauth-authentication.md) | OAuth auth: PKCE flow (OpenAI Codex), token sink (auth-profiles.json), storage paths, auto-refresh, multi-account profile routing | Verified |
| [background-exec-process-tool.md](03-optimal-setups/background-exec-process-tool.md) | Background exec + process tool: yieldMs, background flag, host param (auto/sandbox/gateway/node), security modes (deny/allowlist/full), process actions (poll/log/write/send-keys/kill), apply_patch subtool, config examples | Verified |
| [tailscale-integration.md](03-optimal-setups/tailscale-integration.md) | Tailscale integration: Serve/Funnel/bind modes, identity-header auth, prerequisites, CLI examples | Verified |
| [multiple-gateways.md](03-optimal-setups/multiple-gateways.md) | Multiple gateways on same host: isolation requirements, profiles (--profile), rescue-bot guide, port mapping, CDP notes | Verified |
| [remote-access.md](03-optimal-setups/remote-access.md) | Remote access via SSH/tailnet: SSH tunnel, CLI remote defaults, credential precedence, macOS LaunchAgent for persistent tunnel | Verified |
| [system-prompt-guide.md](03-optimal-setups/system-prompt-guide.md) | System prompt structure: all sections, bootstrap file injection, skills injection, prompt modes (full/minimal/none), time handling, provider contributions | Verified |
| [openai-http-api.md](03-optimal-setups/openai-http-api.md) | OpenAI-compatible HTTP API: /v1/chat/completions, /v1/models, /v1/embeddings; agent-first model contract, Open WebUI setup | Verified |
| [openresponses-api.md](03-optimal-setups/openresponses-api.md) | OpenResponses API: /v1/responses endpoint, item-based input (messages/images/files/tools), SSE streaming, file/image limits | Verified |
| [tools-invoke-api.md](03-optimal-setups/tools-invoke-api.md) | Tools Invoke API: /tools/invoke direct tool execution, default HTTP deny list, policy routing, custom deny/allow | Verified |
| [trusted-proxy-auth.md](03-optimal-setups/trusted-proxy-auth.md) | Trusted proxy auth: Pomerium/nginx/Traefik/Caddy setup, security checklist, loopback rules, HSTS, troubleshooting | Verified |
| [agent-loop.md](03-optimal-setups/agent-loop.md) | Agent loop internals: loop phases, queueing/concurrency, hook points (plugin hooks), streaming, reply shaping, timeouts | Verified |
| [messages-guide.md](03-optimal-setups/messages-guide.md) | Messages: inbound dedupe, debouncing, queue modes, body structure, history context, reply threading config | Verified |
| [streaming-guide.md](03-optimal-setups/streaming-guide.md) | Streaming and chunking: block streaming, chunking algorithm, coalescing, human delay, preview streaming (Telegram/Discord/Slack) | Verified |
| [context-engine.md](03-optimal-setups/context-engine.md) | Context engine: plugin slot, 4 lifecycle phases (ingest/assemble/compact/afterTurn), ownsCompaction flag, registration API | Verified |
| [command-queue.md](03-optimal-setups/command-queue.md) | Command queue: lane-aware FIFO, queue modes (steer/followup/collect/steer-backlog), debounce, per-session overrides | Verified |
| [retry-policy.md](03-optimal-setups/retry-policy.md) | Retry policy: per-request retries (not per-flow), Discord 429-only, Telegram transient errors, config reference | Verified |
| [markdown-formatting.md](03-optimal-setups/markdown-formatting.md) | Markdown formatting: IR pipeline, per-channel rendering (Slack mrkdwn/Telegram HTML/Signal ranges), table modes, chunking | Verified |
| [gateway-health-checks.md](03-optimal-setups/gateway-health-checks.md) | Gateway health checks: openclaw status/health commands, health monitor config, common failure scenarios | Verified |
| [gateway-configuration-examples.md](03-optimal-setups/gateway-configuration-examples.md) | Gateway config examples: minimum, starter, multi-platform, secure DM mode, fallbacks, work bot, local models | Verified |
| [network-model.md](03-optimal-setups/network-model.md) | Network model: one gateway per host, loopback-first, canvas host co-location, bind options | Verified |
| [api-usage-costs.md](03-optimal-setups/api-usage-costs.md) | API usage & costs: features that spend API keys (chat/media/embeddings/web search/TTS), cost commands, key discovery | Verified |
| [cli-backends-guide.md](03-optimal-setups/cli-backends-guide.md) | CLI backends: Codex CLI / Gemini CLI as fallback, config reference, sessions, bundle MCP, bundled plugin defaults | Verified |
| [gateway-configuration.md](03-optimal-setups/gateway-configuration.md) | Gateway configuration overview: editing methods, strict validation, common tasks, hot reload, env vars, RPC | Verified |
| [gateway-logging.md](03-optimal-setups/gateway-logging.md) | Gateway logging: file logger config, console output, WS log modes, tool summary redaction, log tailing | Verified |
| [gateway-troubleshooting.md](03-optimal-setups/gateway-troubleshooting.md) | Gateway troubleshooting runbook: command ladder, all failure scenarios, auth detail codes | Verified |
| [gateway-doctor.md](03-optimal-setups/gateway-doctor.md) | Gateway doctor: all 19+ check categories, legacy config migration table, state migrations, repair modes | Verified |
| [gateway-protocol.md](03-optimal-setups/gateway-protocol.md) | Gateway WebSocket protocol: handshake flow, roles/scopes, auth flow, all RPC method families, event families | Verified |
| [gateway-authentication.md](03-optimal-setups/gateway-authentication.md) | Gateway authentication (model providers): API keys, Claude CLI reuse, key rotation, per-session/per-agent auth order | Verified |
| [gateway-pairing.md](03-optimal-setups/gateway-pairing.md) | Gateway node pairing: pairing flow, CLI workflow, approval scope requirements, command gating (2026.3.31+) | Verified |
| [gateway-configuration-reference.md](03-optimal-setups/gateway-configuration-reference.md) | Full config field reference: channels (WhatsApp/Telegram/Discord/Slack/Google Chat/Signal/Matrix/iMessage), DM/group policies, multi-account, commands, agents | Verified |
| [automation-hooks.md](03-optimal-setups/automation-hooks.md) | Automation hooks: 13 event types, hook structure (HOOK.md+handler.ts), 4 bundled hooks, discovery order, CLI commands, webhook hooks | Verified |
| [standing-orders-guide.md](03-optimal-setups/standing-orders-guide.md) | Standing orders: permanent agent authority framework, Execute-Verify-Report pattern, examples, integration with cron | Verified |
| [taskflow-guide.md](03-optimal-setups/taskflow-guide.md) | Task Flow orchestration: managed vs mirrored modes, durable state, revision tracking, cancel semantics, CLI commands | Verified |
| [cli-devices.md](03-optimal-setups/cli-devices.md) | `openclaw devices` CLI: list/approve/reject/rotate/revoke device tokens, token drift recovery | Verified |
| [cli-channels.md](03-optimal-setups/cli-channels.md) | `openclaw channels` CLI: status/capabilities/resolve/logs, add/remove accounts, multi-account promotion | Verified |
| [cli-sessions.md](03-optimal-setups/cli-sessions.md) | `openclaw sessions` CLI: list sessions, cleanup/pruning, dry-run, all scope flags | Verified |
| [cli-nodes.md](03-optimal-setups/cli-nodes.md) | `openclaw nodes` CLI: list/approve/reject nodes, invoke capabilities, approval scope requirements | Verified |
| [cli-cron.md](03-optimal-setups/cli-cron.md) | `openclaw cron` CLI: add/edit/remove/run jobs, delivery flags, retry backoff, model precedence, retention | Verified |
| [cli-models.md](03-optimal-setups/cli-models.md) | `openclaw models` CLI: status/list/set/scan, probe options, aliases, fallbacks, auth profiles | Verified |
| [webchat-guide.md](03-optimal-setups/webchat-guide.md) | WebChat: native Gateway chat UI, chat.history/send/inject operations, history bounds, display normalization, auth, read-only offline mode | Verified |
| [tui-guide.md](03-optimal-setups/tui-guide.md) | TUI (Terminal UI): openclaw tui, agents/sessions, keyboard shortcuts, slash commands, local shell (! prefix), delivery mode, pickers | Verified |
| [dashboard-guide.md](03-optimal-setups/dashboard-guide.md) | Dashboard access: auth methods (token/password/Tailscale/trusted-proxy), unauthorized/1008 troubleshooting, token drift, language picker | Verified |
| [gateway-presence.md](03-optimal-setups/gateway-presence.md) | Presence system: presence data fields, producers, TTL/capacity limits, query method, connection modes | Verified |
| [gateway-typebox-protocol.md](03-optimal-setups/gateway-typebox-protocol.md) | TypeBox protocol schema: frame types, schema source locations, core methods/events, versioning, generation pipeline | Verified |
| [background-tasks-reference.md](03-optimal-setups/background-tasks-reference.md) | Background Tasks: activity ledger, task lifecycle (queued→running→terminal), push notifications, /tasks chat board, 7-day retention | Verified |
| [cron-scheduled-tasks.md](03-optimal-setups/cron-scheduled-tasks.md) | Cron scheduled tasks: schedule types (at/every/cron), execution styles (main/isolated/custom), delivery, Gmail PubSub, webhooks | Verified |
| [model-failover.md](03-optimal-setups/model-failover.md) | Model failover & auth rotation: two-stage recovery (profile rotation → model fallback), cooldown schedule, billing disables, config reference | Verified |
| [btw-side-questions.md](03-optimal-setups/btw-side-questions.md) | /btw side questions: ephemeral one-shot queries that bypass transcript, delivery by platform (TUI/Telegram/web) | Verified |
| [loop-detection.md](03-optimal-setups/loop-detection.md) | Tool loop detection: 3 detectors (generic/poll/ping-pong), 3 threshold levels (warning/critical/circuit-breaker), per-agent config | Verified |
| [web-fetch-tool.md](03-optimal-setups/web-fetch-tool.md) | web_fetch tool: plain HTTP GET + Readability extraction, Firecrawl fallback, config reference, vs browser tool comparison | Verified |
| [debugging-guide.md](03-optimal-setups/debugging-guide.md) | Debugging guide: /debug commands, raw stream logging (OPENCLAW_RAW_STREAM), dev profile isolation, diagnostic flags | Verified |
| [diagnostics-flags.md](03-optimal-setups/diagnostics-flags.md) | Diagnostics flags: subsystem-level debug logging, pattern matching (telegram.*), env var config, JSONL log output | Verified |
| [transcript-hygiene.md](03-optimal-setups/transcript-hygiene.md) | Transcript hygiene: in-memory adjustments (image sanitization, malformed tool calls, inter-session provenance, provider-specific rules) | Verified |
| [search-providers-reference.md](03-optimal-setups/search-providers-reference.md) | Web search providers deep-dive: all 8 providers (Brave/DuckDuckGo/Exa/Gemini/Grok/Kimi/SearXNG/Ollama) with full config and params | Verified |
| [logging-guide.md](03-optimal-setups/logging-guide.md) | Logging configuration: file paths, levels, console styles, JSONL format, redaction, CLI tail options, diagnostics events, OpenTelemetry/OTLP export with full metrics/spans catalog | Verified |
| [date-time-config.md](03-optimal-setups/date-time-config.md) | Date and time configuration: envelope timezone (local/utc/user/IANA), timestamp display, system prompt time zone, userTimezone, timeFormat, tool payloads | Verified |
| [llm-task-tool.md](03-optimal-setups/llm-task-tool.md) | LLM Task tool: JSON-only LLM calls with schema validation, allowedModels, Lobster workflow integration, security model | Verified |
| [skills-config-reference.md](03-optimal-setups/skills-config-reference.md) | Skills config: load.extraDirs/watch, install.nodeManager, per-agent allow lists, per-skill env/apiKey, sandboxed skills | Verified |
| [ci-integration.md](03-optimal-setups/ci-integration.md) | CI pipeline: 16 jobs, scope detection, fail-fast order, runner types, local CI replication | Verified |
| [gateway-discovery.md](03-optimal-setups/gateway-discovery.md) | Gateway discovery and transports: Bonjour DNS-SD, Tailnet MagicDNS, SSH fallback, transport priority, security model | Verified |
| [browser-linux-troubleshooting.md](03-optimal-setups/browser-linux-troubleshooting.md) | Browser tool Linux troubleshooting: snap Chromium conflict, .deb Chrome fix, attachOnly config, CDP vs user profile | Verified |
| [browser-wsl2-troubleshooting.md](03-optimal-setups/browser-wsl2-troubleshooting.md) | Browser tool WSL2/Windows troubleshooting: split-host CDP, 5-layer validation, common errors, quick checklist | Verified |
| [cli-gateway.md](03-optimal-setups/cli-gateway.md) | Gateway CLI: run/service/install/query, startup guards, launchctl override troubleshooting | Verified |
| [cli-agents.md](03-optimal-setups/cli-agents.md) | Agents management CLI: list/add/bind/unbind/delete, routing bindings, account-scoped upgrade behavior | Verified |
| [cli-security-secrets.md](03-optimal-setups/cli-security-secrets.md) | Security audit + secrets CLI: all audit checks, secrets operator loop (audit/configure/apply/reload) | Verified |
| [cli-plugins-hooks.md](03-optimal-setups/cli-plugins-hooks.md) | Plugins + hooks CLI: install/enable/disable/inspect, hooks list/trigger/install/enable | Verified |
| [cli-maintenance.md](03-optimal-setups/cli-maintenance.md) | Maintenance CLI: backup, reset, doctor, health, status, logs, update — all flags and behaviors | Verified |
| [cli-browser-mcp-acp.md](03-optimal-setups/cli-browser-mcp-acp.md) | Browser/MCP/ACP CLI: browser lifecycle/profiles, mcp serve bridge, acp compatibility matrix | Verified |
| [cli-setup-misc.md](03-optimal-setups/cli-setup-misc.md) | Setup + misc CLI: config/setup/onboard/pairing/memory/system/directory/dns/completion/webhooks/voicecall/tui/sandbox | Verified |
| [cli-qr-message.md](03-optimal-setups/cli-qr-message.md) | QR CLI: setup codes, bootstrap tokens, flags; Message CLI: send/react/edit/delete/pin/thread/emoji/role, platform targets, broadcast | Verified |
| [cli-configure-docs-skills.md](03-optimal-setups/cli-configure-docs-skills.md) | Configure wizard (9 sections, provider prefs, SecretRef); Docs CLI (live search); Skills CLI (list/search/install/update, ClawHub) | Verified |
| [cli-node.md](03-optimal-setups/cli-node.md) | `openclaw node` CLI: run/install headless node host, browser proxy, gateway auth resolution, pairing, exec approval canonicalization | Verified |
| [browser-login-guide.md](03-optimal-setups/browser-login-guide.md) | Browser login: isolated Chrome profile architecture, manual login workflow, X/Twitter bot-detection avoidance, sandboxed agent browser access | Verified |
| [developer-testing-guide.md](03-optimal-setups/developer-testing-guide.md) | Developer testing: 3 Vitest suites, Docker runners, live provider layers (direct model/gateway smoke/Android/ACP/CLI/media), perf profiling | Verified |
| [rpc-adapters.md](03-optimal-setups/rpc-adapters.md) | RPC adapters: HTTP daemon (signal-cli), stdio child process (legacy iMessage imsg), general adapter principles | Verified |
| [media-overview.md](03-optimal-setups/media-overview.md) | Media overview: full provider capability matrix (image/video/music/TTS/STT), async generation flow, configuration | Verified |
| [remote-gateway-setup.md](03-optimal-setups/remote-gateway-setup.md) | Remote gateway SSH tunnel: quick setup, SSH config, macOS LaunchAgent for persistent tunnel, troubleshooting | Verified |
| [search-brave.md](03-optimal-setups/search-brave.md) | Brave Search: API key setup, config (web/llm-context modes), all tool parameters, pricing notes | Verified |
| [search-duckduckgo.md](03-optimal-setups/search-duckduckgo.md) | DuckDuckGo Search: key-free setup, config, region/SafeSearch params, auto-detection order, limitations | Verified |
| [search-exa.md](03-optimal-setups/search-exa.md) | Exa Search: neural/keyword/hybrid modes, content extraction (text/highlights/summary), all search modes and parameters | Verified |
| [search-gemini.md](03-optimal-setups/search-gemini.md) | Gemini Search: Google Search grounding, AI-synthesized answers with citations, SSRF-safe redirect resolution | Verified |
| [search-grok.md](03-optimal-setups/search-grok.md) | Grok Search: xAI web-grounded answers, x_search integration for Twitter/X posts, XAI_API_KEY setup | Verified |
| [search-kimi.md](03-optimal-setups/search-kimi.md) | Kimi Search: Moonshot web search, China/international region setup, kimi-k2.5 model, baseUrl inheritance | Verified |
| [search-ollama.md](03-optimal-setups/search-ollama.md) | Ollama Web Search: key-free setup, ollama signin requirement, experimental endpoint, host config reuse | Verified |
| [search-perplexity.md](03-optimal-setups/search-perplexity.md) | Perplexity Search: native Search API vs OpenRouter/Sonar compat, transport auto-selection, all tool parameters (country/language/freshness/date/domain), domain filter rules | Verified |
| [search-searxng.md](03-optimal-setups/search-searxng.md) | SearXNG Search: self-hosted key-free provider, Docker setup, categories/language config, auto-detection last | Verified |

### 04 - Security
| File | Description | Status |
|------|-------------|--------|
| [hardening-guide.md](04-security/hardening-guide.md) | Security hardening checklist | Complete |
| [api-key-management.md](04-security/api-key-management.md) | API key storage and rotation | Complete |
| [network-security.md](04-security/network-security.md) | Network and port security | Complete |
| [access-control.md](04-security/access-control.md) | Pairing, allowlists, DM policy | Complete |
| [vulnerability-notes.md](04-security/vulnerability-notes.md) | Risk areas with mitigations; trust boundary matrix; quick audit commands (`openclaw security audit`) | Verified |
| [sandboxing.md](04-security/sandboxing.md) | Sandboxing: modes (off/non-main/all), scope, backends (Docker/SSH/OpenShell), workspace access, bind mounts | Verified |
| [openshell-backend.md](04-security/openshell-backend.md) | OpenShell managed sandbox: mirror vs remote modes, config reference, lifecycle commands | Verified |
| [prompt-injection-defense.md](04-security/prompt-injection-defense.md) | Prompt injection attack vectors and defenses | Verified |
| [elevated-mode.md](04-security/elevated-mode.md) | Elevated mode: sandbox escape with allowlists, directives, resolution order, what it doesn't control | Verified |
| [exec-tool-and-approvals.md](04-security/exec-tool-and-approvals.md) | Exec tool (host routing, parameters, PATH, apply_patch) + Exec approvals (YOLO mode, allowlist, safe bins, approval flow, chat forwarding) | Verified |
| [sandbox-tool-policy-elevated.md](04-security/sandbox-tool-policy-elevated.md) | Sandbox vs tool policy vs elevated mental model; tool groups; sandbox jail debug guide | Verified |
| [multi-agent-sandbox-tools.md](04-security/multi-agent-sandbox-tools.md) | Per-agent sandbox + tool policy config: examples, filtering order (8 layers), recipes, migration guide, troubleshooting | Verified |
| [secrets-management.md](04-security/secrets-management.md) | SecretRefs: env/file/exec providers, 1Password/Vault/sops integration, MCP env vars, SSH sandbox, audit + configure workflow | Verified |
| [threat-model-atlas.md](04-security/threat-model-atlas.md) | MITRE ATLAS threat model v1.0: scope, formal model targets (gateway exposure, exec pipeline, pairing, ingress gating, routing isolation) | Verified |
| [formal-verification.md](04-security/formal-verification.md) | Formal verification: TLA+/TLC models in vignesh07/openclaw-formal-models; full model inventory with green/red targets | Verified |
| [gateway-lock.md](04-security/gateway-lock.md) | Gateway lock: exclusive TCP bind mechanism, GatewayLockError surface, no stale lock files, operational notes | Verified |
| [bridge-protocol-legacy.md](04-security/bridge-protocol-legacy.md) | Bridge protocol (legacy, REMOVED): historical TCP bridge reference; migrate to Gateway Protocol WS | Verified |
| [secretref-credential-surface.md](04-security/secretref-credential-surface.md) | SecretRef credential surface: canonical list of supported user-supplied credentials, scope boundaries, unsupported credentials | Verified |
| [auth-credential-semantics.md](04-security/auth-credential-semantics.md) | Auth credential semantics: token vs OAuth types, expiration validation, auth.order exclusion, reason codes, SecretRef policy | Verified |
| [gateway-security-guide.md](04-security/gateway-security-guide.md) | Comprehensive gateway security: trust model, DM policies, auth modes, network exposure, sandboxing, tool access, exec controls, browser SSRF, audit checks, incident response | Verified |
| [secrets-plan-contract.md](04-security/secrets-plan-contract.md) | Secrets apply plan contract: plan JSON format, supported target types, validation rules, exec provider controls, operator loop | Verified |
| [contributing-threat-model.md](04-security/contributing-threat-model.md) | Contributing to the threat model: ways to contribute (threats/mitigations/attack chains), threat ID system (T-EXEC-XXX format), risk levels, ATLAS framework, review process | Verified |

### 05 - Memory Optimization
| File | Description | Status |
|------|-------------|--------|
| [context-window-optimization.md](05-memory-optimization/context-window-optimization.md) | Context window and token management; compaction config, manual `/compact`, compaction hooks | Verified |
| [caching-strategies.md](05-memory-optimization/caching-strategies.md) | Session caching and prompt caching | Complete |
| [resource-monitoring.md](05-memory-optimization/resource-monitoring.md) | Monitoring resource usage | Complete |
| [session-history-management.md](05-memory-optimization/session-history-management.md) | Session lifecycle, reset options (daily/idle/manual), dmScope isolation, identityLinks, maintenance mode, cross-agent search | Verified |
| [dreaming.md](05-memory-optimization/dreaming.md) | Dreaming (experimental): background memory consolidation, 3-phase model (light/deep/REM), ranking signals, Dreams UI, CLI workflow | Verified |
| [memory-config-reference.md](05-memory-optimization/memory-config-reference.md) | Complete memory config: providers, hybrid search, MMR, temporal decay, Bedrock, local embeddings, QMD, dreaming config | Verified |
| [prompt-caching.md](05-memory-optimization/prompt-caching.md) | Prompt caching deep dive: cacheRetention config, per-provider behavior (Anthropic/OpenAI/Gemini/Bedrock), system-prompt cache boundary, diagnostics | Verified |
| [token-use.md](05-memory-optimization/token-use.md) | Token use and costs: system prompt composition, context window contents, viewing usage (/status//usage), cost estimation, reduction tips | Verified |
| [session-pruning.md](05-memory-optimization/session-pruning.md) | Session pruning: in-memory tool result trimming, cache TTL mode, legacy image cleanup, comparison with compaction | Verified |
| [compaction-guide.md](05-memory-optimization/compaction-guide.md) | Compaction deep dive: triggers (auto/error/manual), config (model/notifyUser), memory integration, plugin hooks, disk persistence | Verified |
| [session-store-reference.md](05-memory-optimization/session-store-reference.md) | Session store architecture: sessions.json structure, key patterns, store maintenance (pruning/caps/rotation), NO_REPLY token, transcript entry types | Verified |
| [memory-overview.md](05-memory-optimization/memory-overview.md) | Memory overview: 3 file types (MEMORY.md/daily/DREAMS.md), memory_search+memory_get tools, auto flush, dreaming opt-in | Verified |
| [memory-builtin-engine.md](05-memory-optimization/memory-builtin-engine.md) | Builtin SQLite memory engine: FTS5+vector hybrid search, 6 embedding providers, auto-detect, sqlite-vec, extra paths | Verified |
| [memory-honcho.md](05-memory-optimization/memory-honcho.md) | Honcho AI-native memory: cross-session, user modeling, 5 tools, plugin install, self-hosted option, migration | Verified |
| [memory-qmd-engine.md](05-memory-optimization/memory-qmd-engine.md) | QMD local-first sidecar: reranking+query expansion, extra path/session indexing, search scope, GGUF auto-download | Verified |
| [memory-search.md](05-memory-optimization/memory-search.md) | Memory search: hybrid vector+BM25, 7 providers, temporal decay (30d half-life), MMR diversity, multimodal memory | Verified |
| [session-management-compaction.md](05-memory-optimization/session-management-compaction.md) | Session architecture deep dive: two-layer persistence (sessions.json + transcripts), session keys/IDs, auto-compaction, NO_REPLY sentinel | Verified |

### 06 - Models
| File | Description | Status |
|------|-------------|--------|
| [best-models-ranked.md](06-models/best-models-ranked.md) | Community-recommended model rankings | Complete |
| [model-comparison.md](06-models/model-comparison.md) | Provider and model comparison table | Complete |
| [multi-model-setups.md](06-models/multi-model-setups.md) | Multi-model and failover configurations | Complete |
| [model-routing.md](06-models/model-routing.md) | Routing logic and per-agent model settings | Complete |
| [local-vs-cloud.md](06-models/local-vs-cloud.md) | Local model vs cloud provider tradeoffs | Complete |
| [providers-reference.md](06-models/providers-reference.md) | All 40+ providers with config notes and tradeoffs | Complete |
| [multi-agent-patterns.md](06-models/multi-agent-patterns.md) | 6 named multi-agent patterns: work/personal split, specialist agents, monitoring stack, subagents | Verified + Community |
| [subagents-guide.md](06-models/subagents-guide.md) | Sub-agents deep dive: spawn, thread-bound sessions (Discord), nesting/orchestrator pattern, concurrency, announce chain | Verified |
| [provider-authentication.md](06-models/provider-authentication.md) | All auth types: API key, OAuth, subscription tokens; cooldowns; error reference | Verified |
| [acp-agents.md](06-models/acp-agents.md) | ACP agent harness sessions: running Codex/Claude Code/Gemini CLI through OpenClaw, bound sessions, thread bindings, `/acp` commands | Verified |
| [oauth-guide.md](06-models/oauth-guide.md) | OAuth token sink, storage (auth-profiles.json), PKCE flow, refresh/expiry, multiple accounts + profiles | Verified |
| [usage-tracking.md](06-models/usage-tracking.md) | Provider usage/quota tracking: where it shows up, per-provider notes (Anthropic/Codex/MiniMax/GitHub Copilot/Gemini/Xiaomi/z.ai) | Verified |
| [delegate-architecture.md](06-models/delegate-architecture.md) | Delegate architecture: capability tiers (read-only/send-on-behalf/proactive), hardening prerequisites, Microsoft 365 + Google Workspace setup | Verified |
| [provider-anthropic.md](06-models/provider-anthropic.md) | Anthropic provider: API key + Claude CLI auth, adaptive thinking, fast mode, prompt caching (short/long), 1M context beta | Verified |
| [provider-openai.md](06-models/provider-openai.md) | OpenAI provider: API key + Codex OAuth routes, personality overlay, image/video generation, WebSocket transport, priority processing | Verified |
| [provider-xai.md](06-models/provider-xai.md) | xAI/Grok provider: API key auth, Grok model family, web search, image/video gen, fast-mode variants, tool_stream | Verified |
| [provider-groq.md](06-models/provider-groq.md) | Groq provider: LPU inference, API key auth, Llama/Gemma/Mixtral models, Whisper audio transcription | Verified |
| [provider-ollama.md](06-models/provider-ollama.md) | Ollama provider: local LLM, native API (not /v1), auto-discovery, reasoning model support, remote Ollama | Verified |
| [provider-github-copilot.md](06-models/provider-github-copilot.md) | GitHub Copilot provider: device OAuth login, model availability by tier, VS Code proxy option | Verified |
| [provider-minimax.md](06-models/provider-minimax.md) | MiniMax provider: M2.7 reasoning model, image/TTS/music/video gen, OAuth + API key, regional endpoints | Verified |
| [provider-google.md](06-models/provider-google.md) | Google (Gemini) provider: API key + Gemini CLI OAuth, Gemini 3.1 model family, image/video/music gen, web search, thinking, prompt caching | Verified |
| [provider-bedrock.md](06-models/provider-bedrock.md) | Amazon Bedrock provider: AWS credential chain (env/profile/IMDS/bearer), auto-discovery, IAM policy, guardrails, memory embeddings | Verified |
| [provider-deepseek.md](06-models/provider-deepseek.md) | DeepSeek provider: API key, deepseek-chat + deepseek-reasoner (chain-of-thought), 131K context | Verified |
| [provider-mistral.md](06-models/provider-mistral.md) | Mistral provider: multimodal + code + reasoning models, Voxtral audio transcription, mistral-embed memory embeddings | Verified |
| [provider-openrouter.md](06-models/provider-openrouter.md) | OpenRouter provider: 100+ models via unified API, auto routing, Anthropic cache preservation, thinking model support | Verified |
| [provider-together.md](06-models/provider-together.md) | Together AI provider: open-source models (Llama/Kimi/DeepSeek/GLM), Wan video generation, ultra-high context Llama-4 | Verified |
| [provider-litellm.md](06-models/provider-litellm.md) | LiteLLM provider: self-hosted proxy, consolidated cost tracking, spend-limited keys, automatic failover across backends | Verified |
| [provider-vllm.md](06-models/provider-vllm.md) | vLLM provider: high-performance local inference, auto-discovery, manual baseUrl config, limitations vs native providers | Verified |
| [provider-moonshot.md](06-models/provider-moonshot.md) | Moonshot AI (Kimi) provider: two separate providers (moonshot/kimi), Kimi K2 models, native thinking, Kimi web search | Verified |
| [provider-fal.md](06-models/provider-fal.md) | fal provider: media generation (image + video), FLUX image models, queue-based video jobs, aspect ratio limitations | Verified |
| [provider-zai.md](06-models/provider-zai.md) | Z.AI (GLM) provider: 13 GLM variants, global + China regional endpoints, Coding Plan OAuth, tool_stream default | Verified |
| [provider-xiaomi.md](06-models/provider-xiaomi.md) | Xiaomi MiMo provider: mimo-v2-flash/pro/omni models, 1M context (pro), multimodal (omni), reasoning support | Verified |
| [provider-fireworks.md](06-models/provider-fireworks.md) | Fireworks AI provider: OpenAI-compat API, Kimi K2.5 Turbo (Fire Pass) default router, 256K context, custom model IDs | Verified |
| [provider-nvidia.md](06-models/provider-nvidia.md) | NVIDIA provider: NGC API key, Nemotron/NeMo models, OpenAI-compat, Llama 3.1/3.3 and Mistral NeMo catalog | Verified |
| [provider-huggingface.md](06-models/provider-huggingface.md) | Hugging Face Inference provider: HF_TOKEN auth, 100+ models via router API, live model discovery, :fastest/:cheapest suffixes | Verified |
| [provider-qwen.md](06-models/provider-qwen.md) | Qwen provider (Alibaba): Qwen3 family, 1M context, 4-endpoint plan table (Standard/Coding × China/Global), Coding Plan variants, Wan video generation | Verified |
| [provider-alibaba.md](06-models/provider-alibaba.md) | Alibaba provider: Wan2.6/2.7 video generation models (t2v/i2v/r2v), 10s max, single key shared with Qwen | Verified |
| [provider-perplexity.md](06-models/provider-perplexity.md) | Perplexity web search provider: native API (pplx-) vs OpenRouter (sk-or-) auto-selection, domain/language/date filters | Verified |
| [provider-cloudflare.md](06-models/provider-cloudflare.md) | Cloudflare AI Gateway provider: analytics/caching proxy, Anthropic-compatible endpoint, authenticated gateway support | Verified |
| [provider-volcengine.md](06-models/provider-volcengine.md) | Volcengine provider (ByteDance/Doubao): general + coding plan endpoints, Doubao Seed/Kimi/GLM/DeepSeek models | Verified |
| [provider-runway.md](06-models/provider-runway.md) | Runway provider: Gen-4.5 text-to-video/image-to-video, Gen-4 Aleph video-to-video, data URI local file support | Verified |
| [provider-venice.md](06-models/provider-venice.md) | Venice AI provider: private (no-log) + anonymized proxy modes, 41 models (26 private + 15 anonymized), uncensored options | Verified |
| [provider-chutes.md](06-models/provider-chutes.md) | Chutes AI provider: OpenAI-compat, TEE model variants, OAuth + API key, 3 convenience aliases (fast/pro/vision) | Verified |
| [provider-arcee.md](06-models/provider-arcee.md) | Arcee AI provider: Trinity MoE models (Apache 2.0), large-thinking (256K) + large-preview (400B) + mini-26B | Verified |
| [provider-stepfun.md](06-models/provider-stepfun.md) | StepFun provider: China + global endpoints, stepfun + stepfun-plan, step-3.5-flash, 262K context/65K output | Verified |
| [provider-vercel.md](06-models/provider-vercel.md) | Vercel AI Gateway provider: unified endpoint, auto model discovery, shorthand normalization, Anthropic-compatible | Verified |
| [provider-sglang.md](06-models/provider-sglang.md) | SGLang provider: local inference, auto-discovery at :30000, manual config for custom host/port/context, limitations | Verified |
| [provider-qianfan.md](06-models/provider-qianfan.md) | Qianfan provider (Baidu): bce-v3/ALTAK key format, DeepSeek V3.2 + ERNIE 5.0 Thinking, zero-cost preview pricing | Verified |
| [provider-bedrock-mantle.md](06-models/provider-bedrock-mantle.md) | Amazon Bedrock Mantle: GPT-OSS/Qwen/Kimi/GLM via Mantle endpoint, auto-discovery, IAM or bearer token, 12 regions | Verified |
| [provider-claude-max-api-proxy.md](06-models/provider-claude-max-api-proxy.md) | Claude Max API Proxy: community tool for Claude Max subscription, OpenAI-compat localhost:3456, LaunchAgent auto-start | Verified |
| [provider-deepgram.md](06-models/provider-deepgram.md) | Deepgram: audio transcription provider, nova-3 model, DEEPGRAM_API_KEY, language detect/punctuate/smart_format options | Verified |
| [provider-glm.md](06-models/provider-glm.md) | GLM Models: family via Z.AI platform, 13 bundled models (glm-5.1 down to glm-4.5), 5 onboard auth choices | Verified |
| [provider-kilocode.md](06-models/provider-kilocode.md) | Kilo Gateway: unified multi-model API, kilocode/kilo/auto smart-routing, dynamic model discovery, 1M context | Verified |
| [provider-opencode.md](06-models/provider-opencode.md) | OpenCode: Zen (opencode/) + Go (opencode-go/) catalogs, same API key, Kimi/GLM/MiniMax in Go catalog | Verified |
| [provider-vydra.md](06-models/provider-vydra.md) | Vydra: image (grok-imagine), video (veo3 t2v + kling i2v), TTS (ElevenLabs), must use www.vydra.ai base URL | Verified |
| [provider-comfy.md](06-models/provider-comfy.md) | ComfyUI: workflow-driven image/video/music gen, local+cloud modes, per-capability workflow JSON sections | Verified |
| [provider-local-models.md](06-models/provider-local-models.md) | Local models guide: LM Studio recommended setup, hybrid hosted+local config, proxy-style limitations | Verified |
| [provider-synthetic.md](06-models/provider-synthetic.md) | Synthetic provider: Anthropic-compat API, 21 models (Kimi/GLM/Qwen/Llama/DeepSeek), zero-cost, 524K+ context options | Verified |
| [provider-opencode-go.md](06-models/provider-opencode-go.md) | OpenCode Go: Go catalog (opencode-go/ prefix), kimi-k2.5/glm-5/minimax-m2.5, shares OPENCODE_API_KEY with Zen catalog | Verified |
| [provider-byteplus.md](06-models/provider-byteplus.md) | BytePlus International: ARK-based provider for international users, byteplus/byteplus-plan prefixes, Seed/Kimi/GLM catalog, Seedance video gen (seedance-1-0-lite-t2v-250428) | Verified |
| [session-tools-reference.md](06-models/session-tools-reference.md) | Session tools reference: 7 tools (sessions_list/history/send/spawn/yield/subagents/session_status), visibility scoping, orchestration hierarchy | Verified |

### 07 - Skills
| File | Description | Status |
|------|-------------|--------|
| [best-skills.md](07-skills/best-skills.md) | Top community-recommended skills | Complete |
| [skill-pairing-guide.md](07-skills/skill-pairing-guide.md) | Combining skills for powerful workflows | Complete |
| [custom-skill-creation.md](07-skills/custom-skill-creation.md) | How to write custom SKILL.md files | Complete |
| [skill-troubleshooting.md](07-skills/skill-troubleshooting.md) | Debugging skill loading and behavior | Complete |
| [clawhub-catalog.md](07-skills/clawhub-catalog.md) | ClawHub catalog, skill anatomy, SKILL.md format, per-agent scoping, publishing workflow; Control UI search (v2026.4.5) | Verified + Community |
| [openprose.md](07-skills/openprose.md) | OpenProse plugin: markdown-first workflow format, /prose command, .prose file syntax, state modes, security | Verified |
| [plugin-manifest.md](07-skills/plugin-manifest.md) | Plugin manifest (openclaw.plugin.json): field reference, contracts, modelSupport, uiHints, channelConfigs, package.json block | Verified |
| [plugin-architecture.md](07-skills/plugin-architecture.md) | Plugin architecture: 4-layer load pipeline, capability model, plugin shapes, ownership model, channel plugins, legacy hooks | Verified |
| [plugin-sdk-overview.md](07-skills/plugin-sdk-overview.md) | Plugin SDK overview: import convention, registration API, key subpaths (channel/provider/runtime/auth/media) | Verified |
| [plugin-building-guide.md](07-skills/plugin-building-guide.md) | Building plugins: tool plugin quickstart, package/manifest setup, plugin API (registerTool/Provider/Channel/Service/Cli), plugin shapes | Verified |
| [plugin-sdk-entrypoints.md](07-skills/plugin-sdk-entrypoints.md) | Plugin SDK entry points: definePluginEntry/defineChannelPluginEntry/defineSetupPluginEntry, registration modes, CLI best practices | Verified |
| [plugin-sdk-channel-plugins.md](07-skills/plugin-sdk-channel-plugins.md) | Channel plugin SDK: channel plugin anatomy (config/security/pairing/outbound/threading), approvals, narrow SDK subpaths | Verified |
| [plugin-sdk-provider-plugins.md](07-skills/plugin-sdk-provider-plugins.md) | Provider plugin SDK: full walkthrough, manifest fields, API registration, defineSingleProviderPluginEntry, model metadata | Verified |
| [plugin-sdk-runtime.md](07-skills/plugin-sdk-runtime.md) | Plugin SDK runtime helpers: api.runtime namespaces (agents/subagents/taskflows/media/search/config), createPluginRuntimeStore | Verified |
| [community-plugins.md](07-skills/community-plugins.md) | Community plugins catalog: 6 featured plugins (Codex bridge/DingTalk/Lossless Claw/Opik/QQbot/wecom), quality requirements | Verified |
| [voice-call-plugin.md](07-skills/voice-call-plugin.md) | Voice Call plugin: 4 providers (Twilio/Telnyx/Plivo/Mock), streaming transcription, inbound policy, CLI commands, webhook security | Verified |
| [plugin-bundles.md](07-skills/plugin-bundles.md) | Plugin bundles: external format mapping (Codex/Claude/Cursor), supported mappings, security model, install workflow | Verified |
| [plugin-sdk-testing.md](07-skills/plugin-sdk-testing.md) | Plugin SDK testing: Vitest utilities, installCommonResolveTargetErrorCases, channel/provider testing patterns, linting rules | Verified |
| [plugin-sdk-migration.md](07-skills/plugin-sdk-migration.md) | Plugin SDK migration: compat/extension-api deprecation, focused imports, extension-api migration table, removal timeline | Verified |
| [plugin-sdk-setup-config.md](07-skills/plugin-sdk-setup-config.md) | Plugin SDK setup and config: package.json openclaw fields, manifest, setup-entry, config schema, setup wizards, publishing | Verified |
| [clawhub-cli.md](07-skills/clawhub-cli.md) | ClawHub CLI: publishing skills/plugins, search, auth, environment variables, ClawHub vs npm fallback | Verified |
| [creating-skills-guide.md](07-skills/creating-skills-guide.md) | Creating custom skills: SKILL.md format, metadata fields, precedence, writing guidelines, ClawHub publishing | Verified |
| [zalouser-plugin.md](07-skills/zalouser-plugin.md) | Zalo Personal plugin: bundled in new releases, quick setup, directory CLI for IDs, group mention gating, multi-account, delivery ack | Verified |
| [webhooks-plugin.md](07-skills/webhooks-plugin.md) | Webhooks plugin: authenticated HTTP routes → TaskFlows, 13 actions (create_flow/run_task/etc.), SecretRef secrets | Verified |

### 08 - Creative Use Cases
| File | Description | Status |
|------|-------------|--------|
| [automation.md](08-creative-use-cases/automation.md) | Cron, heartbeat, and automation patterns | Complete |
| [development-workflows.md](08-creative-use-cases/development-workflows.md) | Dev assistant workflows with Claude Code/Codex | Complete |
| [research-assistant.md](08-creative-use-cases/research-assistant.md) | Using OpenClaw as a research tool | Complete |
| [home-automation.md](08-creative-use-cases/home-automation.md) | Home automation integrations | Complete |
| [community-showcase.md](08-creative-use-cases/community-showcase.md) | Official showcase: 30+ community projects across dev/automation/knowledge/voice/hardware categories; YouTube walkthroughs; submission guide | Verified |
| [personal-finance.md](08-creative-use-cases/personal-finance.md) | Finance/business automation: autonomous dispute resolution, invoice tracking, market research cron, business comms; config patterns verified | Verified |
| [media-generation.md](08-creative-use-cases/media-generation.md) | Image/video/music generation and TTS: all providers, async flow, ComfyUI local hosting | Verified |
| [image-generation-guide.md](08-creative-use-cases/image-generation-guide.md) | Image generation deep dive: 6 providers, params, editing, capability matrix, fallback order | Verified |
| [video-generation-guide.md](08-creative-use-cases/video-generation-guide.md) | Video generation deep dive: 12 providers, 3 runtime modes, async lifecycle, capability matrix | Verified |
| [music-generation-guide.md](08-creative-use-cases/music-generation-guide.md) | Music generation deep dive: Google/MiniMax/ComfyUI, async lifecycle, lyrics/instrumental controls | Verified |

### 09 - FAQ
| File | Description | Status |
|------|-------------|--------|
| [general-faq.md](09-faq/general-faq.md) | General questions: value proposition, VPS requirements, subscription auth, Bun warning, switching install methods | Verified |
| [technical-faq.md](09-faq/technical-faq.md) | Technical Q&A: file paths reference, auth profiles, gateway ports, model aliases, chat abort commands, cron debugging, skills on Linux | Verified |
| [troubleshooting-faq.md](09-faq/troubleshooting-faq.md) | Troubleshooting: first-60-seconds ladder, heartbeat skip reasons, cron not firing, subagent delivery, dashboard auth | Verified |

### 10 - Tips and Tricks
| File | Description | Status |
|------|-------------|--------|
| [power-user-tips.md](10-tips-and-tricks/power-user-tips.md) | Power user CLI and config tips | Complete |
| [hidden-features.md](10-tips-and-tricks/hidden-features.md) | Lesser-known features and capabilities | Complete |
| [community-wisdom.md](10-tips-and-tricks/community-wisdom.md) | Community-sourced tips from X/Twitter | Complete |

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
