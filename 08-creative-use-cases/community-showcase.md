# Community Showcase

**Last Updated**: 2026-04-07 (Session 37)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/start/showcase.md (2026-04-07)
- https://openclaw.ai (homepage testimonials section)
- https://x.com/steipete (OpenClaw creator)

## Overview

Real projects from the community. See what people are building with OpenClaw.

**Want to be featured?** Share your project in `#self-promotion` on Discord or tag @openclaw on X.

---

## OpenClaw in Action (Video)

- **Full setup walkthrough (28m)** by VelvetShark — https://www.youtube.com/watch?v=SaWSPZoPX34 — "OpenClaw: The self-hosted AI that Siri should have been (Full setup)"
- **OpenClaw showcase video** — https://www.youtube.com/watch?v=mMSKQvlmFuQ
- **OpenClaw community showcase** — https://www.youtube.com/watch?v=5kkIJNUGFho

---

## Fresh from Discord

### PR Review → Telegram Feedback
**@bangnokia** · tags: `review` `github` `telegram`

OpenCode finishes the change → opens a PR → OpenClaw reviews the diff and replies in Telegram with "minor suggestions" plus a clear merge verdict (including critical fixes to apply first).

---

### Wine Cellar Skill in Minutes
**@prades_maxime** · tags: `skills` `local` `csv`

Asked "Robby" (@openclaw) for a local wine cellar skill. It requests a sample CSV export + where to store it, then builds/tests the skill fast (962 bottles in the example).

---

### Tesco Shop Autopilot
**@marchattonhere** · tags: `automation` `browser` `shopping`

Weekly meal plan → regulars → book delivery slot → confirm order. No APIs, just browser control.

---

### SNAG Screenshot-to-Markdown
**@am-will** · tags: `devtools` `screenshots` `markdown` · https://github.com/am-will/snag

Hotkey a screen region → Gemini vision → instant Markdown in your clipboard.

---

### Agents UI
**@kitze** · tags: `ui` `skills` `sync` · https://releaseflow.net/kitze/agents-ui

Desktop app to manage skills/commands across Agents, Claude, Codex, and OpenClaw.

---

### Telegram Voice Notes (papla.media)
**Community** · tags: `voice` `tts` `telegram` · https://papla.media/docs

Wraps papla.media TTS and sends results as Telegram voice notes (no annoying autoplay).

---

### CodexMonitor
**@odrobnik** · tags: `devtools` `codex` `brew` · https://clawhub.ai/odrobnik/codexmonitor

Homebrew-installed helper to list/inspect/watch local OpenAI Codex sessions (CLI + VS Code).

---

### Bambu 3D Printer Control
**@tobiasbischoff** · tags: `hardware` `3d-printing` `skill` · https://clawhub.ai/tobiasbischoff/bambu-cli

Control and troubleshoot BambuLab printers: status, jobs, camera, AMS, calibration, and more.

---

### Vienna Transport (Wiener Linien)
**@hjanuschka** · tags: `travel` `transport` `skill` · https://clawhub.ai/hjanuschka/wienerlinien

Real-time departures, disruptions, elevator status, and routing for Vienna's public transport.

---

### ParentPay School Meals
**@George5562** · tags: `automation` `browser` `parenting`

Automated UK school meal booking via ParentPay. Uses mouse coordinates for reliable table cell clicking.

---

### R2 Upload (Send Me My Files)
**@julianengel** · tags: `files` `r2` `presigned-urls` · https://clawhub.ai/skills/r2-upload

Upload to Cloudflare R2/S3 and generate secure presigned download links. Perfect for remote OpenClaw instances.

---

### iOS App via Telegram
**@coard** · tags: `ios` `xcode` `testflight`

Built a complete iOS app with maps and voice recording, deployed to TestFlight entirely via Telegram chat.

---

### Oura Ring Health Assistant
**@AS** · tags: `health` `oura` `calendar`

Personal AI health assistant integrating Oura ring data with calendar, appointments, and gym schedule.

---

### Kev's Dream Team (14+ Agents)
**@adam91holt** · tags: `multi-agent` `orchestration` `architecture` · https://github.com/adam91holt/orchestrated-ai-articles

14+ agents under one gateway with Opus 4.5 orchestrator delegating to Codex workers. Comprehensive [technical write-up](https://github.com/adam91holt/orchestrated-ai-articles) covering the Dream Team roster, model selection, sandboxing, webhooks, heartbeats, and delegation flows. [Clawdspace](https://github.com/adam91holt/clawdspace) for agent sandboxing.

---

### Linear CLI
**@NessZerra** · tags: `devtools` `linear` `cli` `issues` · https://github.com/Finesssee/linear-cli

CLI for Linear that integrates with agentic workflows (Claude Code, OpenClaw). Manage issues, projects, and workflows from the terminal. First external PR merged!

---

### Beeper CLI
**@jules** · tags: `messaging` `beeper` `cli` `automation` · https://github.com/blqke/beepcli

Read, send, and archive messages via Beeper Desktop. Uses Beeper local MCP API so agents can manage all your chats (iMessage, WhatsApp, etc.) in one place.

---

## Automation & Workflows

### Winix Air Purifier Control
**@antonplex** · tags: `automation` `hardware` `air-quality`

Claude Code discovered and confirmed the purifier controls, then OpenClaw takes over to manage room air quality based on biomarker optimization goals.

---

### Autonomous Error Resolution + PR Creation
**@nateliason** · tags: `devops` `github` `sentry`

> "Yeah this was 1,000% worth it. Separate Claude subscription + Claw, managing Claude Code / Codex sessions I can kick off anywhere, autonomously running tests on my app and capturing errors through a sentry webhook then resolving them and opening PRs... The future is here."

**Pattern**: Sentry webhook → OpenClaw agent → analyze error → fix code → open PR (zero human intervention)

---

### Pretty Sky Camera Shots
**@signalgaining** · tags: `automation` `camera` `skill` `images`

Triggered by a roof camera: ask OpenClaw to snap a sky photo whenever it looks pretty — it designed a skill and took the shot.

---

### Visual Morning Briefing Scene
**@buddyhadry** · tags: `automation` `briefing` `images` `telegram`

A scheduled prompt generates a single "scene" image each morning (weather, tasks, date, favorite post/quote) via an OpenClaw persona.

---

### Padel Court Booking
**@joshp123** · tags: `automation` `booking` `cli` · https://github.com/joshp123/padel-cli

Playtomic availability checker + booking CLI. Never miss an open court again.

---

### Accounting Intake
**Community** · tags: `automation` `email` `pdf`

Collects PDFs from email, preps documents for tax consultant. Monthly accounting on autopilot.

---

### Couch Potato Dev Mode
**@davekiss** · tags: `telegram` `website` `migration` `astro`

Rebuilt entire personal site via Telegram while watching Netflix — Notion → Astro, 18 posts migrated, DNS to Cloudflare. Never opened a laptop.

---

### Job Search Agent
**@attol8** · tags: `automation` `api` `skill`

Searches job listings, matches against CV keywords, and returns relevant opportunities with links. Built in 30 minutes using JSearch API.

---

### Jira Skill Builder
**@jdrhyne** · tags: `automation` `jira` `skill` `devtools`

OpenClaw connected to Jira, then generated a new skill on the fly (before it existed on ClawHub).

---

### Todoist Skill via Telegram
**@iamsubhrajyoti** · tags: `automation` `todoist` `skill` `telegram`

Automated Todoist tasks and had OpenClaw generate the skill directly in Telegram chat.

---

### TradingView Analysis
**@bheem1798** · tags: `finance` `browser` `automation`

Logs into TradingView via browser automation, screenshots charts, and performs technical analysis on demand. No API needed — just browser control.

---

### Slack Auto-Support
**@henrymascot** · tags: `slack` `automation` `support`

Watches company Slack channel, responds helpfully, and forwards notifications to Telegram. Autonomously fixed a production bug in a deployed app without being asked.

---

## Knowledge & Memory

### xuezh Chinese Learning
**@joshp123** · tags: `learning` `voice` `skill` · https://github.com/joshp123/xuezh

Chinese learning engine with pronunciation feedback and study flows via OpenClaw.

---

### WhatsApp Memory Vault
**Community** · tags: `memory` `transcription` `indexing`

Ingests full WhatsApp exports, transcribes 1k+ voice notes, cross-checks with git logs, outputs linked markdown reports.

---

### Obsidian Second Brain
**@christinetyip** · tags: `memory` `obsidian` `whatsapp`

> "Just shipped my first personal AI assistant. On WhatsApp. Builds my second brain while I chat. Memory moves across agents (Codex, Cursor, Manus, etc.) And a lot more skills still to plug in."

**Pattern**: WhatsApp as interface → all conversations auto-saved to Obsidian → persistent cross-agent memory

---

### Karakeep Semantic Search
**@jamesbrooksco** · tags: `search` `vector` `bookmarks` · https://github.com/jamesbrooksco/karakeep-semantic-search

Adds vector search to Karakeep bookmarks using Qdrant + OpenAI/Ollama embeddings.

---

### Inside-Out-2 Memory
**Community** · tags: `memory` `beliefs` `self-model`

Separate memory manager that turns session files into memories → beliefs → evolving self model.

---

## Voice & Phone

### Clawdia Phone Bridge
**@alejandroOPI** · tags: `voice` `vapi` `bridge` · https://github.com/alejandroOPI/clawdia-bridge

Vapi voice assistant ↔ OpenClaw HTTP bridge. Near real-time phone calls with your agent.

---

### OpenRouter Transcription
**@obviyus** · tags: `transcription` `multilingual` `skill` · https://clawhub.ai/obviyus/openrouter-transcribe

Multi-lingual audio transcription via OpenRouter (Gemini, etc). Available on ClawHub.

---

## Infrastructure & Deployment

### Home Assistant Add-on
**@ngutman** · tags: `homeassistant` `docker` `raspberry-pi` · https://github.com/ngutman/openclaw-ha-addon

OpenClaw gateway running on Home Assistant OS with SSH tunnel support and persistent state.

---

### Home Assistant Skill
**ClawHub** · tags: `homeassistant` `skill` `automation` · https://clawhub.ai/skills/homeassistant

Control and automate Home Assistant devices via natural language.

---

### Nix Packaging
**@openclaw** · tags: `nix` `packaging` `deployment` · https://github.com/openclaw/nix-openclaw

Batteries-included nixified OpenClaw configuration for reproducible deployments.

---

### CalDAV Calendar
**ClawHub** · tags: `calendar` `caldav` `skill` · https://clawhub.ai/skills/caldav-calendar

Calendar skill using khal/vdirsyncer. Self-hosted calendar integration.

---

## Home & Hardware

### GoHome Automation
**@joshp123** · tags: `home` `nix` `grafana` · https://github.com/joshp123/gohome

Nix-native home automation with OpenClaw as the interface, plus beautiful Grafana dashboards.

---

### Roborock Vacuum
**@joshp123** · tags: `vacuum` `iot` `plugin` · https://github.com/joshp123/gohome/tree/main/plugins/roborock

Control your Roborock robot vacuum through natural conversation.

---

### CoPilot Subscription Proxy
**@jonahships_** · tags: `provider` `routing` `self-configuring`

> "Setup @openclaw by @steipete yesterday. All I have to say is, wow. First I was using my Claude Max sub and I used all of my limit quickly, so today I had my claw bot setup a proxy to route my CoPilot subscription as a API endpoint so now it runs on that."

**Pattern**: OpenClaw configured its own backend routing mid-conversation via Discord.

---

## Community Projects

### StarSwap Marketplace
**Community** · tags: `marketplace` `astronomy` `webapp` · https://star-swap.com/

Full astronomy gear marketplace. Built with/around the OpenClaw ecosystem.

---

## Notable Community Testimonials

**@therno** (most succinct):
> "It's running my company."

**@lycfyi**:
> "After years of AI hype, I thought nothing could faze me. Then I installed @openclaw. From nervous 'hi what can you do?' to full throttle - design, code review, taxes, PM, content pipelines... AI as teammate, not tool."

**@nathanclark_**:
> "A smart model with eyes and hands at a desk with keyboard and mouse. You message it like a coworker and it does everything a person could do with that Mac mini. That's what you have now."

**@nickvasiles**:
> "OpenClaw is a 24/7 assistant with access to its own computer. What if there were ten, or a hundred, or a thousand?? All running 24/7 in the cloud with access to your files, Gmail, calendar, everything about you... That's the future, and we're living it today."

**@danpeguine**:
> "Why @openclaw is nuts: your context and skills live on YOUR computer, not a walled garden. It's open source. Growing community building skills. 'Personal AI assistant' undersells it — it's a company assistant, family assistant, team tool. Proactive AF: cron jobs, reminders, background tasks. Memory is amazing, context persists 24/7."

**@markjaquith**:
> "I've been saying for like six months that even if LLMs suddenly stopped improving, we could spend *years* discovering new transformative uses. @openclaw feels like that kind of 'just had to glue all the parts together' leap forward."

**@davemorin**:
> "At this point I don't even know what to call @openclaw. It is something new. After a few weeks in with it, this is the first time I have felt like I am living in the future since the launch of ChatGPT."

---

## How to Submit Your Project

1. Post in `#self-promotion` on Discord or tweet @openclaw
2. Include: what it does, link to repo/demo, screenshot if you have one
3. Stand-out projects get featured on the official showcase page

---

## Related Topics
- [automation.md](automation.md) — Cron and heartbeat automation
- [development-workflows.md](development-workflows.md) — Dev workflows
- [home-automation.md](home-automation.md) — IoT and home automation
- [personal-finance.md](personal-finance.md) — Finance and business automation
- [../10-tips-and-tricks/community-wisdom.md](../10-tips-and-tricks/community-wisdom.md) — Community tips
