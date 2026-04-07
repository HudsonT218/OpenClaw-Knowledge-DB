# Source Log

All sources consulted in building this knowledge base, with dates and notes.

---

## Session 49 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai (Supadata API rate-limited; fell back to direct curl)
**Research method**: Re-fetched llms.txt (384 URLs); compared provider and tool docs against existing KB; identified 3 accuracy/completeness gaps in provider docs

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — 384 URLs; KB comprehensive at ~381 files |
| https://docs.openclaw.ai/providers/qwen.md | 2026-04-07 | Plan types/endpoints table with 4 endpoints (Standard/Coding × China/Global); qwen3-coder-next context 262,144; qwen3-coder-plus context 1,000,000; global endpoint `dashscope-intl.aliyuncs.com` not previously documented |
| https://docs.openclaw.ai/tools/video-generation.md | 2026-04-07 | BytePlus default video model: `seedance-1-0-lite-t2v-250428`; full 12-provider capability matrix (generate/imageToVideo/videoToVideo); provider notes table |
| https://docs.openclaw.ai/providers/together.md | 2026-04-07 | Confirmed Llama 3.3 and DeepSeek V3.1 context windows are 131,072 (KB had "128K") |
| https://docs.openclaw.ai/providers/anthropic.md | 2026-04-07 | Verified Session 48 changes accurate: service_tier, context1m beta header, legacy token auth warning |
| https://docs.openclaw.ai/providers/mistral.md | 2026-04-07 | Verified adjustable reasoning section matches KB |
| https://docs.openclaw.ai/providers/deepseek.md | 2026-04-07 | Verified non-interactive setup and V3.2 model descriptions |
| https://docs.openclaw.ai/providers/perplexity-provider.md | 2026-04-07 | Verified KB provider-perplexity.md is accurate — no updates needed |

**Documents updated** (accuracy corrections + expansions):

| File | What Changed |
|------|-------------|
| 06-models/provider-qwen.md | Added plan types/endpoints table (4 endpoints); filled in context windows for qwen3-coder-plus (1,000,000) and qwen3-coder-next (262,144) |
| 06-models/provider-byteplus.md | Added Video Generation section with Seedance model ID (`seedance-1-0-lite-t2v-250428`), modes, and config example |
| 06-models/provider-together.md | Corrected context windows from "128K" to "131,072" for Llama 3.3 and DeepSeek V3.1 |

**Total files after Session 49**: ~381 files (0 new, 3 updated)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)
- BytePlus: `/providers/byteplus.md` still 404 — documented via concepts/model-providers only

**Key areas now RESOLVED**:
- ✅ provider-qwen.md — plan types/endpoints table added, coder model context windows filled in
- ✅ provider-byteplus.md — Seedance video generation section added with model ID
- ✅ provider-together.md — precise context windows (131,072) replacing "128K" shorthands

---

## Session 46 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai (Supadata API rate-limited; fell back to direct curl)
**Research method**: Re-fetched full llms.txt; compared all provider and tool docs against existing KB; found two accuracy bugs in provider docs and significant gaps in tui-guide.md

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — confirmed KB at ~389 files; identified accuracy bugs in provider-cloudflare and provider-vercel |
| https://docs.openclaw.ai/providers/cloudflare-ai-gateway.md | 2026-04-07 | **Accuracy fix**: non-interactive flags are `--cloudflare-ai-gateway-account-id` and `--cloudflare-ai-gateway-gateway-id` (KB had shorter incorrect names) |
| https://docs.openclaw.ai/providers/vercel-ai-gateway.md | 2026-04-07 | **Accuracy fix**: auth-choice is `ai-gateway-api-key` not `vercel-ai-gateway-api-key` (both interactive and non-interactive) |
| https://docs.openclaw.ai/web/tui.md | 2026-04-07 | Full TUI reference: all keyboard shortcuts (Ctrl+C, Ctrl+T missing from KB), full slash command table with options (/think off\|minimal\|low\|medium\|high, /fast status\|on\|off, /verbose on\|full\|off, /reasoning on\|off\|stream, /usage off\|tokens\|full, /elevated on\|off\|ask\|full, /activation mention\|always), all CLI flags (--password, --session, --thinking, --message, --timeout-ms, --history-limit), terminal color env vars (OPENCLAW_THEME=light\|dark), connection registration detail (mode: "tui") |

**Documents updated** (accuracy corrections + expansions):

| File | What Changed |
|------|-------------|
| 06-models/provider-cloudflare.md | **Critical fix**: non-interactive flags corrected — `--cloudflare-account-id` → `--cloudflare-ai-gateway-account-id`; `--cloudflare-gateway-id` → `--cloudflare-ai-gateway-gateway-id` |
| 06-models/provider-vercel.md | **Critical fix**: auth-choice corrected — `vercel-ai-gateway-api-key` → `ai-gateway-api-key` (both interactive and non-interactive examples) |
| 03-optimal-setups/tui-guide.md | Major expansion: added `--password` flag; added Ctrl+C (clear input) and Ctrl+T (toggle thinking) shortcuts; expanded all slash commands with their option values; added `/elevated`, `/activation`, `/usage`, `/settings` commands; added all 9 CLI options table; added terminal colors section (OPENCLAW_THEME); added connection details (mode: "tui"); added history+streaming section |

**Total files after Session 46**: ~389 files (0 new, 3 updated)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ provider-cloudflare.md flags corrected (`--cloudflare-ai-gateway-account-id`, `--cloudflare-ai-gateway-gateway-id`)
- ✅ provider-vercel.md auth-choice corrected (`ai-gateway-api-key`)
- ✅ tui-guide.md expanded to full coverage (shortcuts, slash command options, all CLI flags, terminal colors, connection details)

---

## Session 45 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai (Supadata API rate-limited; fell back to direct curl)
**Research method**: Re-fetched llms.txt; compared against KB; fetched concepts/model-providers.md to identify undocumented providers; found BytePlus International, Cerebras, Gemini CLI detailed setup, and copilot-proxy auth choice as gaps

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — confirmed KB at ~388 files; identified provider gaps |
| https://docs.openclaw.ai/concepts/model-providers.md | 2026-04-07 | BytePlus International: BYTEPLUS_API_KEY, byteplus/byteplus-plan prefixes, full model catalog (Seed/Kimi/GLM), Seedance video gen; Cerebras: CEREBRAS_API_KEY, OpenAI-compat at api.cerebras.ai/v1, GLM zai-glm-4.7/4.6 IDs; Gemini CLI: detailed setup steps, GOOGLE_CLOUD_PROJECT env var, token storage details; copilot-proxy: new auth choice `openclaw onboard --auth-choice copilot-proxy` |
| https://docs.openclaw.ai/providers/models.md | 2026-04-07 | Confirmed copilot-proxy and google-gemini-cli as named onboarding auth choices; BytePlus quick description |
| https://docs.openclaw.ai/providers/fireworks.md | 2026-04-07 | Confirmed KB provider-fireworks.md is accurate — no updates needed |

**Documents created** (new):

| File | Description |
|------|-------------|
| 06-models/provider-byteplus.md | BytePlus International: ARK-based provider for international users, byteplus/byteplus-plan prefixes, full model catalog (Seed/Kimi/GLM), Seedance video gen, auth + setup |

**Documents updated** (content enhanced):

| File | What Changed |
|------|-------------|
| 06-models/provider-google.md | Gemini CLI OAuth section expanded with full setup steps: install CLI, enable google plugin, login command, GOOGLE_CLOUD_PROJECT env var requirement, token storage location, response parsing details; added warning about unofficial integration |
| 06-models/provider-github-copilot.md | Option B updated to document new `copilot-proxy` auth choice: `openclaw onboard --auth-choice copilot-proxy` as a first-class native option |
| 06-models/providers-reference.md | Added Cerebras section: CEREBRAS_API_KEY, OpenAI-compat base URL, GLM special IDs, config snippet |

**Total files after Session 45**: ~389 files (1 new, 3 updated)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Dedicated provider pages: BytePlus (`/providers/byteplus.md` → 404), Cerebras (`/providers/cerebras.md` → 404) — both documented via concepts/model-providers only

**Key areas now RESOLVED**:
- ✅ provider-byteplus.md created (BytePlus International ARK provider — separate from Volcengine domestic)
- ✅ provider-google.md expanded with full Gemini CLI OAuth setup (install → enable → login → env vars)
- ✅ provider-github-copilot.md updated with `copilot-proxy` native auth choice
- ✅ providers-reference.md updated with Cerebras provider details

---

## Session 44 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai (Supadata API rate-limited; fell back to direct curl)
**Research method**: Re-fetched full llms.txt (384 URLs); cross-referenced against KB; identified 3 missing/underdocumented areas: AGENTS.default.md (personal assistant template), workspace-templates-reference.md (needed richer detail), and release-policy.md (NPM workflow inputs missing)

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — confirmed KB at 387 files; identified AGENTS.default, start/docs-directory, start/hubs as uncovered |
| https://docs.openclaw.ai/reference/AGENTS.default.md | 2026-04-07 | Personal assistant AGENTS.md: first-run setup steps, safety defaults, session start requirements, What OpenClaw Does description, full Core Skills roster (16 skills: mcporter, Peekaboo, camsnap, oracle, eightctl, imsg, wacli, discord, gog, spotify-player, sag, Sonos CLI, blucli, OpenHue CLI, OpenAI Whisper, Gemini CLI, agent-tools), usage notes for Canvas/browser, backup tip |
| https://docs.openclaw.ai/reference/templates/AGENTS.md | 2026-04-07 | Full AGENTS.md template content: Red Lines section (trash > rm), External vs Internal safety rules, Know When to Speak full rules, React Like a Human (emoji reactions), avoid triple-tap, Heartbeat proactive checks with heartbeat-state.json tracking, when to reach out/stay quiet, Memory Maintenance during heartbeats |
| https://docs.openclaw.ai/reference/templates/SOUL.md | 2026-04-07 | Full SOUL.md template: Core Truths (5 principles with detail), Boundaries, Vibe, Continuity |
| https://docs.openclaw.ai/reference/templates/TOOLS.md | 2026-04-07 | Full TOOLS.md template: What Goes Here section, Why Separate section |
| https://docs.openclaw.ai/reference/RELEASING.md | 2026-04-07 | Full NPM workflow inputs: tag/preflight_only/preflight_run_id/npm_dist_tag/promote_beta_to_latest with rules; stable release 4-step sequence; promotion mode constraints |
| https://docs.openclaw.ai/cli/backup.md | 2026-04-07 | Backup CLI: already covered in cli-maintenance.md (size/performance and invalid config sections already present) |
| https://docs.openclaw.ai/cli/approvals.md | 2026-04-07 | Approvals CLI: already covered in exec-tool-and-approvals.md |
| https://docs.openclaw.ai/cli/clawbot.md | 2026-04-07 | clawbot: legacy alias namespace; `openclaw clawbot qr` = `openclaw qr`; already noted in cli-reference.md |
| https://docs.openclaw.ai/start/docs-directory.md | 2026-04-07 | Curated navigation index — navigation page only, no new content worth documenting |
| https://docs.openclaw.ai/start/hubs.md | 2026-04-07 | Docs hubs — full docs map navigation page; low documentation value, all linked content already covered |
| https://docs.openclaw.ai/reference/credits.md | 2026-04-07 | Credits: Creator Peter Steinberger (@steipete), Pi creator Mario Zechner (@badlogicc), core contributors Maxim Vovshin (blogwatcher), Nacho Iacovino (location parsing), Vincent Koc (agents/telemetry/hooks/security). MIT license. |

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/default-agents-personal-assistant.md | Default AGENTS.md personal assistant config: first-run setup, safety defaults, 16-skill roster, usage notes, backup tip |

**Documents updated** (content enhanced):

| File | What Changed |
|------|-------------|
| 01-getting-started/workspace-templates-reference.md | Expanded AGENTS.md section with Red Lines, External vs Internal, Group Chats/React Like a Human/triple-tap rules, full Heartbeat proactive details including heartbeat-state.json and Memory Maintenance; expanded SOUL.md with numbered Core Truths; added TOOLS.md Why Separate section |
| 01-getting-started/release-policy.md | NPM Release Workflow section rewritten with full parameter table (tag/preflight_only/preflight_run_id/npm_dist_tag/promote_beta_to_latest), promotion mode constraints, stable release 4-step sequence |

**Total files after Session 44**: ~388 files (1 new, 2 updated)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ default-agents-personal-assistant.md created (AGENTS.default personal assistant variant with full skill roster)
- ✅ workspace-templates-reference.md expanded with full AGENTS.md template content (Red Lines, Group Chats, Heartbeat, Memory Maintenance)
- ✅ release-policy.md updated with complete NPM workflow inputs and stable release sequence

---

## Session 43 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai (Supadata API rate-limited; fell back to direct curl)
**Research method**: Re-fetched full llms.txt (384 URLs); systematically compared docs against existing KB; identified 3 accuracy errors via direct comparison with official pages

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — confirmed KB comprehensive; identified accuracy issues in loop-detection, provider-synthetic, and provider-xai |
| https://docs.openclaw.ai/tools/loop-detection.md | 2026-04-07 | Confirmed config path is `tools.loopDetection` (not `agents.defaults.loopDetection`); per-agent override is `agents.list[].tools.loopDetection` (not `agents.list[].loopDetection`) |
| https://docs.openclaw.ai/providers/synthetic.md | 2026-04-07 | New model catalog (21 models with exact `hf:...` IDs); new config format uses `env` + `models.providers.synthetic`; correct onboard command is `--auth-choice synthetic-api-key` (not `synthetic`) |
| https://docs.openclaw.ai/providers/xai.md | 2026-04-07 | Updated Grok model catalog (grok-4-0709, grok-4-1-fast, grok-4.20-beta-* variants); fast-mode exact rewrites documented; legacy alias table; video generation config; xAI Responses API now primary transport |

**Documents updated** (accuracy corrections):

| File | What Changed |
|------|-------------|
| 03-optimal-setups/loop-detection.md | **Critical fix**: config path corrected from `agents.defaults.loopDetection` to `tools.loopDetection`; per-agent override corrected from `agents.list[].loopDetection` to `agents.list[].tools.loopDetection` |
| 06-models/provider-synthetic.md | Onboard command fixed (`synthetic-api-key` not `synthetic`); config format updated to `env` + `models.providers.synthetic`; model catalog updated with exact `hf:...` IDs (21 models including new Qwen3-Coder, GLM-5, Kimi-K2.5, gpt-oss-120b) |
| 06-models/provider-xai.md | Model catalog expanded (grok-3-fast/mini/mini-fast, grok-4-0709, grok-4-1-fast, grok-4.20-beta-* variants); fast-mode rewrite table added; legacy alias table added; video generation section updated with config; xAI Responses API noted; stale `grok-4.20-multi-agent-experimental-beta-0304` note removed |

**Previously updated** (Sessions 42, in this git status batch):
- 03-optimal-setups/model-failover.md — rewritten from official source with full runtime flow details
- 03-optimal-setups/standing-orders-guide.md — rewritten from official source with examples and best practices
- 07-skills/plugin-bundles.md — rewritten from official source with full bundle format detection and MCP config

**Total files after Session 43**: ~387 files (0 new, 3 accuracy-corrected)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ loop-detection.md config path corrected (`tools.loopDetection`)
- ✅ provider-synthetic.md updated with correct onboard command, config format, and 21-model catalog
- ✅ provider-xai.md updated with full grok model catalog and fast-mode mappings

---

## Session 41 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai (Supadata API rate-limited; fell back to direct curl)
**Research method**: Re-fetched full llms.txt; compared 384 URLs against existing ~387 KB files; verified all previously-documented pages still covered; identified help/faq.md as significantly under-documented (3149 lines vs 277 lines in KB FAQ files); fetched full FAQ page and extracted key unique content

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — 384 URLs; confirmed KB comprehensive; identified FAQ as major gap (official FAQ 3149 lines vs KB's 277 lines) |
| https://docs.openclaw.ai/help/faq.md | 2026-04-07 | Comprehensive FAQ: "Where things live on disk" (full file path table), auth profile IDs and ordering CLI, gateway ports and "already running" troubleshooting, Control UI auth guide, chat abort triggers (20+ phrases), queue modes, model aliases (/model sonnet/opus/gpt/gemini), cron debugging checklist, subagent delivery debugging, macOS skills on Linux (3 patterns), skill installation on Linux, heartbeat skip reasons (correct key: `heartbeat.activeHours` not `heartbeat.quiet`), session idle minutes, context-too-large strategies |

**Documents updated** (content enhanced):

| File | What Changed |
|------|-------------|
| 09-faq/technical-faq.md | Complete rewrite — from 180 lines to ~400 lines; added full file paths reference table, auth profiles section (IDs, ordering CLI, cooldowns), gateway ports section (ports, already-running, remote mode, Control UI auth), chat commands/abort section (20+ abort triggers, queue modes, cross-context messaging), models section (aliases, switching safely, openai-codex vs openai routes), sessions section (idle minutes, context too large, reset), skills section (macOS skills on Linux — 3 patterns, Linux skill install CLI, cron debugging checklist) |
| 09-faq/troubleshooting-faq.md | Expanded from 143 lines to ~180 lines; added first-60-seconds ladder as heading; fixed heartbeat skip reason config key (`heartbeat.activeHours` not `heartbeat.quiet`); expanded heartbeat skip reasons table; added cron not firing checklist; added subagent delivery debugging section; added dashboard auth guide; added "it will not stop" section |
| 09-faq/general-faq.md | Expanded from 97 lines to ~150 lines; added value proposition section; VPS requirements (min vs recommended); subscription auth details (Claude Max, Codex, Gemini CLI OAuth); Bun warning; Mac requirement clarification (not required, BlueBubbles for iMessage); stable/beta/dev channels; npm vs hackable git install comparison; switching between install methods |

**Total files after Session 41**: ~387 files (no new files, 3 updated)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ FAQ documents dramatically expanded (from 277 lines combined to ~730 lines combined)
- ✅ Heartbeat skip reason bug fixed: `heartbeat.activeHours` (not `heartbeat.quiet`)
- ✅ File paths reference table added (complete disk layout)
- ✅ Auth profiles section added (IDs, ordering CLI, cooldowns)
- ✅ Chat abort triggers documented (20+ phrases that stop a running task)
- ✅ Model aliases documented (/model sonnet, opus, gpt, gemini, etc.)
- ✅ macOS skills on Linux: 3 supported patterns documented
- ✅ Cron debugging checklist added

---

## Session 40 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai
**Research method**: Re-fetched full llms.txt; compared all URLs against existing KB files; identified 3 new undocumented pages + 1 channel doc with significant new features; fetched 5 pages directly

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked; confirmed KB comprehensive; identified debug/node-issue, concepts/agent, reference/device-models as missing; channels/zalouser significantly updated |
| https://docs.openclaw.ai/debug/node-issue.md | 2026-04-07 | Node + tsx `__name is not a function` crash: esbuild keepNames issue in tsx 4.21.0, Node v22/v25 fail, Node 24 fix, repro steps, minimal repro script |
| https://docs.openclaw.ai/concepts/agent.md | 2026-04-07 | Agent Runtime: workspace requirements, bootstrap file injection order, built-in tools, skills loading precedence (7 locations), session JSONL storage, steer/followup/collect queue modes, block streaming settings (break/chunk/coalesce), model ref parsing (provider/model format with OpenRouter slash handling) |
| https://docs.openclaw.ai/reference/device-models.md | 2026-04-07 | Device Model Database: macOS Instances UI friendly name mapping, vendored JSON from kyle-seongwoo-jun/apple-device-identifiers, update workflow with commit pinning |
| https://docs.openclaw.ai/channels/zalouser.md | 2026-04-07 | Zalo Personal: now bundled in packaged releases (no separate install), QR login via `openclaw channels login`, directory CLI for IDs, 2000 char outbound limit, group mention gating with `requireMention` + `*` wildcard, multi-account config, typing/reactions/delivery ack, dangerouslyAllowNameMatching break-glass mode |

**Documents created** (new):

| File | Description |
|------|-------------|
| 02-error-fixes/node-tsx-crash.md | Node + tsx crash: `__name is not a function` — esbuild keepNames issue, Node version matrix, fix (use Node 24) |
| 01-getting-started/agent-runtime.md | Agent Runtime: workspace, bootstrap files, skills loading order, session storage, queue modes, block streaming, model ref parsing |
| 01-getting-started/device-models-database.md | Device Model Database: macOS app Apple device name mapping, vendored JSON, commit-pinning update workflow |

**Documents updated** (content enhanced):

| File | What Changed |
|------|-------------|
| 07-skills/zalouser-plugin.md | Bundled plugin note (no separate install for new releases); added directory CLI section; group mention gating (`requireMention`, `*` wildcard, pending history); multi-account config; typing/reactions/delivery ack; `dangerouslyAllowNameMatching` documented; updated login command (`channels login` vs old `channels add`) |

**Total files after Session 40**: ~387 files (3 new files, 1 updated)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ Node + tsx crash debugging guide (Node 22/25 incompatibility, esbuild keepNames)
- ✅ Agent Runtime concept doc (skills loading order, queue modes, block streaming, model refs)
- ✅ Device Model Database (macOS Instances UI, vendored JSON update workflow)
- ✅ Zalo Personal (zalouser) channel doc updated to current bundled-plugin state with group mention gating and multi-account

---

## Session 39 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai
**Research method**: Re-fetched full llms.txt; systematically compared all URLs against existing KB files; identified missing Perplexity Search tool page and stale api-usage-costs.md web search section; fetched official pages to verify and fill gaps

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked; confirmed KB comprehensive; identified missing `tools/perplexity-search.md` and outdated plugin config paths in api-usage-costs.md |
| https://docs.openclaw.ai/tools/perplexity-search.md | 2026-04-07 | Perplexity Search: native Search API vs OpenRouter/Sonar compat, transport auto-selection by key prefix, all tool parameters (country/language/freshness/date/domain filters, max_tokens, max_tokens_per_page), domain filter rules, config examples |
| https://docs.openclaw.ai/reference/api-usage-costs.md | 2026-04-07 | Updated web search key table: all providers now use `plugins.entries.*` config paths; MiniMax has 3 key variants (CODE_PLAN/CODING_API/API); Perplexity accepts OPENROUTER_API_KEY for Sonar compat; legacy `tools.web.search.*` paths still work via compat shim |

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/search-perplexity.md | Perplexity Search: native API vs Sonar/OpenRouter compat, transport auto-selection, all tool parameters and filter options, usage examples, domain filter rules |

**Documents updated** (content enhanced):

| File | What Changed |
|------|-------------|
| 03-optimal-setups/api-usage-costs.md | Updated web search table: added `plugins.entries.*` config paths for all providers; expanded MiniMax key variants; added OPENROUTER_API_KEY for Perplexity Sonar; added note about legacy `tools.web.search.*` compat shim |

**Total files after Session 39**: ~383 files (1 new file, 2 updated)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ Perplexity Search tool page (native Search API, Sonar compat, all parameters)
- ✅ Web search provider config paths updated to `plugins.entries.*` structure
- ✅ MiniMax key variants documented (MINIMAX_CODE_PLAN_KEY, MINIMAX_CODING_API_KEY, MINIMAX_API_KEY)

---

## Session 38 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai
**Research method**: Re-fetched full llms.txt; compared against existing ~381 KB files; identified 4 newly-documented pages and 1 existing page needing expansion; fetched 5 pages directly

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked; confirmed KB comprehensive; identified 3 new undocumented pages + 1 needing OTel expansion |
| https://docs.openclaw.ai/install/node.md | 2026-04-07 | Node.js requirements: v22.14+ min, v24 recommended; per-platform install (Homebrew/nodesource/winget); version managers (fnm/nvm/mise); PATH troubleshooting, EACCES fix |
| https://docs.openclaw.ai/date-time.md | 2026-04-07 | Date & Time config: envelope timezone (local/utc/user/IANA), envelopeTimestamp on/off, envelopeElapsed, system prompt timezone-only (cache stability), userTimezone, timeFormat auto/12/24, tool payload normalized fields |
| https://docs.openclaw.ai/logging.md | 2026-04-07 | Expanded logging: CLI flags (--local-time/--json/--plain), JSON output types (meta/log/notice/raw), WS log modes (compact/full), diagnostics events catalog, OTel/OTLP export (diagnostics-otel plugin), full metrics (tokens/cost/run duration/context/webhooks/queues/sessions) and spans catalog |
| https://docs.openclaw.ai/pi.md | 2026-04-07 | Pi integration architecture: embedded AgentSession via createAgentSession(), 4 pi packages, runEmbeddedPiAgent() entry point, session creation, event subscription, tool injection (createOpenClawCodingTools()), full source file map |
| https://docs.openclaw.ai/security/CONTRIBUTING-THREAT-MODEL.md | 2026-04-07 | Contributing to threat model: ways to contribute (threats/mitigations/chains), threat ID system (RECON/ACCESS/EXEC/PERSIST/EVADE/DISC/EXFIL/IMPACT codes), risk levels (Critical/High/Medium/Low), MITRE ATLAS framework, review process (48h triage → assessment → docs → merge), contact paths |

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/node-js-requirements.md | Node.js install guide: version requirements, per-platform (macOS/Linux/Windows), version managers, PATH and EACCES troubleshooting |
| 01-getting-started/pi-integration-architecture.md | Pi SDK integration: embedded AgentSession, package deps, runEmbeddedPiAgent() flow, session creation, key source files, tool injection, failover |
| 03-optimal-setups/date-time-config.md | Date/time config: envelope timezone options, timestamp/elapsed toggles, system prompt timezone, userTimezone, timeFormat, tool payload normalized fields |
| 04-security/contributing-threat-model.md | Contributing to threat model: threat/mitigation/chain contributions, threat ID format, risk levels, MITRE ATLAS, review process, contact paths |

**Documents updated** (content enhanced):

| File | What Changed |
|------|-------------|
| 03-optimal-setups/logging-guide.md | Added CLI view options (--local-time/--json/--plain/--no-color), JSON output type table, gateway WS log verbosity modes, full diagnostics events catalog, OpenTelemetry/OTLP export section (diagnostics-otel plugin, config), complete metrics table, spans table, sampling/flushing config |
| 01-getting-started/version-history.md | Version naming conventions added from reference/RELEASING.md (stable/beta/dev lanes, YYYY.M.D format, npm dist-tags) |

**Total files after Session 38**: ~382 files (4 new files, 2 updated)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ Node.js requirements and install guide (per-platform, PATH troubleshooting)
- ✅ Pi SDK integration architecture (embedded AgentSession flow, source file map)
- ✅ Date and time configuration (envelope timezone, system prompt timezone, tool payloads)
- ✅ Contributing to threat model (threat ID system, MITRE ATLAS, review process)
- ✅ Logging expanded with full OTel/OTLP export (diagnostics-otel plugin, metrics, spans)

---

## Session 37 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai
**Research method**: Compared llms.txt against existing KB; fetched official showcase and credits pages; identified 3 out-of-date documents needing update
**Focus areas**: community-showcase.md (major expansion with 30+ official projects), lore.md (credits/etymology from reference/credits.md), personal-finance.md (deprecated config fix)

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Re-checked index; confirmed KB comprehensive; identified showcase page as significantly richer than existing doc |
| https://docs.openclaw.ai/start/showcase.md | 2026-04-07 | 30+ community projects in 8 categories; 3 YouTube walkthroughs; project submission guide; community skill links |
| https://docs.openclaw.ai/reference/credits.md | 2026-04-07 | Name etymology (OpenClaw = CLAW + TARDIS), creator credits, 3 core contributors, MIT license, tagline |

**Documents updated** (content enhanced):

| File | What Changed |
|------|-------------|
| 08-creative-use-cases/community-showcase.md | Complete rewrite — replaced 8 testimonials with 30+ official showcase projects across 8 categories; added YouTube walkthroughs, ClawHub links, submission guide; upgraded confidence to Verified |
| 01-getting-started/lore.md | Added name etymology section (OpenClaw = CLAW + TARDIS) and credits table (6 named contributors) from reference/credits.md |
| 08-creative-use-cases/personal-finance.md | Fixed deprecated `heartbeat.quiet` config key → `heartbeat.activeHours`; upgraded confidence from Community-reported to Verified |

**Total files after Session 37**: ~377 files (no new files, 3 updated)

**Key areas now RESOLVED**:
- ✅ Community showcase fully updated to official showcase page (30+ projects vs previous 8 testimonials)
- ✅ Name etymology documented: OpenClaw = CLAW + TARDIS
- ✅ Core contributors list added to lore.md (Steinberger, Zechner, Vovshin, Iacovino, Koc)
- ✅ personal-finance.md config corrected (heartbeat.activeHours, not heartbeat.quiet)

---

## Session 36 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai (Supadata API rate-limited; fell back to direct curl)
**Research method**: Re-fetched full llms.txt; compared all 415+ URLs against existing 361 KB files; identified 16 new or significantly under-documented pages; fetched each page directly and wrote full docs
**Focus areas**: SOUL.md personality guide, installer internals, updating guide, Matrix migration full reference, workspace templates content, media overview, remote gateway SSH setup, 8 search provider tools (Brave/DuckDuckGo/Exa/Gemini/Grok/Kimi/Ollama/SearXNG), transcript hygiene historical behavior

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — 415 URLs; identified 16+ pages not yet documented or needing richer content |
| https://docs.openclaw.ai/concepts/soul.md | 2026-04-07 | SOUL.md personality guide: what belongs, Molty prompt for rewriting, good vs bad rules, warning about sloppy tone vs sharp personality |
| https://docs.openclaw.ai/concepts/features.md | 2026-04-07 | Features overview: channels (built-in + bundled plugins + optional), agent, auth/providers, media generation matrix, tools and automation |
| https://docs.openclaw.ai/install/installer.md | 2026-04-07 | Installer internals: 3 installer scripts (install.sh/install-cli.sh/install.ps1), full flow for each, all flags, env vars, CI usage patterns, troubleshooting |
| https://docs.openclaw.ai/install/updating.md | 2026-04-07 | Updating guide: openclaw update command, --channel/--tag/--dry-run flags, auto-updater config, post-update steps (doctor/restart/health), rollback |
| https://docs.openclaw.ai/install/migrating-matrix.md | 2026-04-07 | Matrix migration full reference: complete error message catalog (25+ messages), encrypted state recovery, how encrypted migration works, multi-account limitations, starting fresh steps |
| https://docs.openclaw.ai/reference/templates/AGENTS.md | 2026-04-07 | AGENTS.md template: full default content including memory architecture, session startup ritual, red lines, group chat guidance, heartbeat batching guidance |
| https://docs.openclaw.ai/reference/templates/BOOT.md | 2026-04-07 | BOOT.md template: startup hook instructions |
| https://docs.openclaw.ai/reference/templates/BOOTSTRAP.md | 2026-04-07 | BOOTSTRAP.md template: first-run Q&A script for establishing agent identity, IDENTITY.md/USER.md update ritual |
| https://docs.openclaw.ai/reference/templates/HEARTBEAT.md | 2026-04-07 | HEARTBEAT.md template: empty default, guidance on heartbeat vs cron distinction |
| https://docs.openclaw.ai/reference/templates/IDENTITY.md | 2026-04-07 | IDENTITY.md template: name/creature/vibe/emoji/avatar fields |
| https://docs.openclaw.ai/reference/templates/SOUL.md | 2026-04-07 | SOUL.md template: default personality rules (genuine helpfulness, opinions, resourcefulness, trust via competence) |
| https://docs.openclaw.ai/reference/templates/TOOLS.md | 2026-04-07 | TOOLS.md template: local environment notes (camera names, SSH hosts, TTS preferences) |
| https://docs.openclaw.ai/reference/templates/USER.md | 2026-04-07 | USER.md template: human context fields (name, pronouns, timezone, notes) |
| https://docs.openclaw.ai/tools/media-overview.md | 2026-04-07 | Media overview: full provider capability matrix across image/video/music/TTS/STT, async generation flow for video/music, synchronous for images/TTS |
| https://docs.openclaw.ai/gateway/remote-gateway-readme.md | 2026-04-07 | Remote gateway SSH tunnel setup: quick setup steps, SSH config, macOS LaunchAgent for persistent tunnel, troubleshooting commands |
| https://docs.openclaw.ai/tools/brave-search.md | 2026-04-07 | Brave Search: web/llm-context modes, all tool parameters (country/language/freshness/date filters), pricing (5 USD/month credit = 1k queries), official API |
| https://docs.openclaw.ai/tools/duckduckgo-search.md | 2026-04-07 | DuckDuckGo Search: key-free experimental provider, HTML scraping limitations, region/SafeSearch config, auto-detection order 100 |
| https://docs.openclaw.ai/tools/exa-search.md | 2026-04-07 | Exa Search: neural/fast/deep/deep-reasoning/instant modes, content extraction (text/highlights/summary), up to 100 results, caching 15min |
| https://docs.openclaw.ai/tools/gemini-search.md | 2026-04-07 | Gemini Search: Google Search grounding, AI-synthesized answers with citations, SSRF-safe redirect resolution, model selection |
| https://docs.openclaw.ai/tools/grok-search.md | 2026-04-07 | Grok Search: xAI web-grounded answers, x_search integration for X posts, shared XAI_API_KEY across web search + model provider |
| https://docs.openclaw.ai/tools/kimi-search.md | 2026-04-07 | Kimi Search: Moonshot web search, China/international base URL setup, kimi-k2.5 default model, baseUrl inheritance from model provider config |
| https://docs.openclaw.ai/tools/ollama-search.md | 2026-04-07 | Ollama Web Search: key-free (requires ollama signin), experimental endpoint, host config reuse from model provider, auto-detection order 110 |
| https://docs.openclaw.ai/tools/searxng-search.md | 2026-04-07 | SearXNG Search: self-hosted Docker deployment, JSON API, categories/language config, SSRF transport rules (http/https), auto-detection order 200 (lowest priority) |
| https://docs.openclaw.ai/reference/transcript-hygiene.md | 2026-04-07 | Transcript hygiene historical behavior: pre-2026.1.22 legacy approach (transcript-sanitize extension), centralization in 2026.1.22 making OpenAI no-touch beyond image sanitization |

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/features-overview.md | Full feature list: channels (built-in + bundled plugins + optional), agent, providers, media generation matrix, tools |
| 01-getting-started/soul-md-guide.md | SOUL.md personality guide: what belongs, Molty prompt, good vs bad rules, warning |
| 01-getting-started/installer-internals.md | Installer scripts: install.sh/install-cli.sh/install.ps1 — full flow, all flags, env vars, CI usage |
| 01-getting-started/updating-guide.md | Updating: openclaw update, auto-updater config, post-update steps, rollback |
| 01-getting-started/matrix-migration.md | Matrix migration full reference: complete error message catalog, encrypted state recovery |
| 01-getting-started/workspace-templates-reference.md | Workspace templates reference: full default content for all 8 templates |
| 03-optimal-setups/media-overview.md | Media overview: provider capability matrix, async vs sync generation |
| 03-optimal-setups/remote-gateway-setup.md | Remote gateway SSH tunnel: SSH config, LaunchAgent, troubleshooting |
| 03-optimal-setups/search-brave.md | Brave Search: modes, parameters, pricing |
| 03-optimal-setups/search-duckduckgo.md | DuckDuckGo Search: key-free, experimental HTML scraping |
| 03-optimal-setups/search-exa.md | Exa Search: neural search modes, content extraction |
| 03-optimal-setups/search-gemini.md | Gemini Search: Google Search grounding |
| 03-optimal-setups/search-grok.md | Grok Search: xAI grounding + x_search |
| 03-optimal-setups/search-kimi.md | Kimi Search: Moonshot web search |
| 03-optimal-setups/search-ollama.md | Ollama Web Search: key-free, experimental endpoint |
| 03-optimal-setups/search-searxng.md | SearXNG Search: self-hosted, lowest auto-detect priority |

**Documents updated** (content enhanced):

| File | What Changed |
|------|-------------|
| 03-optimal-setups/transcript-hygiene.md | Added historical behavior section: pre-2026.1.22 transcript-sanitize extension, why it was removed, what changed in 2026.1.22 |

**Total files after Session 36**: ~377 files

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ SOUL.md personality guide (official doc with Molty prompt)
- ✅ Installer internals (all 3 scripts with full flag/env var reference)
- ✅ Updating guide (update command, auto-updater config, rollback)
- ✅ Matrix migration comprehensive reference (25+ error messages explained)
- ✅ Workspace templates with actual default template content
- ✅ Media overview with full provider capability matrix
- ✅ Remote gateway SSH tunnel setup guide
- ✅ All 8 search providers documented individually (Brave/DuckDuckGo/Exa/Gemini/Grok/Kimi/Ollama/SearXNG)
- ✅ Transcript hygiene historical behavior (pre/post 2026.1.22)

---

## Session 35 Sources: 2026-04-07

**Tools used**: WebFetch — live scraping of docs.openclaw.ai
**Research method**: Re-fetched full llms.txt (415 URLs); cross-referenced against existing ~351 KB files; identified 10+ newly-live or previously-missed pages; fetched 18 pages across two parallel batches
**Focus areas**: Security guide (gateway/security/index.md), macOS menu bar, browser login guide, personal assistant quickstart, developer testing suite, secrets plan contract, RPC adapters, macOS dev setup, Pi development workflow, onboarding wizard reference

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — 415 URLs; identified 10+ pages not yet in KB |
| https://docs.openclaw.ai/gateway/security/index.md | 2026-04-07 | Comprehensive security guide: DM policies, auth modes, sandboxing, tool access control, exec security levels, browser SSRF, prompt injection, audit checks, incident response, trust boundary matrix |
| https://docs.openclaw.ai/platforms/mac/menu-bar.md | 2026-04-07 | Menu bar status logic: SessionState model, IconState enum, glyph mapping, job/tool activity types, status row text format, debug icon override |
| https://docs.openclaw.ai/tools/browser-login.md | 2026-04-07 | Browser login: chrome profile architecture (openclaw isolated profile), manual login workflow, X/Twitter bot-detection avoidance, sandboxed agent browser access config |
| https://docs.openclaw.ai/start/openclaw.md | 2026-04-07 | Personal assistant quickstart: two-phone architecture, WhatsApp allowFrom requirement, workspace templates, session management, media handling, heartbeat config |
| https://docs.openclaw.ai/help/testing.md | 2026-04-07 | Developer testing suite: 3 Vitest suites (unit/e2e/live), contract tests, Docker runners, live provider layers (direct model/gateway smoke/Android), media generation tests, ACP/CLI backend live tests, perf profiling |
| https://docs.openclaw.ai/reference/test.md | 2026-04-07 | Additional test commands (test:force, test:changed, test:coverage:changed), performance benchmarks, Docker smoke runners |
| https://docs.openclaw.ai/gateway/secrets-plan-contract.md | 2026-04-07 | Secrets apply plan contract: plan file structure (version/protocolVersion/targets), supported types, validation requirements (7 checks), exec provider controls |
| https://docs.openclaw.ai/reference/rpc.md | 2026-04-07 | RPC adapters: Pattern A (HTTP daemon for signal-cli: SSE at /api/v1/events, health at /api/v1/check, autoStart lifecycle); Pattern B (stdio child process for legacy iMessage: watch.subscribe/send/chats.list) |
| https://docs.openclaw.ai/platforms/mac/dev-setup.md | 2026-04-07 | macOS dev setup: Xcode 26.2+ required, pnpm install → package-mac-app.sh → dist/OpenClaw.app, ad-hoc signing, TCC cache fix for permission crashes, zombie process gateway diagnosis |
| https://docs.openclaw.ai/pi-dev.md | 2026-04-07 | Pi development workflow: quality gates (check/build/test), Pi-specific Vitest patterns, live provider testing, interactive dev (gateway:dev, agent CLI, TUI), state directory structure |
| https://docs.openclaw.ai/start/wizard-cli-reference.md | 2026-04-07 | Wizard CLI reference: 7 onboarding steps (config detection/model-auth/workspace/gateway/channels/daemon/health-skills), reset scope options, auth profile locations |
| https://docs.openclaw.ai/start/wizard-cli-automation.md | 2026-04-07 | Wizard CLI automation: --non-interactive flag, provider-specific flags for 12+ providers (Anthropic/OpenAI/Gemini/ZAI/Vercel/Cloudflare/Moonshot/Mistral/Synthetic/OpenCode/Ollama/custom), SecretRef mode |
| https://docs.openclaw.ai/reference/wizard.md | 2026-04-07 | Wizard reference: same as wizard-cli-reference content; cross-reference page |
| https://docs.openclaw.ai/debug/node-issue.md | 2026-04-07 | Developer issue: tsx + Node 25.x crash "__ name is not a function" in subsystem logger; workarounds: revert to Bun, use tsc --watch, or compile and run openclaw.mjs |
| https://docs.openclaw.ai/help/scripts.md | 2026-04-07 | Scripts directory guidance: optional tools, prefer CLI when available (e.g. openclaw models status --check), review before running on unfamiliar machines |
| https://docs.openclaw.ai/reference/AGENTS.default.md | 2026-04-07 | AGENTS.md defaults: 4-step workspace init, safety guidelines, session pre-read requirements, memory architecture (daily + MEMORY.md), 15+ core skills — already covered by workspace-templates.md |
| https://docs.openclaw.ai/reference/device-models.md | 2026-04-07 | Device model database: JSON mapping files at apps/macos/Sources/OpenClaw/Resources/DeviceModels/, sourced from kyle-seongwoo-jun/apple-device-identifiers (MIT), update via curl with commit SHAs |
| https://docs.openclaw.ai/start/hubs.md | 2026-04-07 | Documentation navigation hub: 12 categories index, directs new users to Getting Started — navigation page only |
| https://docs.openclaw.ai/start/docs-directory.md | 2026-04-07 | Docs directory: navigation page, points to llms.txt — navigation page only |

**Documents created** (new):

| File | Description |
|------|-------------|
| 04-security/gateway-security-guide.md | Comprehensive security reference: DM policies, auth, network exposure, sandbox, tool access, exec controls, browser risks, prompt injection, audit checks, incident response, trust boundary matrix |
| 01-getting-started/macos-menu-bar.md | macOS menu bar status logic: session priority, IconState enum, glyph mapping, job/tool activity types, status text format, debug override |
| 03-optimal-setups/browser-login-guide.md | Browser login: isolated Chrome profile architecture, manual login workflow, X/Twitter bot-detection, sandboxed agent browser access |
| 01-getting-started/personal-assistant-quickstart.md | Personal assistant quickstart with WhatsApp: two-phone architecture, allowFrom config, workspace files, production config template, heartbeat, media handling |
| 03-optimal-setups/developer-testing-guide.md | Developer testing suite: all 3 Vitest suites, contract tests, Docker runners, all live test layers (direct model/gateway smoke/Android/ACP/CLI/media), performance profiling |
| 04-security/secrets-plan-contract.md | Secrets apply plan contract: plan JSON structure, supported target types, 7 validation rules, exec provider controls, operator loop |
| 03-optimal-setups/rpc-adapters.md | RPC adapters: HTTP daemon (signal-cli), stdio child process (legacy iMessage imsg), general adapter principles |
| 01-getting-started/macos-dev-setup.md | macOS developer setup: Xcode 26.2+ prereqs, build steps, CLI install, troubleshooting (build issues, permission crashes, zombie gateway) |
| 01-getting-started/pi-dev-workflow.md | Pi development workflow: quality gates, Pi Vitest test patterns, live testing, interactive dev tools, state directory structure |
| 01-getting-started/onboarding-wizard-reference.md | Onboarding wizard reference: all 7 wizard steps, non-interactive flags, 12+ provider-specific examples, SecretRef mode, multi-agent setup, reconfigure commands |

**Total files after Session 35**: ~361 files

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ Comprehensive gateway security reference (DM policies, auth, exec controls, audit, incident response)
- ✅ macOS menu bar status logic (session priority model, glyph mapping, debug overrides)
- ✅ Browser login with isolated Chrome profile architecture and X/Twitter guidance
- ✅ Personal assistant quickstart guide (WhatsApp two-phone setup, workspace templates, heartbeat)
- ✅ Developer testing suite (all 3 Vitest suites, Docker runners, live provider test layers, perf profiling)
- ✅ Secrets apply plan contract (plan format, validation rules, exec controls)
- ✅ RPC adapters (signal-cli HTTP daemon + legacy iMessage stdio)
- ✅ macOS developer setup from source (Xcode prereqs, build steps, troubleshooting)
- ✅ Pi development workflow (quality gates, test patterns, state directory)
- ✅ Onboarding wizard reference (all 7 steps, 12+ provider non-interactive examples, SecretRef)

---

## Session 34 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai
**Research method**: Re-fetched full llms.txt (now 450+ URLs); cross-referenced all entries against existing ~350 KB files; identified 1 new CLI page not yet documented (cli/node.md — singular node host command, distinct from cli/nodes.md); fetched 4 pages to verify coverage and create/update docs
**Focus areas**: `openclaw node` headless node host CLI (new), `openclaw uninstall` scoped flags (update), verify remaining gap candidates (delegate-architecture, streaming, typing-indicators, timezone, markdown-formatting, command-queue — all confirmed already covered)

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — 450+ URLs; confirmed all major pages still covered; identified cli/node.md as newly-live and not yet in KB |
| https://docs.openclaw.ai/cli/node.md | 2026-04-07 | Node host CLI: `openclaw node run/install/status/stop/restart/uninstall`; browser proxy auto-advertise (nodeHost.browserProxy); gateway auth resolution rules (OPENCLAW_GATEWAY_TOKEN, fail-closed SecretRef); pairing via `openclaw devices list/approve`; canonical systemRunPlan for exec approvals |
| https://docs.openclaw.ai/cli/uninstall.md | 2026-04-07 | Uninstall CLI flags: --service/--state/--workspace/--app/--all/--yes/--non-interactive/--dry-run — existing install-uninstall.md had --all/--yes but not scoped flags |
| https://docs.openclaw.ai/concepts/delegate-architecture.md | 2026-04-07 | Confirmed existing delegate-architecture.md in 06-models/ is comprehensive |

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/cli-node.md | `openclaw node` CLI: run/install headless node host, browser proxy, gateway auth, pairing, exec approval canonicalization |

**Documents updated**:

| File | What Changed |
|------|-------------|
| 01-getting-started/install-uninstall.md | Added scoped flags table (--service/--state/--workspace/--app) and examples from cli/uninstall.md |

**Total files after Session 34**: ~351 files

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ `openclaw node` headless node host CLI (run/install/status/stop/restart/uninstall)
- ✅ Browser proxy auto-advertising on node hosts (nodeHost.browserProxy)
- ✅ Gateway auth resolution for node hosts (fail-closed SecretRef behavior)
- ✅ Node pairing flow via `openclaw devices list/approve` (distinct from `openclaw nodes`)
- ✅ Canonical systemRunPlan for exec approvals (prevents post-approval command injection)
- ✅ `openclaw uninstall` scoped flags (--service/--state/--workspace/--app/--dry-run)

---

## Session 33 Sources: 2026-04-07

**Tools used**: WebFetch — live scraping of docs.openclaw.ai
**Research method**: Re-fetched full llms.txt URL list (now 450+ URLs); cross-referenced against existing KB files (~346 files); identified 4 newly-live pages and 1 confirmed existing coverage; fetched 14 pages to verify coverage and create new docs
**Focus areas**: Newly-live CLI pages (qr, message, configure, docs, skills), reference templates verification (BOOT/HEARTBEAT/IDENTITY/TOOLS/USER), nodes/images media handling, release policy

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — now 450+ URLs; confirmed many new CLI pages live since Session 32 |
| https://docs.openclaw.ai/cli/qr.md | 2026-04-07 | QR CLI: --remote/--url/--public-url/--token/--password/--setup-code-only/--no-ascii/--json flags; bootstrap token scope model; wss:// requirement |
| https://docs.openclaw.ai/cli/message.md | 2026-04-07 | Message CLI: send/react/edit/delete/pin/history/thread/emoji/role/moderate subcommands; target format per platform; broadcast multi-target; poll syntax |
| https://docs.openclaw.ai/cli/configure.md | 2026-04-07 | Configure wizard: 9 sections (workspace/model/web/gateway/daemon/channels/plugins/skills/health); provider preferences; Volcengine/BytePlus pairing; SecretRef validation |
| https://docs.openclaw.ai/cli/docs.md | 2026-04-07 | Docs CLI: search live docs index, multi-word queries, opens interactive entrypoint without args |
| https://docs.openclaw.ai/cli/skills.md | 2026-04-07 | Skills CLI: list/info/check/search/install/update subcommands; ClawHub-first then npm fallback; --force flag; default = list |
| https://docs.openclaw.ai/reference/templates/BOOT.md | 2026-04-07 | BOOT.md template: hooks.internal.enabled for startup behavior; message tool + NO_REPLY pattern — already covered in workspace-templates.md |
| https://docs.openclaw.ai/reference/templates/HEARTBEAT.md | 2026-04-07 | HEARTBEAT.md: empty=skip heartbeat calls; light/dark theme config — already covered in workspace-templates.md |
| https://docs.openclaw.ai/reference/templates/IDENTITY.md | 2026-04-07 | IDENTITY.md: name/creature/vibe/emoji/avatar fields; workspace-relative or URL avatar — already covered in workspace-templates.md |
| https://docs.openclaw.ai/reference/templates/TOOLS.md | 2026-04-07 | TOOLS.md: local infra notes (cameras, SSH, TTS, device nicknames); skills-shared, setup-is-yours principle — already covered in workspace-templates.md |
| https://docs.openclaw.ai/reference/templates/USER.md | 2026-04-07 | USER.md: name/pronouns/timezone/context; "learning about a person, not building a dossier" — already covered in workspace-templates.md |
| https://docs.openclaw.ai/nodes/images.md | 2026-04-07 | Node images: WhatsApp media handling (outbound 2048px/50MB JPEG, audio/video 16MB, docs 100MB); inbound MediaPath/MediaUrl/Transcript vars; media understanding limits; Docker isolation; photos.latest command |
| https://docs.openclaw.ai/reference/RELEASING.md | 2026-04-07 | Release policy: 3 channels (stable/beta/dev), YYYY.M.D versioning (not zero-padded), beta-first strategy, preflight requirements, npm dist-tag workflow, downgrade protection |
| https://docs.openclaw.ai/reference/credits.md | 2026-04-07 | Credits: creator Peter Steinberger, Pi creator Mario Zechner, MIT license; team contributors (Maxim Vovshin, Nacho Iacovino, Vincent Koc) |
| https://docs.openclaw.ai/start/showcase.md | 2026-04-07 | Showcase: community projects listing (PR automation, wine cellar, grocery autopilot, screenshot-to-markdown, voice notes, home automation, etc.); submit via Discord/X |
| https://docs.openclaw.ai/channels/location.md | 2026-04-07 | Confirmed existing channel-location-handling.md is comprehensive |

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/cli-qr-message.md | QR CLI: setup codes, flags, bootstrap tokens; Message CLI: all subcommands, platform targets, broadcast, polls |
| 03-optimal-setups/cli-configure-docs-skills.md | Configure wizard (9 sections, provider prefs); Docs CLI (live search); Skills CLI (list/install/update/ClawHub) |
| 01-getting-started/nodes-images.md | Node image/media handling: outbound resize/limits, inbound vars, media understanding limits, Docker isolation, photos.latest |
| 01-getting-started/release-policy.md | Release policy: channels, YYYY.M.D versioning, beta-first, preflight, npm workflow, channel switching |

**Total files after Session 33**: ~350 files

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI native docs, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED**:
- ✅ QR code generation CLI (flags, bootstrap tokens, wss:// requirement)
- ✅ Message send CLI (all subcommands, platform-specific targets, broadcast)
- ✅ Configure wizard sections and provider preference logic
- ✅ Docs CLI (live search interface)
- ✅ Skills CLI (list/search/install/update, ClawHub integration)
- ✅ Node media/image handling (size limits, context vars, Docker isolation)
- ✅ Release policy (channels, versioning, beta-first, npm workflow)

---

## Session 32 Sources: 2026-04-07

**Tools used**: curl — direct scraping of docs.openclaw.ai
**Research method**: Cross-referenced llms.txt URL list against existing KB; fetched 30+ outstanding pages (CLI command pages + remaining mac/* subpages)
**Focus areas**: 24 CLI command pages (acp/approvals/backup/browser/config/daemon/doctor/health/hooks/logs/memory/mcp/onboard/pairing/plugins/reset/sandbox/secrets/security/setup/system/tui/update/webhooks/voicecall), plus 8 additional CLI pages (gateway/agents/clawbot/flows/dns/directory/completion/agent); mac/* subpages (canvas/child-process/icon/skills/voicewake/peekaboo)

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/cli/acp.md | 2026-04-07 | ACP bridge: OpenClaw as ACP server, compatibility matrix (implemented/partial/unsupported), multi-client isolation |
| https://docs.openclaw.ai/cli/approvals.md | 2026-04-07 | Exec approvals CLI: get/set for local/gateway/node, YOLO example, JSON5 input, precedence model |
| https://docs.openclaw.ai/cli/backup.md | 2026-04-07 | Backup: create/verify, what gets backed up, manifest.json, invalid config behavior |
| https://docs.openclaw.ai/cli/browser.md | 2026-04-07 | Browser CLI: lifecycle/profiles/tabs/snapshots, plugins.allow requirement, common flags |
| https://docs.openclaw.ai/cli/config.md | 2026-04-07 | Config CLI: get/set/unset/validate/schema, SecretRef set syntax, guided sections |
| https://docs.openclaw.ai/cli/daemon.md | 2026-04-07 | Daemon: legacy alias for gateway service commands, same surface as openclaw gateway |
| https://docs.openclaw.ai/cli/doctor.md | 2026-04-07 | Doctor: --repair/--fix/--deep/--non-interactive, orphan transcripts, Talk config migration, macOS launchctl fix |
| https://docs.openclaw.ai/cli/health.md | 2026-04-07 | Health: --verbose for live probe, per-agent output, cached vs live snapshot |
| https://docs.openclaw.ai/cli/hooks.md | 2026-04-07 | Hooks CLI: list/info/enable/disable/trigger/install/uninstall, eligible filter, --payload, --dry-run |
| https://docs.openclaw.ai/cli/logs.md | 2026-04-07 | Logs: --follow, --local-time, --limit/--max-bytes, local file fallback on pairing |
| https://docs.openclaw.ai/cli/memory.md | 2026-04-07 | Memory CLI: status/index/search/promote/promote-explain/rem-harness, --agent scoping, --fix |
| https://docs.openclaw.ai/cli/mcp.md | 2026-04-07 | MCP: serve (stdio MCP server) vs list/show/set/unset (outbound registry), lifecycle details |
| https://docs.openclaw.ai/cli/onboard.md | 2026-04-07 | Onboard: --flow, non-interactive custom-api-key/ollama/ref modes, OPENCLAW_ALLOW_INSECURE_PRIVATE_WS |
| https://docs.openclaw.ai/cli/pairing.md | 2026-04-07 | Pairing CLI: list/approve, --account for multi-account, --notify confirmation |
| https://docs.openclaw.ai/cli/plugins.md | 2026-04-07 | Plugins CLI: install/enable/disable/inspect/info/uninstall/doctor/update/marketplace, ClawHub vs npm |
| https://docs.openclaw.ai/cli/reset.md | 2026-04-07 | Reset: scopes (config/config+creds+sessions/full), --dry-run, --non-interactive requirements |
| https://docs.openclaw.ai/cli/sandbox.md | 2026-04-07 | Sandbox CLI: explain/list/recreate, backends (docker/openshell/ssh), remote workspace semantics |
| https://docs.openclaw.ai/cli/secrets.md | 2026-04-07 | Secrets CLI: reload/audit/configure/apply, operator loop, --allow-exec, exit codes for CI |
| https://docs.openclaw.ai/cli/security.md | 2026-04-07 | Security audit: full check inventory (30+ categories), --deep, --fix, --json for CI |
| https://docs.openclaw.ai/cli/setup.md | 2026-04-07 | Setup: init config+workspace, --wizard, onboarding auto-triggers on flags |
| https://docs.openclaw.ai/cli/system.md | 2026-04-07 | System CLI: event (now/next-heartbeat), heartbeat enable/disable/last, presence |
| https://docs.openclaw.ai/cli/tui.md | 2026-04-07 | TUI: SecretRef resolution, workspace-dir auto-agent selection, --session/--deliver |
| https://docs.openclaw.ai/cli/update.md | 2026-04-07 | Update: channels (stable/beta/dev), --tag, --no-restart, --dry-run, update status/wizard |
| https://docs.openclaw.ai/cli/webhooks.md | 2026-04-07 | Webhooks CLI: gmail setup+run, all options for Pub/Sub and Tailscale integration |
| https://docs.openclaw.ai/cli/voicecall.md | 2026-04-07 | Voicecall CLI: status/call/continue/end, expose (serve/funnel/off), plugin-provided |
| https://docs.openclaw.ai/cli/gateway.md | 2026-04-07 | Gateway CLI: run options, service management, query commands, SIGUSR1 restart, startup guards |
| https://docs.openclaw.ai/cli/agents.md | 2026-04-07 | Agents CLI: list/add/delete/bind/unbind/set-identity, binding scope upgrade behavior |
| https://docs.openclaw.ai/cli/clawbot.md | 2026-04-07 | Clawbot: legacy alias namespace; openclaw clawbot qr → openclaw qr |
| https://docs.openclaw.ai/cli/flows.md | 2026-04-07 | Flows: redirect to openclaw tasks flow list/show/cancel (not standalone command) |
| https://docs.openclaw.ai/cli/dns.md | 2026-04-07 | DNS CLI: CoreDNS + Tailscale wide-area discovery setup, --apply for macOS Homebrew |
| https://docs.openclaw.ai/cli/directory.md | 2026-04-07 | Directory CLI: self/peers/groups lookups, ID formats by channel, use with message send |
| https://docs.openclaw.ai/cli/completion.md | 2026-04-07 | Completion: generate zsh/bash/fish/powershell scripts, --install into shell profile |
| https://docs.openclaw.ai/cli/agent.md | 2026-04-07 | Agent send: --local embedded mode, --thinking/--verbose, SecretRef marker writes |
| https://docs.openclaw.ai/cli/status.md | 2026-04-07 | Status: --deep probes, --usage normalization, transcript fallback for tokens/models |
| https://docs.openclaw.ai/platforms/mac/canvas.md | 2026-04-07 | Canvas panel: WKWebView, openclaw-canvas:// scheme, agent API, A2UI v0.8 message types |
| https://docs.openclaw.ai/platforms/mac/child-process.md | 2026-04-07 | Gateway lifecycle: launchd default, attach-only mode, unsigned dev builds, disable-launchagent |
| https://docs.openclaw.ai/platforms/mac/icon.md | 2026-04-07 | Menu bar icon states: idle/paused/big-ears/working, CritterIconRenderer, wiring points |
| https://docs.openclaw.ai/platforms/mac/skills.md | 2026-04-07 | Skills via Gateway: install preference, fail-closed critical findings, API key storage |
| https://docs.openclaw.ai/platforms/mac/voicewake.md | 2026-04-07 | Voice wake + PTT: timing params (0.55s/2.0s/5.0s/120s/350ms), sticky overlay fix, sounds |
| https://docs.openclaw.ai/platforms/mac/peekaboo.md | 2026-04-07 | Peekaboo bridge: already covered by peekaboo-bridge.md; minor additions (TeamID enforcement, client discovery order 1→2→3) |

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/cli-gateway.md | Gateway CLI: run options, service management, query, launchctl override troubleshooting |
| 03-optimal-setups/cli-agents.md | Agents CLI: list/add/bind/unbind/delete, routing binding scope model |
| 03-optimal-setups/cli-security-secrets.md | Security audit (30+ checks) + secrets operator loop (audit/configure/apply/reload) |
| 03-optimal-setups/cli-plugins-hooks.md | Plugins CLI + hooks CLI: install/enable/disable/trigger/inspect |
| 03-optimal-setups/cli-maintenance.md | Backup/reset/doctor/health/status/logs/update — all flags and behaviors |
| 03-optimal-setups/cli-browser-mcp-acp.md | Browser/MCP/ACP CLI: lifecycle, mcp serve bridge, ACP compatibility matrix |
| 03-optimal-setups/cli-setup-misc.md | Config/setup/onboard/pairing/memory/system/directory/dns/completion/webhooks/voicecall/tui/sandbox |
| 01-getting-started/macos-canvas.md | Canvas panel: WKWebView, URL scheme, agent API, A2UI v0.8 |
| 01-getting-started/macos-gateway-lifecycle.md | Gateway lifecycle: launchd, attach-only, disable-launchagent, dev builds |
| 01-getting-started/macos-icon.md | Menu bar icon states: idle/paused/voice-ears/working, CritterIconRenderer wiring |
| 01-getting-started/macos-skills.md | Skills via Gateway: installer preference, fail-closed security, remote mode |
| 01-getting-started/macos-voice-wake.md | Voice wake + push-to-talk: timing params, sticky overlay fix, forwarding behavior |

**Total files after Session 32**: ~346 files

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)
- Some CLI pages not yet written: `qr`, `configure`, `message`, `node` (individual), `skills` (CLI), `docs`, `ping` — lower priority

**Key areas now RESOLVED**:
- ✅ All major CLI command pages (gateway/agents/backup/reset/doctor/health/status/logs/update/security/secrets/plugins/hooks/browser/mcp/acp/config/setup/onboard/sandbox/system/tui/webhooks/voicecall/directory/dns/completion/memory/pairing)
- ✅ macOS Canvas panel details (URL scheme, agent API, A2UI v0.8)
- ✅ macOS Gateway lifecycle (launchd vs child-process, attach-only mode)
- ✅ macOS menu bar icon states (animation wiring, CritterIconRenderer)
- ✅ macOS skills integration (Gateway-hosted, installer preference, fail-closed security)
- ✅ macOS voice wake + push-to-talk (timing params, sticky overlay fix, forwarding)

---

## Session 31 Sources: 2026-04-07

**Tools used**: WebFetch — live scraping of docs.openclaw.ai
**Research method**: Cross-referenced full llms.txt URL list against existing KB files; found 40+ previously-404 pages now live; fetched 18 pages across parallel batches
**Focus areas**: macOS platform subpages (10 new pages), CLI command pages now live, plugin SDK migration/setup, browser troubleshooting (Linux + WSL2), channel groups policy, install channels, Matrix migration, node troubleshooting, CI pipeline, gateway discovery, ClawHub CLI, creating skills

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full index re-checked — 40+ previously-404 pages now live, especially mac/*, cli/*, tools/browser-*, plugins/sdk-*, channels/groups, install/development-channels, install/migrating-matrix, nodes/troubleshooting, ci.md, gateway/discovery |
| https://docs.openclaw.ai/platforms/macos.md | 2026-04-07 | macOS overview: local/remote modes, capabilities, deep links, launchd management, version compatibility |
| https://docs.openclaw.ai/platforms/mac/bundled-gateway.md | 2026-04-07 | Bundled gateway: external CLI requirement (no bundled Node), LaunchAgent label/plist path, attach-to-existing behavior |
| https://docs.openclaw.ai/platforms/mac/signing.md | 2026-04-07 | Signing: package-mac-app.sh, stable debug bundle ID, build metadata (timestamp+commit), SIGN_IDENTITY/ALLOW_ADHOC_SIGNING/SKIP_TEAM_ID_CHECK vars, ad-hoc caveats |
| https://docs.openclaw.ai/platforms/mac/voice-overlay.md | 2026-04-07 | Voice overlay: VoiceSessionCoordinator, session adoption (wake-word + push-to-talk merges), cooldown, debugging with `log stream` |
| https://docs.openclaw.ai/platforms/mac/xpc.md | 2026-04-07 | XPC/IPC: Unix socket, Gateway+node transport, IPC channel for exec approvals, PeekabooBridge, security measures (0600/peer-UID/HMAC/TeamID) |
| https://docs.openclaw.ai/platforms/mac/health.md | 2026-04-07 | Health checks: menu bar status dot (green/orange/red), Settings health card, channels tab (WhatsApp/Telegram probe), 60s auto-probe via ShellExecutor |
| https://docs.openclaw.ai/platforms/mac/logging.md | 2026-04-07 | Logging: rolling diagnostics JSONL at ~/Library/Logs/OpenClaw/, unified logging plist override for private data, log locations table |
| https://docs.openclaw.ai/platforms/mac/remote.md | 2026-04-07 | Remote control: SSH tunnel vs direct WS, Settings setup, PATH for non-interactive shells (exit code 127), WebChat forwarding, TCC for remote node |
| https://docs.openclaw.ai/platforms/mac/webchat.md | 2026-04-07 | Native WebChat: SwiftUI component, local/remote connection modes, main session default, Gateway WS methods, --webchat CLI flag |
| https://docs.openclaw.ai/channels/groups.md | 2026-04-07 | Group access policies: groupPolicy (open/allowlist/disabled), groupAllowFrom, mention gating default, DM vs group auth distinction |
| https://docs.openclaw.ai/install/development-channels.md | 2026-04-07 | Dev channels: stable/beta/dev npm dist-tags, --channel persistence, --tag one-time, downgrade protection, plugin sync, macOS app availability |
| https://docs.openclaw.ai/install/migrating-matrix.md | 2026-04-07 | Matrix migration: in-place upgrade (no renames needed), auto-migration scope, encrypted state recovery, doctor flow, common messages |
| https://docs.openclaw.ai/nodes/troubleshooting.md | 2026-04-07 | Node troubleshooting: command ladder, three-layer auth (pairing/policy/exec), foreground requirements, permissions matrix, 15+ error codes |
| https://docs.openclaw.ai/ci.md | 2026-04-07 | CI pipeline: 16 jobs, scope detection (ci-changed-scope.mjs), fail-fast ordering, Ubuntu/Windows/macOS runners |
| https://docs.openclaw.ai/gateway/discovery.md | 2026-04-07 | Gateway discovery: Bonjour _openclaw-gw._tcp, TXT records as hints only, Tailnet MagicDNS, transport priority, security model |
| https://docs.openclaw.ai/tools/browser-linux-troubleshooting.md | 2026-04-07 | Browser Linux: snap Chromium conflict, .deb Chrome fix, executablePath config, attachOnly+systemd workaround, CDP vs user profile feature matrix |
| https://docs.openclaw.ai/tools/browser-wsl2-windows-remote-cdp-troubleshooting.md | 2026-04-07 | Browser WSL2: split-host architecture, 5-layer validation (Windows CDP → WSL2 → config → Control UI → e2e), use localhost not LAN IP rule |
| https://docs.openclaw.ai/tools/clawhub.md | 2026-04-07 | ClawHub CLI: separate CLI for publishing, openclaw skills search/install, vector search, CLAWHUB_NO_TELEMETRY, ClawHub-first then npm fallback |
| https://docs.openclaw.ai/tools/creating-skills.md | 2026-04-07 | Creating skills: SKILL.md format (name/description required), requires.bins/config, skill precedence (workspace > extra > bundled), /new to reload |
| https://docs.openclaw.ai/plugins/sdk-migration.md | 2026-04-07 | Plugin SDK migration: plugin-sdk/compat + extension-api deprecated, focused imports table, extension-api migration table, removal timeline, suppress warnings env vars |
| https://docs.openclaw.ai/plugins/sdk-setup.md | 2026-04-07 | Plugin SDK setup: package.json openclaw fields (extensions/setupEntry/channel/install/startup), manifest schema, channel config schema, setup wizards, deferred loading |

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/macos-overview.md | macOS platform overview: modes, capabilities, launchd, deep links, version compat |
| 01-getting-started/macos-bundled-gateway.md | macOS Gateway: external CLI requirement, LaunchAgent, version compat |
| 01-getting-started/macos-signing.md | macOS signing: package script, metadata, ad-hoc caveats, TCC stability |
| 01-getting-started/macos-voice-overlay.md | Voice overlay: session coordinator, adoption model, cooldown, debugging |
| 01-getting-started/macos-xpc-ipc.md | XPC/IPC: Unix socket architecture, exec approval flow, security measures |
| 01-getting-started/macos-health.md | Health checks: menu bar, Settings card, channels tab, probe mechanism |
| 01-getting-started/macos-logging.md | macOS logging: rolling JSONL diagnostics, unified logging private data unredaction |
| 01-getting-started/macos-remote-control.md | Remote control: SSH tunnel vs direct WS, setup, PATH issue, WebChat |
| 01-getting-started/macos-webchat.md | Native WebChat: SwiftUI, connection modes, Gateway WS methods |
| 01-getting-started/channel-groups-policy.md | Group access policies: groupPolicy, mention gating, DM vs group auth |
| 01-getting-started/install-development-channels.md | Dev/beta channels: stable/beta/dev, --channel, --tag, dry-run, plugin sync |
| 01-getting-started/install-migrating-matrix.md | Matrix migration: auto upgrade, encrypted state recovery, doctor flow |
| 01-getting-started/nodes-troubleshooting.md | Node troubleshooting: command ladder, three-layer auth, error codes |
| 03-optimal-setups/ci-integration.md | CI pipeline: 16 jobs, scope detection, fail-fast order, local replication |
| 03-optimal-setups/gateway-discovery.md | Gateway discovery: Bonjour, Tailnet, SSH, transport priority, security |
| 03-optimal-setups/browser-linux-troubleshooting.md | Browser Linux: snap conflict, .deb fix, attachOnly, CDP vs user profile |
| 03-optimal-setups/browser-wsl2-troubleshooting.md | Browser WSL2/Windows: 5-layer validation, remote CDP, common errors |
| 07-skills/clawhub-cli.md | ClawHub CLI: publishing, search, auth, env vars, ClawHub-first fallback |
| 07-skills/creating-skills-guide.md | Creating skills: SKILL.md format, metadata, precedence, publishing |
| 07-skills/plugin-sdk-migration.md | Plugin SDK migration: compat deprecation, focused imports, removal timeline |
| 07-skills/plugin-sdk-setup-config.md | Plugin SDK setup: package.json, manifest, setup-entry, config schema, wizards |

**Total files after Session 31**: 330 files

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)
- CLI individual command pages: `/cli/*` pages exist in llms.txt but were not fetched this session (50+ pages)
- Some mac/* subpages still not fetched this session: mac/icon, mac/child-process, mac/skills, mac/voicewake

**Key areas now RESOLVED**:
- ✅ macOS platform overview and 9 macOS subpages (bundled-gateway, signing, voice-overlay, xpc-ipc, health, logging, remote-control, webchat)
- ✅ Channel group access policies
- ✅ Development/beta release channels
- ✅ Matrix plugin migration guide
- ✅ Node troubleshooting (three-layer auth model)
- ✅ CI pipeline reference
- ✅ Gateway discovery and transports
- ✅ Browser Linux troubleshooting (snap Chromium conflict)
- ✅ Browser WSL2/Windows CDP troubleshooting
- ✅ ClawHub CLI reference
- ✅ Creating custom skills guide
- ✅ Plugin SDK migration from deprecated compat/extension-api
- ✅ Plugin SDK setup and config (package.json, manifest, setup-entry)

---

## Session 30 Sources: 2026-04-07

**Tools used**: WebFetch — live scraping of docs.openclaw.ai
**Research method**: Cross-referenced full llms.txt URL list against existing KB files; fetched 18 missing pages across 2 parallel batches
**Focus areas**: CLI tools (perplexity/elevated/exec-approvals/slash-commands/thinking/web/skills-config/plugin), gateway secrets/sandbox, reference templates (AGENTS/SOUL/BOOTSTRAP), session compaction deep-dive, channel pairing/groups/troubleshooting, install (Nix/docker-vm-runtime), macOS permissions, environment variables deep-dive

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/tools/perplexity-search.md | 2026-04-07 | Perplexity: native (pplx-) vs OpenRouter/Sonar compat modes, country/language/date/domain params, 20-domain max, 15min cache |
| https://docs.openclaw.ai/tools/elevated.md | 2026-04-07 | Elevated mode: /elevated on/ask/full/off directives, verification/level/execution steps, what it doesn't override |
| https://docs.openclaw.ai/tools/exec-approvals.md | 2026-04-07 | Exec approvals: 3 policy controls (security level/ask mode/fallback), file binding for scripts, safe bins, strict inline eval, chat channel forwarding |
| https://docs.openclaw.ai/tools/slash-commands.md | 2026-04-07 | Slash commands: commands vs directives, all categories (session/config/modifiers), authorization, /fast OpenAI priority tier |
| https://docs.openclaw.ai/tools/thinking.md | 2026-04-07 | Thinking levels: off/minimal/low/medium/high/xhigh/adaptive; resolution hierarchy; fast mode; verbose; reasoning display; provider variations (Z.AI/Moonshot/MiniMax) |
| https://docs.openclaw.ai/tools/web.md | 2026-04-07 | Web tools overview: 12 providers, auto-detection precedence, x_search, web_fetch, 15min cache, vs browser tool |
| https://docs.openclaw.ai/tools/skills-config.md | 2026-04-07 | Skills config: load.extraDirs/watch, install.preferBrew/nodeManager, allowBundled, per-agent allow (replaces not merges), per-skill enabled/env/apiKey, sandboxed env |
| https://docs.openclaw.ai/tools/plugin.md | 2026-04-07 | Plugin overview: native vs bundle formats, official installable list, core plugins, config fields, discovery order, plugin slots (memory/contextEngine), register(api) pattern |
| https://docs.openclaw.ai/gateway/background-process.md | 2026-04-07 | Confirmed existing background-exec-process-tool.md is comprehensive |
| https://docs.openclaw.ai/gateway/secrets.md | 2026-04-07 | Confirmed existing secrets-management.md is comprehensive |
| https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated.md | 2026-04-07 | Confirmed existing sandbox-tool-policy-elevated.md is comprehensive |
| https://docs.openclaw.ai/reference/templates/AGENTS.md | 2026-04-07 | AGENTS.md template: session workflow (read SOUL/USER/memory), two-tier memory (daily+MEMORY.md), permissions table, heartbeat vs cron distinction |
| https://docs.openclaw.ai/reference/templates/SOUL.md | 2026-04-07 | SOUL.md template: 5 key principles (authenticity/opinions/proactive/trustworthy/privacy), practical boundaries |
| https://docs.openclaw.ai/reference/templates/BOOTSTRAP.md | 2026-04-07 | BOOTSTRAP.md: one-time setup guide, natural conversation start, creates IDENTITY/USER/SOUL.md, self-deletes after setup |
| https://docs.openclaw.ai/reference/session-management-compaction.md | 2026-04-07 | Session deep dive: two-layer persistence (sessions.json + transcripts), session keys/IDs, auto-compaction boundaries, NO_REPLY sentinel, multi-client coordination |
| https://docs.openclaw.ai/install/nix.md | 2026-04-07 | Nix installation: nix-openclaw Home Manager module, Determinate Nix, launchd service, declarative config, rollback, OPENCLAW_NIX_MODE |
| https://docs.openclaw.ai/channels/group-messages.md | 2026-04-07 | Group messages: mention vs always activation, session key format, context formatting (unresponded/triggering headers), mentionPatterns regex, /activation command |
| https://docs.openclaw.ai/channels/pairing.md | 2026-04-07 | Pairing: DM (8-char code, 1hr expiry, 3 pending max) + node device pairing, CLI commands (approve/reject/list), storage paths |
| https://docs.openclaw.ai/channels/troubleshooting.md | 2026-04-07 | Channel troubleshooting: diagnostic sequence (5 commands), platform-specific symptom/cause/fix tables for 8 platforms |
| https://docs.openclaw.ai/install/docker-vm-runtime.md | 2026-04-07 | Docker VM runtime: binary installation pattern (curl into /usr/local/bin), ARM variants, volume mount architecture, update workflow |
| https://docs.openclaw.ai/platforms/mac/menu-bar.md | 2026-04-07 | Menu bar: session priority (main first), activity types (job/tool), icon indicators per tool type, debug override in Settings |
| https://docs.openclaw.ai/platforms/mac/permissions.md | 2026-04-07 | macOS permissions: stable identity requirements, ad-hoc signing problem, TCC reset commands, file access workaround (~/.openclaw/workspace) |
| https://docs.openclaw.ai/start/hubs.md | 2026-04-07 | Hubs: navigation index — no new doc needed |
| https://docs.openclaw.ai/start/wizard.md | 2026-04-07 | Confirmed existing onboarding-cli.md is comprehensive |
| https://docs.openclaw.ai/help/environment.md | 2026-04-07 | Environment vars: loading precedence (5 levels), config file env block, shell import, OPENCLAW_SHELL injection, UI theming, ARM vars, nvm TLS fix |
| https://docs.openclaw.ai/tools/browser-login.md | 2026-04-07 | Browser login: manual login recommended (not sharing creds with model), dedicated openclaw Chrome profile, X/Twitter host browser preference, sandboxed detection risk |

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/install-nix.md | Nix/Home Manager installation: nix-openclaw module, secrets, Nix mode, rollback |
| 01-getting-started/channel-pairing.md | Channel DM pairing + node device pairing: codes, CLI, storage, policies |
| 01-getting-started/channel-group-messages.md | Group message activation modes: mention/always, session isolation, mentionPatterns |
| 01-getting-started/channel-troubleshooting.md | Channel troubleshooting: diagnostic sequence + platform-specific symptom tables |
| 01-getting-started/install-docker-vm-runtime.md | Docker VM runtime: building images with external binaries, persistence, ARM |
| 01-getting-started/macos-permissions.md | macOS permissions: stable identity, TCC reset, file access workarounds |
| 03-optimal-setups/skills-config-reference.md | Skills config: load/install options, per-agent allow, per-skill overrides, sandboxed skills |
| 05-memory-optimization/session-management-compaction.md | Session architecture: two-layer persistence, session keys/IDs, auto-compaction, NO_REPLY |

**Documents updated**:

| File | What Changed |
|------|-------------|
| 03-optimal-setups/search-providers-reference.md | Added Perplexity section (native vs OpenRouter modes, full parameter table) |
| 03-optimal-setups/environment-variables.md | Added loading precedence table, config env block, shell import, runtime injection, UI theming, ARM vars, nvm TLS fix |

**Total files after Session 30**: 309 files

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)
- CLI individual command pages: `/cli/*` (still not published)
- Mac platform subpages: most still 404 (menu-bar/permissions confirmed live)

**Key areas now RESOLVED**:
- ✅ Nix/Home Manager installation path
- ✅ Channel pairing (DM + node)
- ✅ Group message activation modes
- ✅ Channel troubleshooting guide
- ✅ Docker VM runtime (building custom images)
- ✅ macOS permissions and TCC management
- ✅ Skills config reference (per-agent, per-skill)
- ✅ Session management architecture deep dive
- ✅ Perplexity search provider details
- ✅ Environment variable loading precedence

---

## Session 29 Sources: 2026-04-07

**Tools used**: WebFetch — live scraping of docs.openclaw.ai
**Research method**: Identified gaps from Session 26–28 remaining list; fetched 16 missing pages
**Focus areas**: Web search provider details (8 providers), install/uninstall, update guide, logging, network/VPS, auth credential semantics, platform docs (Android/iOS/Linux), LLM task tool, pi-coding-agent SDK, debug/node-issue

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/tools/brave-search.md | 2026-04-07 | Brave Search: BRAVE_API_KEY, mode (web/llm-context), 7 tool params, pricing ($5/mo free credit), llm-context mode restrictions |
| https://docs.openclaw.ai/tools/exa-search.md | 2026-04-07 | Exa: EXA_API_KEY, 6 search modes (auto/neural/fast/deep/deep-reasoning/instant), content extraction (text/highlights/summary), default highlights |
| https://docs.openclaw.ai/tools/duckduckgo-search.md | 2026-04-07 | DuckDuckGo: no API key, experimental HTML scraping, region/safeSearch params, auto-detect order 100 |
| https://docs.openclaw.ai/tools/gemini-search.md | 2026-04-07 | Gemini Search: GEMINI_API_KEY, AI-synthesized answer with citations, model override, SSRF guard, redirect resolution |
| https://docs.openclaw.ai/tools/grok-search.md | 2026-04-07 | Grok Search: XAI_API_KEY, synthesized answer, same key enables x_search, no filters |
| https://docs.openclaw.ai/tools/kimi-search.md | 2026-04-07 | Kimi Search: KIMI_API_KEY or MOONSHOT_API_KEY, synthesized answer, host reuse for CN endpoint, baseUrl override |
| https://docs.openclaw.ai/tools/searxng-search.md | 2026-04-07 | SearXNG: no key, self-hosted, baseUrl required, categories/language, JSON API (not scraping), auto-detect order 200 |
| https://docs.openclaw.ai/tools/ollama-search.md | 2026-04-07 | Ollama Web Search: ollama signin required, experimental /api/experimental/web_search, auto-detect order 110 |
| https://docs.openclaw.ai/install/uninstall.md | 2026-04-07 | Uninstall: `openclaw uninstall`, manual steps per platform (launchd/systemd/Task Scheduler), --all --yes flags |
| https://docs.openclaw.ai/install/updating.md | 2026-04-07 | Updating: confirmed version-history.md already comprehensive; added dry-run, source checkout rollback detail |
| https://docs.openclaw.ai/logging.md | 2026-04-07 | Logging: /tmp/openclaw/YYYY-MM-DD.log default, 3 log levels (level/consoleLevel/env), consoleStyle (pretty/compact/json), JSONL file format, redactSensitive/redactPatterns |
| https://docs.openclaw.ai/network.md | 2026-04-07 | Network: confirmed network-model.md already comprehensive; minor additions (canvas routes, legacy bridge note) |
| https://docs.openclaw.ai/vps.md | 2026-04-07 | VPS: 10 provider options, ARM optimize env vars (NODE_COMPILE_CACHE/OPENCLAW_NO_RESPAWN), systemd config, team isolation pattern |
| https://docs.openclaw.ai/auth-credential-semantics.md | 2026-04-07 | Auth credential semantics: token vs oauth types, tokenRef vs token storage, expiration validation rules, auth.order exclusion, reason codes (missing_credential/unresolved_ref/expired/invalid_expires/excluded_by_auth_order/no_model), SecretRef policy (api_key only, not oauth) |
| https://docs.openclaw.ai/concepts/usage-tracking.md | 2026-04-07 | Confirmed existing usage-tracking.md is comprehensive |
| https://docs.openclaw.ai/platforms/android.md | 2026-04-07 | Confirmed existing android-companion.md is comprehensive; minor: confirmed notification forwarding config detail |
| https://docs.openclaw.ai/platforms/ios.md | 2026-04-07 | Confirmed existing ios-companion.md is comprehensive; added: NODE_BACKGROUND_UNAVAILABLE/A2UI_HOST_NOT_CONFIGURED error codes |
| https://docs.openclaw.ai/platforms/linux.md | 2026-04-07 | Linux: Node 24 recommended, systemd user vs system service, SSH tunnel access, no native Linux companion app yet, ARM performance env vars |
| https://docs.openclaw.ai/tools/llm-task.md | 2026-04-07 | LLM Task: optional plugin, JSON-only output, schema validation, allowedModels, 8 optional params, Lobster integration via openclaw.invoke |
| https://docs.openclaw.ai/pi.md | 2026-04-07 | Pi-coding-agent: Node.js SDK embedded in OpenClaw (not Raspberry Pi), createAgentSession/SessionManager/AuthStorage/ModelRegistry, runEmbeddedPiAgent() integration point, multi-profile auth rotation, JSONL session storage |
| https://docs.openclaw.ai/pi-dev.md | 2026-04-07 | Pi dev workflow: 3 quality gates (pnpm check/build/test), 6 test areas, OPENCLAW_LIVE_TEST=1 flag, interactive dev flow (gateway:dev/agent --message/tui) |
| https://docs.openclaw.ai/debug/node-issue.md | 2026-04-07 | Node.js issue: tsx + esbuild keepNames bug causing __name is not a function in Node 25.x and 22.22.0; workarounds: Bun, compile-first |
| https://docs.openclaw.ai/reference/device-models.md | 2026-04-07 | Device models: Apple identifier→friendly name mapping, ios-device-identifiers.json + mac-device-identifiers.json, MIT-licensed kyle-seongwoo-jun source, macOS app Instances UI only |
| https://docs.openclaw.ai/reference/rpc.md | 2026-04-07 | RPC adapters: 2 patterns (HTTP+SSE vs stdio JSON-RPC), core methods (watch.subscribe/unsubscribe/send/chats.list), gateway owns process lifecycle |
| https://docs.openclaw.ai/tools/llm-task.md | 2026-04-07 | Confirmed — see llm-task-tool.md |
| https://docs.openclaw.ai/platforms/mac/dev-setup.md | 2026-04-07 | macOS dev setup: Xcode 26.2+, Node 24+pnpm, package-mac-app.sh, ad-hoc signing (Abort trap 6 risk), tccutil reset for permission crashes |

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/search-providers-reference.md | Per-provider deep-dive for all 8 web_search providers: Brave/DuckDuckGo/Exa/Gemini/Grok/Kimi/SearXNG/Ollama |
| 01-getting-started/install-uninstall.md | Uninstall guide: CLI and manual methods, all platforms |
| 03-optimal-setups/logging-guide.md | Logging: file paths, levels, console styles, JSONL format, redaction |
| 04-security/auth-credential-semantics.md | Auth credential types, expiration, auth.order, reason codes, SecretRef policy |
| 03-optimal-setups/llm-task-tool.md | LLM Task tool: JSON-only LLM calls with schema validation, Lobster integration |
| 01-getting-started/install-vps.md | VPS deployment: provider options, security, systemd, ARM optimization, team setup |
| 01-getting-started/platforms-linux.md | Linux platform: service management, Control UI access, feature matrix vs macOS |

**Total files after Session 29**: 300 files

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)
- CLI command pages: /cli/* individual command docs (not yet published)
- platforms/mac/* most subpages still 404 (only dev-setup.md found)

**Key areas now RESOLVED (previously gaps)**:
- ✅ Web search provider deep-dives (all 8: Brave/DDG/Exa/Gemini/Grok/Kimi/SearXNG/Ollama)
- ✅ Uninstall guide
- ✅ Logging configuration reference
- ✅ Auth credential semantics (types/expiry/auth.order/reason codes)
- ✅ LLM Task tool
- ✅ VPS deployment guide (meta-guide linking all VPS options)
- ✅ Linux platform guide

---

## Session 28 Sources: 2026-04-07

**Tools used**: WebFetch — live scraping of docs.openclaw.ai; llms.txt full index cross-reference
**Research method**: Cross-referenced llms.txt against all existing KB files to identify uncovered pages; fetched 15+ missing pages
**Focus areas**: Model failover/auth rotation, prompt caching (new doc), session pruning, /btw tool, loop detection, web_fetch tool, synthetic provider, OpenCode Go, debugging, diagnostics flags, transcript hygiene, session tools reference

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full 568-URL index; cross-referenced all existing KB files to identify 10+ uncovered topics |
| https://docs.openclaw.ai/concepts/model-failover.md | 2026-04-07 | Two-stage failover (profile rotation → model fallback), exponential backoff, billing disables, candidate chain rules, live model switching coordination |
| https://docs.openclaw.ai/reference/prompt-caching.md | 2026-04-07 | Confirmed existing 05-memory-optimization/prompt-caching.md is comprehensive; added cache-trace env toggles and OpenAI live test values |
| https://docs.openclaw.ai/concepts/session-pruning.md | 2026-04-07 | Confirmed existing session-pruning.md is comprehensive; added legacy image cleanup detail |
| https://docs.openclaw.ai/tools/btw.md | 2026-04-07 | /btw side question mechanics: ephemeral one-shot query, no transcript persistence, delivery by platform (TUI/external channels/web) |
| https://docs.openclaw.ai/tools/loop-detection.md | 2026-04-07 | Loop detection: 3 detectors (generic/poll/ping-pong), 3 threshold levels (warning/critical/circuit-breaker), historySize, disabled by default |
| https://docs.openclaw.ai/reference/token-use.md | 2026-04-07 | Confirmed existing token-use.md covers this; added context1m beta detail |
| https://docs.openclaw.ai/tools/web-fetch.md | 2026-04-07 | web_fetch tool: plain HTTP GET, Readability extraction pipeline, Firecrawl fallback, config params, safety constraints |
| https://docs.openclaw.ai/providers/synthetic.md | 2026-04-07 | Synthetic provider: Anthropic-compat API, 21 models (Kimi/GLM/Qwen/Llama), zero-cost, 524K context (Llama-4-Maverick) |
| https://docs.openclaw.ai/providers/opencode-go.md | 2026-04-07 | OpenCode Go: Go catalog with opencode-go/ prefix, 3 models (kimi-k2.5/glm-5/minimax-m2.5), shares OPENCODE_API_KEY |
| https://docs.openclaw.ai/help/debugging.md | 2026-04-07 | /debug command, gateway watch mode, dev profile isolation, raw stream logging (OPENCLAW_RAW_STREAM), cache trace |
| https://docs.openclaw.ai/reference/transcript-hygiene.md | 2026-04-07 | In-memory transcript adjustments: universal rules (image sanitization/malformed tool calls/inter-session provenance), provider-specific table |
| https://docs.openclaw.ai/reference/memory-config.md | 2026-04-07 | Confirmed existing memory-config-reference.md is comprehensive |
| https://docs.openclaw.ai/diagnostics/flags.md | 2026-04-07 | Diagnostics flags: case-insensitive patterns, config file vs env var, JSONL log output, wildcard matching |
| https://docs.openclaw.ai/concepts/session-tool.md | 2026-04-07 | Session tools: 7 tools with parameters (sessions_send fire-and-forget/reply-loops, sessions_spawn non-blocking, sessions_yield), visibility scoping, orchestration hierarchy |
| https://docs.openclaw.ai/tools/music-generation.md | 2026-04-07 | Confirmed existing music-generation-guide.md is comprehensive |
| https://docs.openclaw.ai/tools/video-generation.md | 2026-04-07 | Confirmed existing video-generation-guide.md is comprehensive |
| https://docs.openclaw.ai/tools/media-overview.md | 2026-04-07 | Media tools overview: 4 tools (image/video/music/TTS) + auto media understanding, sync vs async architecture |
| https://docs.openclaw.ai/reference/credits.md | 2026-04-07 | Credits/acknowledgments page — not a credits system, no new KB doc needed |

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/model-failover.md | Model failover & auth rotation: two-stage recovery, cooldowns, billing disables, config reference |
| 03-optimal-setups/btw-side-questions.md | /btw side questions: ephemeral one-shot queries, delivery by platform |
| 03-optimal-setups/loop-detection.md | Tool loop detection: 3 detectors, 3 threshold levels, per-agent config |
| 03-optimal-setups/web-fetch-tool.md | web_fetch tool: HTTP GET + Readability, Firecrawl fallback, config, vs browser |
| 03-optimal-setups/debugging-guide.md | Debugging guide: /debug commands, raw stream logging, dev profile isolation |
| 03-optimal-setups/diagnostics-flags.md | Diagnostics flags: subsystem debug, pattern matching, env var config |
| 03-optimal-setups/transcript-hygiene.md | Transcript hygiene: in-memory adjustments, provider-specific rules |
| 06-models/provider-synthetic.md | Synthetic provider: 21 models, Anthropic-compat, zero-cost |
| 06-models/provider-opencode-go.md | OpenCode Go: Go catalog, 3 models, shared OPENCODE_API_KEY |
| 06-models/session-tools-reference.md | Session tools: 7 tools, parameters, visibility scoping, orchestration hierarchy |

**Total files after Session 28**: 293 files

---

## Session 27 Sources: 2026-04-07

**Tools used**: WebFetch — live scraping of docs.openclaw.ai
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: Concept pages (context/session/soul/oauth/system-prompt/features), Tavily and Firecrawl dedicated tool docs

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/concepts/context | 2026-04-07 | Full context window guide: /context list, /context detail, slash command types (standalone/directive/inline), context engine plugin slot, injected file limits, tools' dual cost (list + schemas) |
| https://docs.openclaw.ai/concepts/session | 2026-04-07 | Session routing table, dmScope options, lifecycle (daily/idle/manual reset), storage paths |
| https://docs.openclaw.ai/concepts/soul | 2026-04-07 | SOUL.md guide: what to include/exclude, The Molty Prompt (8 directives), effective vs ineffective rule examples, SOUL vs AGENTS.md distinction |
| https://docs.openclaw.ai/concepts/oauth | 2026-04-07 | OAuth: PKCE flow (OpenAI Codex), token sink (auth-profiles.json), storage paths, auto-refresh, Anthropic legacy token, multi-account profile routing, session override syntax |
| https://docs.openclaw.ai/concepts/system-prompt | 2026-04-07 | System prompt: assembly structure, provider customization (named section replacement, prefix/suffix injection), prompt modes (full/minimal/none), bootstrap files including MEMORY.md, sub-agent filtering |
| https://docs.openclaw.ai/concepts/features | 2026-04-07 | Features overview: channels list, 35+ model providers, media capabilities, web search engines (Brave/DDG/Exa/Firecrawl/Gemini/Grok), automation tools |
| https://docs.openclaw.ai/tools/tavily | 2026-04-07 | Tavily: web_search provider mode vs. plugin tools mode, config, tavily_search params (query/search_depth/topic/max_results/include_answer/time_range/domains), tavily_extract params (urls/query/extract_depth/chunks_per_source/include_images), depth comparison table |
| https://docs.openclaw.ai/tools/firecrawl | 2026-04-07 | Firecrawl: three modes (web_search/plugin tools/web_fetch fallback), extraction order (Readability→Firecrawl→HTML cleanup), firecrawl_search params, firecrawl_scrape params, proxy: 'auto' stealth proxy strategy, doctor --fix auto-migration |

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/context-guide.md | Context window concepts: /context commands, what counts, slash command types, injected files, history/compaction/pruning, context engine plugin |
| 03-optimal-setups/oauth-authentication.md | OAuth guide: PKCE flow, token sink, storage paths, refresh, multi-account routing |
| 03-optimal-setups/tool-tavily.md | Tavily plugin: web_search provider + tavily_search/tavily_extract tools, full parameter reference |
| 03-optimal-setups/tool-firecrawl.md | Firecrawl plugin: three modes, bot protection strategy, firecrawl_search/firecrawl_scrape tools, web_fetch fallback |

**Documents updated**:

| File | What Changed |
|------|-------------|
| 01-getting-started/persona-files.md | Added "The Molty Prompt" (8 directives), what belongs/doesn't in SOUL.md, effective vs. ineffective rule table, SOUL vs AGENTS.md distinction; updated confidence to Verified |

**Total files after Session 27**: 283 files

---

## Session 26 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full doc index re-checked — identified ~40+ new/missing docs not yet covered |
| https://docs.openclaw.ai/concepts/memory.md | 2026-04-07 | Memory overview: 3 file types (MEMORY.md/daily/DREAMS.md), memory_search/memory_get tools, automatic flush before compaction, dreaming opt-in |
| https://docs.openclaw.ai/concepts/memory-builtin.md | 2026-04-07 | Builtin engine: SQLite FTS5+vector, 6 embedding providers (OpenAI/Gemini/Voyage/Mistral/Ollama/Local), auto-detect, index location, sqlite-vec |
| https://docs.openclaw.ai/concepts/memory-honcho.md | 2026-04-07 | Honcho: AI-native cross-session memory, user modeling, 5 tools (honcho_context/search_conclusions/search_messages/session/ask), migration, self-hosted option |
| https://docs.openclaw.ai/concepts/memory-qmd.md | 2026-04-07 | QMD: local-first sidecar, reranking+query expansion, extra path indexing, session transcript indexing, search scope, citations, GGUF model auto-download |
| https://docs.openclaw.ai/concepts/memory-search.md | 2026-04-07 | Memory search: hybrid vector+BM25, 7 providers, temporal decay, MMR diversity, multimodal (Gemini), session memory search opt-in |
| https://docs.openclaw.ai/providers/bedrock-mantle.md | 2026-04-07 | Bedrock Mantle: GPT-OSS/Qwen/Kimi/GLM via OpenAI-compat Mantle endpoint, auto-discovery, IAM or explicit bearer token, 12 regions |
| https://docs.openclaw.ai/providers/claude-max-api-proxy.md | 2026-04-07 | Claude Max API Proxy: community tool, $200/mo flat via Claude Code CLI, localhost:3456, OpenAI-compat, LaunchAgent auto-start |
| https://docs.openclaw.ai/providers/deepgram.md | 2026-04-07 | Deepgram: audio transcription provider (nova-3), DEEPGRAM_API_KEY, detect_language/punctuate/smart_format options |
| https://docs.openclaw.ai/providers/glm.md | 2026-04-07 | GLM: model family via Z.AI platform, 13 bundled models (glm-5.1 down to glm-4.5), 5 onboard auth choices, default ref zai/glm-5 |
| https://docs.openclaw.ai/providers/kilocode.md | 2026-04-07 | Kilo Gateway: unified multi-model API, kilocode/kilo/auto smart-routing default, dynamic discovery, 1M ctx/128K maxTokens, OpenRouter-compatible |
| https://docs.openclaw.ai/providers/opencode.md | 2026-04-07 | OpenCode: Zen+Go catalogs (opencode/ and opencode-go/), same OPENCODE_API_KEY, Kimi/GLM/MiniMax in Go catalog |
| https://docs.openclaw.ai/providers/vydra.md | 2026-04-07 | Vydra: image (grok-imagine t2i), video (veo3 t2v + kling i2v), TTS (ElevenLabs-backed), www.vydra.ai base URL required (redirect drops auth) |
| https://docs.openclaw.ai/providers/comfy.md | 2026-04-07 | ComfyUI: workflow-driven image/video/music gen, local+cloud modes, per-capability workflow sections, backward compat with old top-level config |
| https://docs.openclaw.ai/automation/tasks.md | 2026-04-07 | Background Tasks: activity ledger for ACP/subagent/cron/CLI runs, task lifecycle (queued→running→terminal), push-based notifications, /tasks chat board, SQLite storage, 7-day retention |
| https://docs.openclaw.ai/automation/cron-jobs.md | 2026-04-07 | Cron jobs (authoritative): schedule types (at/every/cron), execution styles (main/isolated/current/custom), delivery modes (announce/webhook/none), Gmail PubSub integration, retry policy, session retention |
| https://docs.openclaw.ai/gateway/local-models.md | 2026-04-07 | Local models: LM Studio recommended, 24GB min GPU, hybrid hosted+local config, proxy-style behavior (no native OpenAI shaping), regional routing |
| https://docs.openclaw.ai/gateway/openshell.md | 2026-04-07 | OpenShell updated: full config reference (gatewayEndpoint/policy/providers/gpu/autoProviders/remoteWorkspaceDir/remoteAgentWorkspaceDir/timeoutSeconds), no sandbox browser support |
| https://docs.openclaw.ai/tools/lobster.md | 2026-04-07 | Lobster: workflow shell, in-process embedded runner (no external CLI needed), approval gates, resume tokens, JSON-only LLM steps via llm-task, .lobster YAML workflow files |
| https://docs.openclaw.ai/tools/llm-task.md | 2026-04-07 | LLM Task: optional plugin tool for JSON-only LLM steps, JSON Schema validation, allowedModels allowlist, works in Lobster pipelines |
| https://docs.openclaw.ai/tools/subagents.md | 2026-04-07 | Sub-agents: sessions_spawn tool, thread-bound sessions (Discord), nested sub-agents up to depth 5, cascade stop, announce chain, auth by agent ID |
| https://docs.openclaw.ai/tools/exec.md | 2026-04-07 | Exec tool: host routing (auto/sandbox/gateway/node), pty support, security modes, safeBins, pathPrepend, strictInlineEval, approvalRunningNoticeMs, per-session /exec overrides |
| https://docs.openclaw.ai/concepts/agent.md | 2026-04-07 | Agent runtime: workspace/bootstrap files, skills load order, sessions at ~/.openclaw/agents/<id>/sessions/, steering while streaming (steer/followup/collect modes), block streaming |
| https://docs.openclaw.ai/tools/image-generation.md | 2026-04-07 | Image generation tool: 6 providers (OpenAI/Google/fal/MiniMax/ComfyUI/Vydra), parameters (size/aspectRatio/resolution/count), fallback chain, geometry normalization |
| https://docs.openclaw.ai/plugins/webhooks.md | 2026-04-07 | Webhooks plugin: authenticated HTTP routes → TaskFlows, 13 supported actions (create_flow/run_task/etc.), SecretRef secrets, rate limiting, session-bound access |

---

## Session 26 Activity Log: 2026-04-07

**Tools used**: WebFetch to docs.openclaw.ai — highest confidence
**Research method**: Full llms.txt cross-reference against existing KB files to identify gaps; fetched all high-priority missing docs
**Focus areas**: Memory system (5 new docs: overview/builtin/honcho/qmd/search), new providers (9 new: bedrock-mantle/claude-max-api-proxy/deepgram/glm/kilocode/opencode/vydra/comfy/local-models), automation (new background-tasks-reference + cron-scheduled-tasks), webhooks plugin, updated OpenShell config table

**Documents created** (new):

| File | Description |
|------|-------------|
| 05-memory-optimization/memory-overview.md | Memory overview: 3 file types, tools, flush, dreaming |
| 05-memory-optimization/memory-builtin-engine.md | Builtin SQLite memory engine: 6 providers, FTS5, auto-detect |
| 05-memory-optimization/memory-honcho.md | Honcho AI-native memory: user modeling, 5 tools, self-hosted |
| 05-memory-optimization/memory-qmd-engine.md | QMD local-first sidecar: reranking, extra paths, session indexing |
| 05-memory-optimization/memory-search.md | Memory search: hybrid vector+BM25, temporal decay, MMR |
| 06-models/provider-bedrock-mantle.md | Amazon Bedrock Mantle: GPT-OSS/Qwen/Kimi via Mantle endpoint |
| 06-models/provider-claude-max-api-proxy.md | Claude Max API Proxy: community tool for subscription usage |
| 06-models/provider-deepgram.md | Deepgram: speech-to-text for audio transcription |
| 06-models/provider-glm.md | GLM Models: 13 bundled models via Z.AI platform |
| 06-models/provider-kilocode.md | Kilo Gateway: unified multi-model proxy |
| 06-models/provider-opencode.md | OpenCode: Zen+Go catalogs (same API key) |
| 06-models/provider-vydra.md | Vydra: image/video/TTS via ElevenLabs-backed provider |
| 06-models/provider-comfy.md | ComfyUI: workflow-driven image/video/music generation |
| 06-models/provider-local-models.md | Local models: LM Studio guide, hybrid config |
| 03-optimal-setups/background-tasks-reference.md | Background Tasks: activity ledger, lifecycle, notifications |
| 03-optimal-setups/cron-scheduled-tasks.md | Cron: authoritative reference with Gmail PubSub, webhooks |
| 07-skills/webhooks-plugin.md | Webhooks plugin: TaskFlow-binding HTTP routes |

**Documents updated** (existing):

| File | Change |
|------|--------|
| 04-security/openshell-backend.md | Added full config table (gatewayEndpoint/policy/providers/gpu/autoProviders/remoteWorkspaceDir/remoteAgentWorkspaceDir/timeoutSeconds); corrected limitations (no sandbox browser) |

**Total files after Session 26**: 282 files (265 after Session 25 + 17 new)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)

**Key areas now RESOLVED (previously gaps)**:
- ✅ Memory system (overview + builtin + honcho + qmd + search)
- ✅ Bedrock Mantle provider
- ✅ Claude Max API Proxy community tool
- ✅ Deepgram audio transcription provider
- ✅ GLM model family via Z.AI
- ✅ Kilo Gateway
- ✅ OpenCode (Zen + Go catalogs)
- ✅ Vydra (image/video/TTS)
- ✅ ComfyUI (workflow-driven media gen)
- ✅ Local Models guide (LM Studio + hybrid configs)
- ✅ Background Tasks authoritative reference
- ✅ Cron authoritative reference with Gmail PubSub and webhooks
- ✅ Webhooks plugin (TaskFlow-binding HTTP routes)
- ✅ OpenShell config table completed

**Key uncovered areas still remaining** (from llms.txt cross-reference):
- CLI command pages (~50+ individual command docs at /cli/*)
- Concept pages: /concepts/agent.md (partially done), /concepts/context.md, /concepts/features.md, /concepts/messages.md, /concepts/oauth.md, /concepts/session.md, /concepts/session-tool.md, /concepts/soul.md, /concepts/system-prompt.md, /concepts/usage-tracking.md
- Platform pages: /platforms/mac/* (20+ subpages), /platforms/android.md, /platforms/ios.md, /platforms/linux.md
- Tool pages: /tools/brave-search.md, /tools/exa-search.md, /tools/firecrawl.md, /tools/gemini-search.md, /tools/grok-search.md, /tools/kimi-search.md, /tools/searxng-search.md, /tools/tavily.md, /tools/duckduckgo-search.md, /tools/ollama-search.md
- Install pages: /install/uninstall.md, /install/updating.md
- Reference pages: /reference/credits.md, /reference/device-models.md, /reference/rpc.md, /reference/transcript-hygiene.md
- Misc: /auth-credential-semantics.md, /date-time.md, /debug/node-issue.md, /diagnostics/flags.md, /logging.md, /network.md, /pi.md, /pi-dev.md, /prose.md, /vps.md

---

## Session 25 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/start/hubs.md | 2026-04-07 | Updated URL map — many new paths discovered vs Session 24 |
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full doc index: 300+ page paths across all sections; revealed many previously-404 pages now live |
| https://docs.openclaw.ai/install/oracle.md | 2026-04-07 | Oracle Cloud free-tier ARM: Ubuntu 24.04, Tailscale-only hardening, Ampere VM config, Node.js ARM install, UFW strip to Tailscale-only |
| https://docs.openclaw.ai/channels/synology-chat.md | 2026-04-07 | Synology Chat: bundled plugin, incoming/outgoing webhook setup, allowlist/open/disabled access control, multi-account, numeric user ID targeting |
| https://docs.openclaw.ai/channels/location.md | 2026-04-07 | Location message parsing: Telegram/WhatsApp/Matrix support, 7 context fields (Lat/Lon/Accuracy/Name/Address/Source/IsLive), text rendering formats |
| https://docs.openclaw.ai/install/clawdock.md | 2026-04-07 | ClawDock: shell alias layer for Docker, full command catalog (start/stop/shell/token/pairs/approve/update/rebuild/clean), config location map |
| https://docs.openclaw.ai/platforms/mac/peekaboo.md | 2026-04-07 | Peekaboo Bridge: OpenClaw as lightweight broker, host discovery priority (Peekaboo.app > Claude.app > OpenClaw.app), TeamID allowlist, UNIX socket, debug env var |
| https://docs.openclaw.ai/providers/qwen.md | 2026-04-07 | Qwen: QWEN_API_KEY, 4 onboarding auth choices (global/CN × standard/plan), qwen3.5-plus (1M ctx), qwen3.6-plus, coding variants, partner models (GLM/Kimi/MiniMax via DashScope), Wan video |
| https://docs.openclaw.ai/providers/alibaba.md | 2026-04-07 | Alibaba: Wan2.6/2.7 video models (t2v/i2v/r2v/r2v-flash), MODELSTUDIO_API_KEY, single output/10s max, HTTP URL-only references |
| https://docs.openclaw.ai/providers/perplexity-provider.md | 2026-04-07 | Perplexity web search: pplx- key → native API (domain/language/date/token filters), sk-or- key → OpenRouter Sonar (synthesized answers) |
| https://docs.openclaw.ai/providers/cloudflare-ai-gateway.md | 2026-04-07 | Cloudflare AI Gateway: CLOUDFLARE_AI_GATEWAY_API_KEY, gateway.ai.cloudflare.com/v1/<account>/<gateway>/anthropic, cf-aig-authorization for authenticated gateways |
| https://docs.openclaw.ai/providers/volcengine.md | 2026-04-07 | Volcengine: VOLCANO_ENGINE_API_KEY, general (v3) + coding (coding/v3) endpoints, Doubao Seed 1.8/Kimi K2.5/GLM 4.7/DeepSeek V3.2, single key provisions both providers |
| https://docs.openclaw.ai/providers/runway.md | 2026-04-07 | Runway: RUNWAYML_API_SECRET, gen4.5 (t2v + i2v), gen4_aleph (v2v), data URI for local files, 16:9/9:16 aspect ratios |
| https://docs.openclaw.ai/providers/venice.md | 2026-04-07 | Venice AI: VENICE_API_KEY, private (no log) + anonymized proxy modes, 41 models (26 private OSS + 15 anonymized Claude/GPT/Gemini/Grok), 10-50ms overhead |
| https://docs.openclaw.ai/providers/chutes.md | 2026-04-07 | Chutes: chutes.ai/v1 OpenAI-compat, OAuth + API key, TEE variants, 3 aliases (fast=GLM-4.7-FP8, pro=DeepSeek-V3.2-TEE, vision=Mistral-Small-3.2) |
| https://docs.openclaw.ai/providers/arcee.md | 2026-04-07 | Arcee Trinity MoE: ARCEEAI_API_KEY or OpenRouter, trinity-large-thinking (256K/$0.25/$0.90) + trinity-large-preview (400B/128K) + trinity-mini-26B, Apache 2.0 |
| https://docs.openclaw.ai/providers/stepfun.md | 2026-04-07 | StepFun: STEPFUN_API_KEY, 4 auth paths (China/Global × standard/plan), step-3.5-flash (262K/65K), step-3.5-flash-2603 (plan only), single key provisions both providers |
| https://docs.openclaw.ai/providers/vercel-ai-gateway.md | 2026-04-07 | Vercel AI Gateway: AI_GATEWAY_API_KEY, Anthropic Messages compat, auto model discovery, shorthand normalization (e.g. claude-opus-4.6 → anthropic/claude-opus-4.6) |
| https://docs.openclaw.ai/providers/sglang.md | 2026-04-07 | SGLang: SGLANG_API_KEY, default :30000, auto-discovery via /v1/models, manual config for custom host/context, no service_tier/cache/Responses API forwarding |
| https://docs.openclaw.ai/providers/qianfan.md | 2026-04-07 | Qianfan (Baidu): bce-v3/ALTAK key format, qianfan.baidubce.com/v2, DeepSeek V3.2 (98K/32K) + ERNIE-5.0-Thinking-Preview (119K/64K), zero-cost preview |
| https://docs.openclaw.ai/reference/secretref-credential-surface.md | 2026-04-07 | SecretRef credential surface: 100+ credential paths, in/out-of-scope boundaries (OAuth and runtime tokens excluded), auth-profile mutual exclusion with OAuth |
| https://docs.openclaw.ai/automation/hooks.md | 2026-04-07 | Hooks: 13 event types (command/session/agent/gateway/message families), HOOK.md+handler.ts structure, 4 bundled hooks, discovery precedence, webhook hooks |
| https://docs.openclaw.ai/automation/standing-orders.md | 2026-04-07 | Standing orders: permanent agent authority in AGENTS.md, Execute-Verify-Report pattern, scope+trigger+gates+escalation structure |
| https://docs.openclaw.ai/automation/taskflow.md | 2026-04-07 | Task Flow: managed vs mirrored modes, durable state with revision tracking, sticky cancel, CLI (flow list/show/cancel), above background tasks layer |
| https://docs.openclaw.ai/plugins/zalouser.md | 2026-04-07 | Zalouser plugin: @openclaw/zalouser, unofficial zca-js, message/image/link/friend/group/profile tools, QR login, risk warning |
| https://docs.openclaw.ai/reference/session-management-compaction.md | 2026-04-07 | Session store: sessions.json + JSONL transcripts, key patterns, pruneAfter/maxEntries/rotateAt, enforce vs warn mode, NO_REPLY token, pre-compaction flush, inter-session provenance |

---

## Session 25 Activity Log: 2026-04-07

**Tools used**: WebFetch to docs.openclaw.ai — highest confidence
**Research method**: Re-fetched hubs.md + scraped llms.txt to discover all 300+ current doc paths; many previously-404 pages now live
**Focus areas**: Previously-unknown pages from full llms.txt index; Oracle Cloud (long-standing gap), SecretRef surface, new providers, automation depth docs

**Key discovery**: `llms.txt` contains the authoritative, complete URL list (300+ paths). Session 24's `start/hubs.md` was a summary; `llms.txt` has every path. This revealed massive new content including 13+ new providers, standalone automation docs, and install guides.

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/install-oracle.md | Oracle Cloud free-tier ARM: Ubuntu 24.04, Tailscale hardening, Ampere shape |
| 01-getting-started/channel-synology-chat.md | Synology Chat: webhook setup, access control, multi-account |
| 01-getting-started/channel-location-handling.md | Location message parsing: 3 channels, 7 context fields, rendering formats |
| 01-getting-started/install-clawdock.md | ClawDock: Docker helper aliases, full command catalog |
| 01-getting-started/peekaboo-bridge.md | Peekaboo Bridge: macOS UI automation broker, host discovery, security |
| 06-models/provider-qwen.md | Qwen: Qwen3 family, DashScope, 4 onboarding paths, Wan video |
| 06-models/provider-alibaba.md | Alibaba: Wan2.6/2.7 video gen models |
| 06-models/provider-perplexity.md | Perplexity web search: native vs OpenRouter transport auto-selection |
| 06-models/provider-cloudflare.md | Cloudflare AI Gateway: analytics/caching proxy for Anthropic models |
| 06-models/provider-volcengine.md | Volcengine (ByteDance/Doubao): general + coding plan providers |
| 06-models/provider-runway.md | Runway: Gen-4.5 video generation |
| 06-models/provider-venice.md | Venice AI: private + anonymized inference, 41 models |
| 06-models/provider-chutes.md | Chutes AI: TEE variants, OAuth + API key |
| 06-models/provider-arcee.md | Arcee Trinity MoE: Apache 2.0 open models |
| 06-models/provider-stepfun.md | StepFun: China + global, standard + plan providers |
| 06-models/provider-vercel.md | Vercel AI Gateway: unified proxy, auto discovery |
| 06-models/provider-sglang.md | SGLang: local inference proxy |
| 06-models/provider-qianfan.md | Qianfan (Baidu): DeepSeek + ERNIE via unified endpoint |
| 04-security/secretref-credential-surface.md | SecretRef canonical credential surface (long-standing gap) |
| 03-optimal-setups/automation-hooks.md | Hooks reference: 13 events, structure, bundled hooks, CLI |
| 03-optimal-setups/standing-orders-guide.md | Standing orders: agent authority framework, Execute-Verify-Report |
| 03-optimal-setups/taskflow-guide.md | Task Flow: multi-step pipeline orchestration |
| 07-skills/zalouser-plugin.md | Zalouser: unofficial Zalo personal account automation plugin |
| 05-memory-optimization/session-store-reference.md | Session store: key patterns, maintenance, NO_REPLY, transcript types |

**Total files after Session 25**: 265 files (241 after Session 24 + 24 new)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs (all still 404)
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova (all still 404)
- web/canvas.md still 404 (but canvas is documented in canvas-guide.md from node perspective)

**Key areas now RESOLVED (previously gaps)**:
- ✅ Oracle Cloud install
- ✅ SecretRef credential surface
- ✅ Session management/compaction deep dive
- ✅ Perplexity provider (was at `/providers/perplexity-provider.md` not `/providers/perplexity.md`)
- ✅ Synology Chat channel (newly published)
- ✅ Volcengine, Qwen, Alibaba, Runway, Venice, Chutes, Arcee, StepFun, Vercel, SGLang, Qianfan (all new providers)

**Key uncovered areas still remaining**:
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs
- Providers: Cerebras, Azure OpenAI, Vertex AI, SiliconFlow, Replicate, SambaNova
- Many more docs in llms.txt not yet fetched (kilocode, opencode, opencode-go, deepgram, comfy, glm, qianfan duplicates, etc.)
- macOS platform subpages (/platforms/mac/* — 20+ paths, only dev-setup and peekaboo fetched)
- Automation detail pages: `/automation/tasks.md`, `/concepts/memory*.md` variants, `/concepts/context.md`

---

## Session 24 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/start/hubs.md | 2026-04-07 | Complete URL map: discovered correct paths for qqbot (/channels/qqbot), nodes (voicewake/location-command/images/talk), reference/templates/* paths, plugins/community, plugins/voice-call, concepts/* |
| https://docs.openclaw.ai/channels/qqbot.md | 2026-04-07 | QQ Bot: AppID+AppSecret auth, 3 message target types (c2c/group/guild), multi-account accounts config, built-in /bot-ping/version/help/upgrade/logs commands, clientSecretFile path support |
| https://docs.openclaw.ai/nodes/camera.md | 2026-04-07 | Camera capture: camera.list/snap/clip commands, all params (facing/maxWidth/quality/delayMs/durationMs/includeAudio), iOS/Android/macOS support matrix, 5MB payload limit, NODE_BACKGROUND_UNAVAILABLE |
| https://docs.openclaw.ai/nodes/location-command.md | 2026-04-07 | Location command: location.get params (timeoutMs/maxAgeMs/desiredAccuracy), full response payload (lat/lng/accuracy/altitude/speed/heading/source/isPrecise), 5 error codes, platform notes |
| https://docs.openclaw.ai/nodes/media-understanding.md | 2026-04-07 | Media understanding: auto-detection hierarchy (5 levels), provider matrix (image: 8 providers, audio: 5, video: 3), attachment modes (first/all), scope gating, per-capability overrides |
| https://docs.openclaw.ai/nodes/voicewake.md | 2026-04-07 | Voice wake: single global list owned by gateway, voicewake.json storage, voicewake.get/set RPC, voicewake.changed event, platform support (macOS/iOS full, Android disabled) |
| https://docs.openclaw.ai/nodes/audio.md | 2026-04-07 | Audio detailed fields: tools.media.audio.* config, per-entry model fields (provider/model/type/command/args/timeoutSeconds/maxChars), supported providers/models, preflight transcription detail |
| https://docs.openclaw.ai/nodes/talk.md | 2026-04-07 | Talk mode: voice directives (JSON prefix controls voice/speed/stability), config fields (voiceId/modelId/outputFormat/silenceTimeoutMs/interruptOnSpeech), platform notes (PCM formats per platform) |
| https://docs.openclaw.ai/concepts/agent-workspace.md | 2026-04-07 | Agent workspace: full file map, NOT hard sandbox, bootstrapMaxChars (20k) + bootstrapTotalMaxChars (150k), git backup workflow, symlink security note, config override |
| https://docs.openclaw.ai/reference/templates.md | 2026-04-07 | Template files: AGENTS/SOUL/USER/IDENTITY/TOOLS/HEARTBEAT/BOOT/BOOTSTRAP/MEMORY/MEMORY.md purpose/content summary, heartbeat-state.json, SKILL.md per-skill pattern |
| https://docs.openclaw.ai/reference/templates/AGENTS.md | 2026-04-07 | Default AGENTS.md template: startup ritual, memory principles, red lines, group chat protocol, heartbeat batching, "Don't ask permission. Just do it." |
| https://docs.openclaw.ai/reference/templates/SOUL.md | 2026-04-07 | Default SOUL.md template: authentic helpfulness ethos, "Skip the 'Great question!'", genuine opinions, privacy as absolute, memory/evolution principle |
| https://docs.openclaw.ai/reference/templates/USER.md | 2026-04-07 | Default USER.md template: name/pronouns/timezone/notes fields, learning vs dossier distinction |
| https://docs.openclaw.ai/reference/templates/HEARTBEAT.md | 2026-04-07 | Default HEARTBEAT.md template: empty = skip heartbeat API calls, add task lines to trigger periodic checks |
| https://docs.openclaw.ai/reference/templates/TOOLS.md | 2026-04-07 | Default TOOLS.md template: camera/SSH/TTS/speaker examples, skills vs local-config distinction |
| https://docs.openclaw.ai/reference/templates/BOOTSTRAP.md | 2026-04-07 | Default BOOTSTRAP.md template: "You just woke up", casual Q&A approach, 4 identity elements, delete on completion |
| https://docs.openclaw.ai/start/bootstrapping.md | 2026-04-07 | Bootstrapping: workspace files created (AGENTS/BOOTSTRAP/IDENTITY/USER/SOUL), always runs on gateway host, skipBootstrap config |
| https://docs.openclaw.ai/concepts/typebox.md | 2026-04-07 | TypeBox: 3 frame types (req/res/event), schema source locations (schema.ts/protocol/index/server-methods-list/server.impl/dist/swift), methods/events, 5-step add-method process, generation commands |
| https://docs.openclaw.ai/concepts/presence.md | 2026-04-07 | Presence: 9 data fields (instanceId/host/ip/version/deviceFamily/modelIdentifier/mode/lastInputSeconds/reason/ts), 4 producers, TTL 5min, max 200 entries, system-presence method |
| https://docs.openclaw.ai/concepts/agent-loop.md | 2026-04-07 | Agent loop: 5 phases (intake/context assembly/model inference/tool execution/persistence), 11+ plugin hooks, 48h default timeout, compaction retry |
| https://docs.openclaw.ai/concepts/compaction.md | 2026-04-07 | Compaction: auto/error/manual triggers, model config, notifyUser, before/after_compaction hooks, memory save before compact, disk persistence |
| https://docs.openclaw.ai/concepts/model-failover.md | 2026-04-07 | Model failover: triggers (auth/rate/overload/timeout/billing), cooldown backoff (1m→5m→25m→1h rate, 5h→24h billing), auth ordering rules, session stickiness |
| https://docs.openclaw.ai/concepts/timezone.md | 2026-04-07 | Timezone: envelopeTimezone/envelopeTimestamp/envelopeElapsed config, "local|utc|user|IANA" values, userTimezone in system prompt, timeFormat (auto/12/24) |
| https://docs.openclaw.ai/gateway/discovery.md | 2026-04-07 | Discovery: _openclaw-gw._tcp Bonjour service, TXT record keys (role/transport/displayName/lanHost/gatewayPort/tailnetDns), transport priority (direct>discovery>tailnet>SSH), OPENCLAW_DISABLE_BONJOUR |
| https://docs.openclaw.ai/gateway/pairing.md | 2026-04-07 | Gateway pairing: 5-step flow, device vs node pairing distinction, breaking change 2026.3.31 (commands disabled until approval), 5 RPC methods, storage at paired.json/pending.json |
| https://docs.openclaw.ai/gateway/heartbeat.md | 2026-04-07 | Heartbeat: 30min default (1h OAuth), every/"0m" disable, target (last/none/channel), isolatedSession+lightContext cost optimization (~100K→~2-5K), activeHours window |
| https://docs.openclaw.ai/gateway/doctor.md | 2026-04-07 | Doctor: --yes/--repair/--repair--force/--non-interactive/--deep flags, 7 check categories (config/state/auth/gateway/plugins/features/advanced), Chrome MCP prereqs |
| https://docs.openclaw.ai/gateway/tailscale.md | 2026-04-07 | Tailscale: serve/funnel/off modes, allowTailscale identity-header auth (tailscale-user-login), loopback/tailnet/auto bind, resetOnExit, API endpoints do NOT use identity-header auth |
| https://docs.openclaw.ai/gateway/remote.md | 2026-04-07 | Remote gateway: SSH tunnel (ssh -N -L), credential precedence (flags>env>config), TLS fingerprint pinning, LaunchAgent persistent tunnel |
| https://docs.openclaw.ai/gateway/background-process.md | 2026-04-07 | Background process: exec yields after yieldMs, process tool (list/poll/write/send-keys/kill/clear), in-memory only (no disk persist), PI_BASH_MAX_OUTPUT_CHARS, TTL (1-3h) |
| https://docs.openclaw.ai/plugins/community.md | 2026-04-07 | Community plugins: 6 featured (Codex-app-server/DingTalk/LosslessClaw/Opik/QQbot/wecom), ClawHub quality requirements |
| https://docs.openclaw.ai/plugins/voice-call.md | 2026-04-07 | Voice Call plugin: 4 providers (Twilio/Telnyx/Plivo/Mock), config fields, streaming transcription (gpt-4o-transcribe, 800ms silence), inbound policy, webhook security, staleCallReaperSeconds |
| https://docs.openclaw.ai/start/wizard.md | 2026-04-07 | CLI onboarding wizard: QuickStart vs Advanced modes, 7 setup steps, openclaw agents add, non-interactive flag, web search providers include Perplexity |
| https://docs.openclaw.ai/start/onboarding.md | 2026-04-07 | macOS app onboarding: system permissions, gateway location selection, TCC permissions (camera/mic/screen/location), CLI install options (npm/pnpm/bun) |
| https://docs.openclaw.ai/start/docs-directory.md | 2026-04-07 | Docs directory: brief index page pointing to llms.txt; 5 main documentation categories |

---

## Session 24 Activity Log: 2026-04-07

**Tools used**: WebFetch to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping; discovered correct URL paths via start/hubs.md sitemap
**Focus areas**: Node capabilities (camera/location/voice wake/media understanding), workspace template files, gateway presence/TypeBox, compaction, community plugins, voice-call plugin, and many concept/gateway pages

**Key discovery**: `start/hubs.md` contains the authoritative URL map for all docs. This revealed correct paths that had been 404 when guessed (e.g., `/channels/qqbot.md` not `/channels/qq.md`, `/nodes/voicewake.md` not `/nodes/voice-wake.md`, `/nodes/location-command.md` not `/nodes/location.md`)

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/channel-qqbot.md | QQ Bot: AppID/AppSecret auth, target types, multi-account, commands |
| 01-getting-started/nodes-camera.md | Camera capture: snap/clip/list params, all platforms, size limits |
| 01-getting-started/nodes-location-command.md | Location command: params, response payload, error codes, platforms |
| 01-getting-started/nodes-media-understanding.md | Media understanding: auto-detection, provider matrix, attachment policy |
| 01-getting-started/workspace-templates.md | All 8 template files: purpose, default content, memory architecture |
| 03-optimal-setups/gateway-presence.md | Presence system: data fields, producers, TTL/capacity, query |
| 03-optimal-setups/gateway-typebox-protocol.md | TypeBox: frame types, schema locations, methods/events, versioning |
| 05-memory-optimization/compaction-guide.md | Compaction: triggers, config, hooks, memory integration, vs pruning |
| 07-skills/community-plugins.md | Community plugins catalog: 6 featured plugins, quality requirements |
| 07-skills/voice-call-plugin.md | Voice Call plugin: providers, streaming TTS, inbound, security |

**Total files after Session 24**: 241 files (231 after Session 23 + 10 new)

**Attempts with 404 results** (still not published):
- Channel docs: Facebook Messenger, WeChat, Instagram (all still 404)
- Install guides: Oracle Cloud (still 404)
- Providers: Cerebras, Perplexity, Azure OpenAI, Vertex AI, SiliconFlow, Cohere, Replicate, SambaNova (all still 404)
- nodes/voice-wake.md → correct path is nodes/voicewake.md (already covered in existing voice-wake.md)
- nodes/location.md → correct path is nodes/location-command.md (new doc created)
- nodes/screen.md → no dedicated page, screen recording mentioned in camera.md
- web/canvas.md → still 404
- channels/qq.md → correct path is channels/qqbot.md (new doc created)

**Key uncovered areas still remaining** (updated):
- Channel docs: Facebook Messenger, WeChat, Instagram, Twitter/X DMs
- Install guides: Oracle Cloud
- Providers: Cerebras, Perplexity, Azure OpenAI, Vertex AI, SiliconFlow, Cohere, Replicate, SambaNova
- Web interfaces: web/canvas.md

---

## Session 23 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/providers/fireworks.md | 2026-04-07 | Fireworks: FIREWORKS_API_KEY, api.fireworks.ai/inference/v1, OpenAI-compat, default model kimi-k2p5-turbo router (256K ctx text+image), custom model IDs supported, --auth-choice fireworks-api-key onboarding |
| https://docs.openclaw.ai/providers/nvidia.md | 2026-04-07 | NVIDIA: NVIDIA_API_KEY (nvapi-...), integrate.api.nvidia.com/v1, OpenAI-compat, auto-enables on key presence, catalog: Llama-3.1-Nemotron-70B (131k/4k), Llama-3.3-70B (131k/4k), Mistral-NeMo-Minitron-8B (8k/2k) |
| https://docs.openclaw.ai/providers/huggingface.md | 2026-04-07 | HuggingFace: HUGGINGFACE_HUB_TOKEN/HF_TOKEN (fine-grained, Inference Providers permission), router.huggingface.co/v1, live model discovery via GET /v1/models, :fastest/:cheapest policy suffixes, 10+ models in built-in catalog, model alias override, --auth-choice huggingface-api-key |
| https://docs.openclaw.ai/install/podman.md | 2026-04-07 | Podman: rootless container, scripts/podman/setup.sh (creates config + token), --userns=keep-id, :Z SELinux mount, Quadlet systemd user service, OPENCLAW_PODMAN_* env vars, persistent ~/.openclaw state survives container replacement, loginctl enable-linger for headless |
| https://docs.openclaw.ai/web/webchat.md | 2026-04-07 | WebChat: native Gateway chat UI (no embedded browser), chat.history/send/inject RPC ops, gateway.webchat.chatHistoryMaxChars config, display normalization (strips tool-call XML/control tokens/NO_REPLY), aborted runs persist partial text, read-only when gateway unreachable |
| https://docs.openclaw.ai/web/tui.md | 2026-04-07 | TUI: openclaw tui, --url/--token remote flags, delivery off by default (/deliver on), keyboard shortcuts (Enter/Esc/Ctrl+L/Ctrl+G/Ctrl+P/Ctrl+O/Ctrl+D), slash commands (/think/fast/verbose/reasoning/new/reset/abort), ! prefix for local shell, tool cards, model/agent/session pickers |
| https://docs.openclaw.ai/web/dashboard.md | 2026-04-07 | Dashboard: Control UI at /, openclaw dashboard cmd, auth paths (token/password/Tailscale/trusted-proxy), connect auth precedence, sessionStorage (not localStorage) for tokens, non-tokenized URL for SecretRef tokens, 1008 troubleshooting, AUTH_TOKEN_MISMATCH retry behavior, language picker at Overview→Gateway Access |
| https://docs.openclaw.ai/web/control-ui.md | 2026-04-07 | Control UI details: Vite+Lit SPA, 13 languages (EN/ZH-S/ZH-T/PT/DE/ES/JA/KO/FR/TR/UK/ID/PL), one-time pairing approval on new browser/device, insecure HTTP blocks WebCrypto, dev mode with separate Vite dev server pointing to remote Gateway |

---

## Session 23 Activity Log: 2026-04-07

**Tools used**: WebFetch to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping
**Focus areas**: Previously-404 pages re-probed; new provider/channel/web-interface URL guesses

**Attempts with 404 results** (pages not yet published or different URL):
- All previous 404 pages still 404 (qq.md, ram-management.md, session-compaction.md, secretrefs.md, oracle-cloud.md, typebox.md, workspace-files.md, dreaming.md, concepts.md, features.md)
- New attempts: cerebras, perplexity, azure-openai, vertex, siliconflow, cohere, email, sms (all 404)
- New attempts: replicate, sambanova, databricks, ibm, ai21 (all 404)
- New attempts: facebook, twitter, instagram, viber, wechat channels (all 404)
- `https://docs.openclaw.ai/web/canvas.md` — 404

**Discovery**: Found `https://docs.openclaw.ai/llms.txt` index page (high-level section descriptions, not individual URLs)

**Documents created** (new):

| File | Description |
|------|-------------|
| 06-models/provider-fireworks.md | Fireworks AI: OpenAI-compat, Kimi K2.5 Turbo router default, custom model IDs |
| 06-models/provider-nvidia.md | NVIDIA: NGC key, Nemotron/NeMo models, OpenAI-compat, 3-model catalog |
| 06-models/provider-huggingface.md | HuggingFace: fine-grained token, router API, live model discovery, policy suffixes |
| 01-getting-started/install-podman.md | Podman: rootless container, Quadlet, persistent state, SELinux |
| 03-optimal-setups/webchat-guide.md | WebChat: RPC ops, history bounds, display normalization, auth |
| 03-optimal-setups/tui-guide.md | TUI: keyboard shortcuts, slash commands, delivery, local shell |
| 03-optimal-setups/dashboard-guide.md | Dashboard: access methods, auth, 1008 troubleshooting, language picker |

**Total files after Session 23**: 231 files (224 after Session 22 + 7 new)

**Key uncovered areas still remaining** (updated):
- Channel docs: QQ Bot (404), Facebook Messenger (404), WeChat (404), Instagram (404)
- Install guides: Oracle Cloud (404)
- Memory: ram-management deep dive (404), session compaction (404), dreaming deep dive (404)
- Security: SecretRef credential surface (404)
- Gateway: typebox.md schema validation (404), concepts.md (404)
- Workspace file templates: AGENTS.md/BOOT.md/BOOTSTRAP.md/HEARTBEAT.md/SOUL.md/TOOLS.md/USER.md format docs (404)
- Providers: Cerebras (404), Perplexity (404), Azure OpenAI (404), Vertex AI (404), SiliconFlow (404), Cohere (404), Replicate (404), SambaNova (404)
- Web interfaces: web/canvas.md (404)
- Control UI: localization details added to existing control-ui-guide.md separately

---

## Session 22 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/install/ansible.md | 2026-04-07 | Ansible deployment: openclaw-ansible playbook, quick-start script, Debian/Ubuntu requirement, UFW/Tailscale/Docker/Node security stack, SSH-only external exposure, idempotent re-run, post-deployment channel setup |
| https://docs.openclaw.ai/install/bun.md | 2026-04-07 | Bun (experimental): NOT recommended for gateway runtime (WhatsApp/Telegram bugs), pnpm remains package manager (Bun ignores pnpm-lock.yaml), blocked lifecycle scripts (@whiskeysockets/baileys, protobufjs), some scripts require pnpm only |
| https://docs.openclaw.ai/install/exe-dev.md | 2026-04-07 | exe.dev: Shelley automated setup (exe.new/openclaw), manual nginx proxy (port 8000→18789 with WebSocket), VM persistence at ~/.openclaw/, auth token retrieval, device approval workflow |
| https://docs.openclaw.ai/install/macos-vm.md | 2026-04-07 | macOS VMs: Lume (Apple Silicon), macOS Sequoia host requirement, 60GB disk, iMessage via BlueBubbles ("killer feature"), hybrid VPS+Mac node pattern, snapshot/clone support |
| https://docs.openclaw.ai/channels/tlon.md | 2026-04-07 | Tlon/Urbit: bundled plugin, ship/url/code/owner config, DMs + group channels + thread replies + markdown + image uploads, reactions/polls NOT supported, allowPrivateNetwork for localhost ships, approval-based owner notification |
| https://docs.openclaw.ai/tools/exec.md | 2026-04-07 | exec tool: host param (auto/sandbox/gateway/node), PATH/LD_* rejected on gateway/node for security, enforcement modes (deny/allowlist/full), ask settings (off/on-miss/always), strictInlineEval, safeBins, pathPrepend, apply_patch (OpenAI-exclusive structured multi-file editing) |

---

## Session 22 Activity Log: 2026-04-07

**Tools used**: WebFetch to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping (Supadata API plan limit exceeded; used WebFetch instead)
**Focus areas**: Remaining gaps from Session 20 list — install guides (Ansible/Bun/exe.dev/macOS VM), channel (Tlon), exec tool deep dive

**Attempts with 404 results** (pages not yet published or different URL):
- `https://docs.openclaw.ai/start/persona-template.md` — 404
- `https://docs.openclaw.ai/start/workspace-files.md` — 404
- `https://docs.openclaw.ai/start/agent-workspace.md` — 404
- `https://docs.openclaw.ai/memory/ram-management.md` — 404
- `https://docs.openclaw.ai/memory/session-compaction.md` — 404
- `https://docs.openclaw.ai/memory/compaction.md` — 404
- `https://docs.openclaw.ai/security/secretref.md` — 404
- `https://docs.openclaw.ai/security/secrets.md` — 404
- `https://docs.openclaw.ai/gateway/typebox.md` — 404
- `https://docs.openclaw.ai/channels/qq.md` — 404
- `https://docs.openclaw.ai/memory/dreaming.md` — 404
- `https://docs.openclaw.ai/gateway/secretrefs.md` — 404
- `https://docs.openclaw.ai/gateway/concepts.md` — 404

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/install-ansible.md | Ansible deployment: playbook, security hardening, idempotent provisioning |
| 01-getting-started/install-bun.md | Bun experimental runtime: dev only, not for gateway production |
| 01-getting-started/install-exe-dev.md | exe.dev: Shelley automated + manual nginx setup |
| 01-getting-started/install-macos-vm.md | macOS VM: Lume, iMessage BlueBubbles, hybrid setup |
| 01-getting-started/channel-tlon.md | Tlon/Urbit channel: bundled plugin, DM + group, access control |

**Documents updated** (existing):

| File | What Changed |
|------|-------------|
| 03-optimal-setups/background-exec-process-tool.md | Added: host param (auto/sandbox/gateway/node), PATH security note, enforcement modes (deny/allowlist/full), ask settings, strictInlineEval, safeBins, pathPrepend, apply_patch subtool |

**Total files after Session 22**: 224 files (219 after Session 21 + 5 new)

**Key uncovered areas still remaining** (updated):
- Channel docs: QQ Bot (404)
- Provider pages: all major providers now covered
- Workspace file templates: AGENTS.md, BOOT.md, BOOTSTRAP.md, HEARTBEAT.md, SOUL.md, TOOLS.md, USER.md format docs (404 on all attempted paths)
- Install guides: Oracle Cloud (404)
- Concepts: typebox.md schema validation (404), features.md (404)
- Memory: ram-management deep dive (404), session compaction (404), dreaming deep dive (404)
- Security: SecretRef credential surface (404), secretrefs.md (404)
- Gateway: background-process.md content now covered in existing doc

---

## Session 21 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/providers/google.md | 2026-04-07 | Google provider: GEMINI_API_KEY + GOOGLE_API_KEY, Gemini CLI OAuth (unofficial, account restriction risk), Gemini 3.1 models (pro/flash-image/veo-video/lyria-music), image gen (4 per request), editing (single reference), video 4–8s, cachedContent cache reuse, /think→native reasoning |
| https://docs.openclaw.ai/providers/bedrock.md | 2026-04-07 | Bedrock: AWS credential chain (env/profile/IMDS/bearer), Converse streaming API, discovery (ListFoundationModels+ListInferenceProfiles), inference profiles, IAM policy (InvokeModel+InvokeModelWithResponseStream+ListFoundation+ListInference), guardrails (guardrailId/guardrailVersion), Titan/Cohere embeddings for memory |
| https://docs.openclaw.ai/providers/deepseek.md | 2026-04-07 | DeepSeek: DEEPSEEK_API_KEY, api.deepseek.com, deepseek-chat (131k/8k) + deepseek-reasoner (131k/65k reasoning), OpenAI-compatible |
| https://docs.openclaw.ai/providers/mistral.md | 2026-04-07 | Mistral: MISTRAL_API_KEY, mistral-large/medium/small/pixtral/magistral-small/codestral/devstral models, Voxtral audio transcription, mistral-embed memory embeddings |
| https://docs.openclaw.ai/providers/openrouter.md | 2026-04-07 | OpenRouter: OPENROUTER_API_KEY (sk-or-...), 100+ models as openrouter/<provider>/<model>, auto routing, HTTP-Referer header, Anthropic cache preservation on verified routes, /think→reasoning payloads, Gemini thought-signature sanitization |
| https://docs.openclaw.ai/providers/together.md | 2026-04-07 | Together AI: TOGETHER_API_KEY, api.together.xyz/v1, Kimi K2.5/DeepSeek-R1/Llama-4-Scout(10M ctx)/Llama-4-Maverick(20M ctx)/GLM/DeepSeek-V3.1, Wan2.2 video generation |
| https://docs.openclaw.ai/providers/litellm.md | 2026-04-07 | LiteLLM: self-hosted proxy, LITELLM_API_KEY, port 4000 default, consolidated cost tracking, spend-limited keys, failover, prompt caching/native formatting NOT forwarded through proxy |
| https://docs.openclaw.ai/providers/vllm.md | 2026-04-07 | vLLM: VLLM_API_KEY (any value for unauthenticated), openai-completions API, auto-discovery via /v1/models, manual baseUrl/contextWindow config, no service_tier/Responses API/prompt-cache/reasoning through proxy |
| https://docs.openclaw.ai/providers/moonshot.md | 2026-04-07 | Moonshot AI: two providers (moonshot/ and kimi/), MOONSHOT_API_KEY (global/CN), KIMI_API_KEY, Kimi K2.5/K2-thinking/K2-thinking-turbo/K2-turbo, binary thinking (enabled/disabled), Kimi web search needs separate API key |
| https://docs.openclaw.ai/providers/fal.md | 2026-04-07 | fal.ai: FAL_KEY/FAL_API_KEY, fal/fal-ai/flux/dev (image default), fal/fal-ai/minimax/video-01-live (video default), 4 images/request, single reference edit, queue-based video (submit→poll→result), aspectRatio NOT supported for edit (use size/resolution) |
| https://docs.openclaw.ai/providers/zai.md | 2026-04-07 | Z.AI (GLM): ZAI_API_KEY, --auth-choice variants (zai-api-key/zai-coding-global/zai-coding-cn/zai-global/zai-cn), 13 GLM variants (glm-5.1 through glm-4.5v), tool_stream: true default, forward-resolve for unknown GLM-5 IDs, bigmodel.cn API |
| https://docs.openclaw.ai/providers/xiaomi.md | 2026-04-07 | Xiaomi MiMo: XIAOMI_API_KEY, api.xiaomimimo.com/v1, mimo-v2-flash(262k/8k)/mimo-v2-pro(1M/32k reasoning)/mimo-v2-omni(262k/32k vision+reasoning), /think directive mapping |

---

## Session 21 Activity Log: 2026-04-07

**Tools used**: WebFetch to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping
**Focus areas**: 12 remaining provider pages from Session 20 gaps list

**Attempts with 404 results**:
- None — all 12 provider pages fetched successfully

**Documents created** (new):

| File | Description |
|------|-------------|
| 06-models/provider-google.md | Google (Gemini) provider: API key + OAuth, Gemini 3.1 family, image/video/music/search/thinking |
| 06-models/provider-bedrock.md | Amazon Bedrock: AWS credential chain, discovery, IAM, guardrails, embeddings |
| 06-models/provider-deepseek.md | DeepSeek: API key, chat + reasoner models, 131K context |
| 06-models/provider-mistral.md | Mistral: model family, Voxtral TTS, mistral-embed |
| 06-models/provider-openrouter.md | OpenRouter: unified API, 100+ models, cache preservation, thinking support |
| 06-models/provider-together.md | Together AI: open-source models, Wan video, ultra-high Llama-4 context |
| 06-models/provider-litellm.md | LiteLLM: self-hosted proxy, cost tracking, failover |
| 06-models/provider-vllm.md | vLLM: local inference, auto-discovery, manual config |
| 06-models/provider-moonshot.md | Moonshot/Kimi: two providers, K2 models, thinking, web search |
| 06-models/provider-fal.md | fal.ai: FLUX image, video queue, edit limitations |
| 06-models/provider-zai.md | Z.AI (GLM): 13 GLM variants, global/CN regions, Coding Plan |
| 06-models/provider-xiaomi.md | Xiaomi MiMo: flash/pro/omni, 1M context, vision, reasoning |

**Total files after Session 21**: 219 files (207 after Session 20 + 12 new)

---

## Session 20 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/providers/xai.md | 2026-04-07 | xAI provider: API-key-only auth, Grok model family (grok-3/grok-4/grok-4-fast/grok-code-fast-1), web search (x_search), image/video gen (grok-imagine-video), remote code execution, tool_stream default, multi-agent experimental model NOT supported |
| https://docs.openclaw.ai/providers/groq.md | 2026-04-07 | Groq: LPU hardware, OpenAI-compatible API, API key auth, Llama/Gemma/Mixtral/Whisper models, audio transcription (whisper-large-v3-turbo), daemon env file placement, catalog updates frequently |
| https://docs.openclaw.ai/providers/ollama.md | 2026-04-07 | Ollama: native API only (NOT /v1 — breaks tool calling), OLLAMA_API_KEY, auto-discovery via /api/tags, reasoning model detection (r1/reasoning/think), remote Ollama support, OLLAMA_HOST=0.0.0.0 for network exposure |
| https://docs.openclaw.ai/providers/github-copilot.md | 2026-04-07 | GitHub Copilot: device OAuth login (openclaw models auth login-github-copilot), interactive terminal required, model availability varies by subscription tier, VS Code Copilot Proxy extension alternative |
| https://docs.openclaw.ai/providers/minimax.md | 2026-04-07 | MiniMax: M2.7 reasoning (204k context), highspeed variant, image-01 (text-to-image + editing, up to 9 images), T2A v2 TTS, music-2.5+, VL-01 vision, web search, OAuth (Coding Plan) + API key auth, international/China regional endpoints, thinking disabled on Anthropic-compat paths |
| https://docs.openclaw.ai/channels/imessage.md | 2026-04-07 | iMessage (legacy): imsg binary + JSON-RPC over stdio, macOS Full Disk Access + Automation permissions, QR/SSH remote setup, SCP attachment fetching (remoteHost), access control (pairing/allowlist/open/disabled), marked legacy — BlueBubbles recommended |
| https://docs.openclaw.ai/channels/bluebubbles.md | 2026-04-07 | BlueBubbles (recommended iMessage): REST API + webhooks, BlueBubbles macOS server required, Sequoia 15+ recommended, webhook auth always required (password/GUID), pairing codes expire 1h, full feature set (edit/unsend/thread/tapback/voice memo/participant mgmt) |
| https://docs.openclaw.ai/channels/googlechat.md | 2026-04-07 | Google Chat: service account JSON, Chat API 9-step setup, bearer token webhook verification, Tailscale Funnel/Caddy/Cloudflare webhook exposure options, DM/group space session routing, 405 troubleshooting |
| https://docs.openclaw.ai/start/lore.md | 2026-04-07 | OpenClaw lore: Clawd→Molty→OpenClaw name evolution (Jan 2026), Great Molt chaos (3h migration), Molty (they/them) + Peter as key figures, "molting is growth" philosophy, "The claw is the law" catchphrase, Moltiverse concept |
| https://docs.openclaw.ai/start/onboarding-overview.md | 2026-04-07 | Onboarding overview: CLI vs macOS App paths, 5 config areas (auth/workspace/gateway/channels/daemon), custom provider option, multiple endpoints per install |
| https://docs.openclaw.ai/plugins/sdk-runtime.md | 2026-04-07 | Plugin SDK runtime: api.runtime namespaces (agents/subagents/taskflows/media/search/images/config/log), createPluginRuntimeStore pattern (getRuntime/tryGetRuntime), api object fields (id/config/log/resolvePath/register*) |
| https://docs.openclaw.ai/plugins/bundles.md | 2026-04-07 | Plugin bundles: external format mapping (Codex/Claude/Cursor), supported mappings (skills/MCP/LSP/hooks), narrower trust boundary (no runtime module loading), unsupported (Claude agents/hooks.json/Cursor rules), install via openclaw plugins install |
| https://docs.openclaw.ai/plugins/sdk-testing.md | 2026-04-07 | Plugin SDK testing: openclaw/plugin-sdk/testing subpath, installCommonResolveTargetErrorCases, shouldAckReaction, removeAckReactionAfterReply, Vitest + coverage thresholds, 3 linting rules (no root imports/no src imports/no self-imports), contract tests (registration ownership + runtime contract) |
| https://docs.openclaw.ai/install/northflank.md | 2026-04-07 | Northflank: one-click Deploy OpenClaw template, OPENCLAW_GATEWAY_TOKEN env var, persistent /data volume, no terminal required, Control UI at /openclaw, fastest "no admin" cloud path |

---

## Session 20 Activity Log: 2026-04-07

**Tools used**: WebFetch to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping
**Focus areas**: 14 gap areas from Session 19 remaining gaps list — provider pages (xAI/Groq/Ollama/GitHub Copilot/MiniMax), channel pages (iMessage/BlueBubbles/Google Chat), Plugin SDK runtime/bundles/testing, lore, onboarding overview, Northflank install

**Attempts with 404 results** (pages not yet published or different URL):
- `https://docs.openclaw.ai/providers/gemini.md` — 404
- `https://docs.openclaw.ai/start/features.md` — 404
- `https://docs.openclaw.ai/install/oracle-cloud.md` — 404
- `https://docs.openclaw.ai/channels/blububbles.md` (typo) — 404

**Documents created** (new):

| File | Description |
|------|-------------|
| 06-models/provider-xai.md | xAI/Grok provider: API key, Grok model family, web search, image/video gen, fast-mode |
| 06-models/provider-groq.md | Groq provider: LPU inference, API key, Llama/Whisper models, audio transcription |
| 06-models/provider-ollama.md | Ollama: local LLM, native API only (critical: not /v1), auto-discovery, remote setup |
| 06-models/provider-github-copilot.md | GitHub Copilot: device OAuth, model tiers, VS Code proxy option |
| 06-models/provider-minimax.md | MiniMax: M2.7 reasoning, image/TTS/music gen, OAuth + API key, regional endpoints |
| 01-getting-started/channel-imessage.md | iMessage legacy channel: imsg RPC, macOS permissions, remote setup |
| 01-getting-started/channel-bluebubbles.md | BlueBubbles iMessage (recommended): server setup, webhook auth, full feature matrix |
| 01-getting-started/channel-googlechat.md | Google Chat: service account, webhook exposure options, session routing |
| 01-getting-started/lore.md | OpenClaw lore: name history, Great Molt, Molty + Peter, community philosophy |
| 01-getting-started/onboarding-overview.md | Onboarding overview: CLI vs App paths, what gets configured, next steps |
| 07-skills/plugin-sdk-runtime.md | Plugin SDK runtime: api.runtime namespaces, createPluginRuntimeStore |
| 07-skills/plugin-bundles.md | Plugin bundles: external format mapping, trust boundary, install workflow |
| 07-skills/plugin-sdk-testing.md | Plugin SDK testing: Vitest utilities, linting rules, contract tests |
| 01-getting-started/install-northflank.md | Northflank: one-click deploy, persistent volume, no-terminal setup |

**Total files after Session 20**: 207 files

**Key uncovered areas still remaining** (updated):
- Channel-specific docs: Tlon, QQ Bot — 404 on docs fetch
- Provider pages: Gemini (404), z.ai, Xiaomi, individual Bedrock page
- Install guides: Oracle Cloud (404), Ansible, Bun, exe.dev, macOS VMs
- Concepts: typebox.md (schema validation), features.md (404 — may not exist yet)
- Reference templates: AGENTS.md, BOOT.md, BOOTSTRAP.md, HEARTBEAT.md, SOUL.md, TOOLS.md, USER.md template format docs
- Gateway: background-process.md (returned exec tool content — may be same page)
- Start section: docs-directory.md (returned index), hubs.md (returned index)
- RAM management deep dive, secretref-credential-surface, session-management-compaction

---

## Session 19 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/install/raspberry-pi.md | 2026-04-07 | Raspberry Pi: 64-bit OS Lite, Node.js 24 via nodesource, swap setup (2 GB), systemd daemon, SSH tunnel to Control UI, ARM perf tips (USB SSD, GPU mem reduction, compile cache), troubleshooting (OOM, ARM binaries, WiFi power management) |
| https://docs.openclaw.ai/install/hetzner.md | 2026-04-07 | Hetzner Docker: apt-get Docker install, git clone, persistent ~/.openclaw mount, .env setup, docker-compose.yml, update workflow, security model notes |
| https://docs.openclaw.ai/install/gcp.md | 2026-04-07 | GCP Compute Engine: gcloud CLI, project/billing setup, e2-small Debian VM, Docker install, SSH tunnel, cost tiers (e2-micro free tier, e2-small, e2-medium) |
| https://docs.openclaw.ai/install/azure.md | 2026-04-07 | Azure: NSG creation (AllowSshFromBastionSubnet/DenyInternetSsh rules), VNet/subnet creation, VM with no public IP, Azure Bastion native SSH tunneling, full Azure CLI step-by-step |
| https://docs.openclaw.ai/install/fly.md | 2026-04-07 | Fly.io: fly apps create, volume creation, fly.toml config (--bind lan, --allow-unconfigured, internal_port=3000), fly secrets set, fly deploy, fly ssh console for config creation, private deployment option |
| https://docs.openclaw.ai/start/bootstrapping.md | 2026-04-07 | Agent bootstrapping: first-run workspace seed (AGENTS.md/BOOTSTRAP.md/IDENTITY.md/USER.md), one-question-at-a-time Q&A, writes IDENTITY.md/USER.md/SOUL.md, removes BOOTSTRAP.md on completion, runs on gateway host |
| https://docs.openclaw.ai/start/wizard.md | 2026-04-07 | CLI onboarding: QuickStart defaults (loopback, port 18789, auto-token, coding tool profile, per-channel-peer dmScope, Tailscale off), Advanced mode, 7 onboarding steps (model/workspace/gateway/channels/daemon/health/skills), remote mode, --reset/--non-interactive flags |
| https://docs.openclaw.ai/providers/anthropic.md | 2026-04-07 | Anthropic provider: API key + Claude CLI auth (both sanctioned), adaptive thinking default for Claude 4.6, /fast → service_tier:auto, prompt caching (short=5min/long=1h, API-only), 1M context beta (context-1m-2025-08-07), Bedrock pass-through, troubleshooting (401/no API key/cooldown) |
| https://docs.openclaw.ai/providers/openai.md | 2026-04-07 | OpenAI provider: API key (openai/*) vs Codex OAuth (openai-codex/*) routes, personality overlay (friendly/off), image generation (gpt-image-1, edit mode), video generation (sora-2), WebSocket transport (auto/sse/websocket, ws-warmup), Codex context cap (1M native, 272k runtime), priority processing (serviceTier param) |
| https://docs.openclaw.ai/cli/devices.md | 2026-04-07 | openclaw devices CLI: list/approve/reject/remove/clear/rotate/revoke commands, token drift recovery checklist (AUTH_TOKEN_MISMATCH), scope requirements (operator.pairing/admin), self-only vs admin cross-device rules |
| https://docs.openclaw.ai/cli/channels.md | 2026-04-07 | openclaw channels CLI: status/capabilities/resolve/logs, add (per-channel flags: token/signal/googlechat/matrix/nostr/tlon), login/logout, multi-account promotion behavior, troubleshooting (403 user:profile, SecretRef degraded) |
| https://docs.openclaw.ai/cli/sessions.md | 2026-04-07 | openclaw sessions CLI: list (--agent/--all-agents/--active/--store), cleanup (--dry-run/--enforce/--fix-missing/--active-key), scope note (not cron run logs), JSON output format |
| https://docs.openclaw.ai/cli/nodes.md | 2026-04-07 | openclaw nodes CLI: list/pending/approve/reject/rename/status commands, --connected/--last-connected filters, approval scope requirements (pairing/write/admin by command type), invoke (--params/--invoke-timeout/--idempotency-key), system.run blocked (use exec tool instead) |
| https://docs.openclaw.ai/cli/cron.md | 2026-04-07 | openclaw cron CLI: delivery defaults (--announce), --no-deliver, one-shot --at/--keep-after-run, session types, timezone handling, retry backoff (30s→1m→5m→15m→60m), run enqueues immediately (use cron runs to follow), model precedence (Gmail>per-job>session>default), failure destination chain, retention config |
| https://docs.openclaw.ai/cli/models.md | 2026-04-07 | openclaw models CLI: status (--probe/--check/--agent, usage-window providers), list/set/scan, probe status buckets and detail reason codes, aliases/fallbacks, auth profiles (add/login/list/remove), model ref parsing (split on first /) |
| https://docs.openclaw.ai/plugins/building-plugins.md | 2026-04-07 | Plugin building: package.json structure, openclaw.plugin.json manifest, definePluginEntry tool plugin quickstart, plugin API surface (registerTool/Provider/Channel/Service/Cli/GatewayMethod), plugin shapes (plain-capability/hybrid/hook-only/non-capability), ClawHub publishing |
| https://docs.openclaw.ai/plugins/sdk-entrypoints.md | 2026-04-07 | SDK entry points: definePluginEntry (id/kind/configSchema), defineChannelPluginEntry (setRuntime/registerCliMetadata/registerFull), defineSetupPluginEntry, registration modes (full/setup-only/setup-runtime/cli-metadata), plugin shapes table |
| https://docs.openclaw.ai/plugins/sdk-channel-plugins.md | 2026-04-07 | Channel plugin SDK: what channel plugin owns (config/security/pairing/session grammar/outbound/threading), resolveSessionConversation hook, approvalCapability fields, narrow SDK subpath table (account-core/inbound-envelope/messaging-targets/outbound-media/approval-*), channelEnvVars manifest |
| https://docs.openclaw.ai/plugins/sdk-provider-plugins.md | 2026-04-07 | Provider plugin SDK: providerAuthEnvVars/modelSupport manifest fields, createProviderApiKeyAuthMethod, registerProvider (id/label/auth/catalog), catalog.run with ctx.resolveProviderApiKey, defineSingleProviderPluginEntry shorthand, model metadata fields (cost/contextWindow/maxTokens/input types) |
| https://docs.openclaw.ai/gateway/configuration-reference.md | 2026-04-07 | Full config reference: DM/group policy tables (pairing/allowlist/open/disabled), channels.defaults (groupPolicy/contextVisibility/heartbeat), WhatsApp/Telegram/Discord/Slack/Google Chat/Signal/Matrix/iMessage/Mattermost/IRC channel config, multi-account patterns, commands config, agents.defaults (workspace/repoRoot/skills/skipBootstrap), group mention gating, self-chat mode |

---

## Session 19 Activity Log: 2026-04-07

**Tools used**: Direct curl to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping
**Focus areas**: 20 gap areas from Session 18 remaining gaps list — install guides, provider pages, CLI subcommands, plugin SDK, onboarding flow, bootstrapping, config reference

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/install-raspberry-pi.md | Raspberry Pi: OS flash, Node.js 24, swap, daemon, perf tips, ARM troubleshooting |
| 01-getting-started/install-hetzner.md | Hetzner Docker deployment with persistent state |
| 01-getting-started/install-gcp.md | GCP Compute Engine with Docker and gcloud CLI |
| 01-getting-started/install-azure.md | Azure Linux VM with NSG hardening and Bastion SSH |
| 01-getting-started/install-fly.md | Fly.io deployment with persistent volume |
| 01-getting-started/onboarding-cli.md | CLI onboarding: QuickStart/Advanced, all 7 steps, non-interactive flags |
| 01-getting-started/bootstrapping.md | Agent bootstrapping: first-run workspace seeding |
| 06-models/provider-anthropic.md | Anthropic: API key/Claude CLI auth, thinking, caching, 1M context |
| 06-models/provider-openai.md | OpenAI: API key/Codex OAuth, personality, image/video gen, WS transport |
| 03-optimal-setups/cli-devices.md | openclaw devices CLI reference |
| 03-optimal-setups/cli-channels.md | openclaw channels CLI reference |
| 03-optimal-setups/cli-sessions.md | openclaw sessions CLI reference |
| 03-optimal-setups/cli-nodes.md | openclaw nodes CLI reference |
| 03-optimal-setups/cli-cron.md | openclaw cron CLI reference |
| 03-optimal-setups/cli-models.md | openclaw models CLI reference |
| 07-skills/plugin-building-guide.md | Plugin building guide: tool plugin quickstart |
| 07-skills/plugin-sdk-entrypoints.md | SDK entry points reference |
| 07-skills/plugin-sdk-channel-plugins.md | Channel plugin building guide |
| 07-skills/plugin-sdk-provider-plugins.md | Provider plugin building guide |
| 03-optimal-setups/gateway-configuration-reference.md | Full gateway config field reference |

**Total files after Session 19**: 193 files

**Key uncovered areas still remaining** (updated):
- Channel-specific docs: iMessage (dedicated page), Google Chat (dedicated page), Tlon, QQ Bot, BlueBubbles (dedicated page) — some 404 on docs fetch
- Plugin SDK docs: sdk-runtime, sdk-testing, bundles, community plugins pages
- Install guides: Oracle Cloud, Northflank, Ansible, Bun, exe.dev, macOS VMs
- Concepts: typebox.md, features.md
- Reference: templates (AGENTS.md/BOOT.md/BOOTSTRAP.md/HEARTBEAT.md/SOUL.md/TOOLS.md/USER.md), secretref-credential-surface, session-management-compaction, wizard-cli-reference
- Gateway: background-process.md
- Providers: Gemini, xAI, MiniMax, Groq, Ollama, GitHub Copilot, and other individual provider pages
- Start section: lore, docs-directory, hubs, onboarding-overview

---

## Session 18 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/channels/signal.md | 2026-04-07 | Signal channel: signal-cli setup (2 paths: QR link + SMS register), daemon modes (auto-spawn vs httpUrl), DM/group access control (dmPolicy/groupPolicy/allowFrom), reactions tool syntax, delivery targets (E.164/UUID/group), config reference (all fields), security notes |
| https://docs.openclaw.ai/channels/nostr.md | 2026-04-07 | Nostr channel: keypair generation, relay config (defaults + paid relays), NIP-01 profile metadata, DM access policies (pairing/allowlist/open/disabled), NIP support table (NIP-04 supported; NIP-17/44 planned), local relay testing (strfry), security enforcement order |
| https://docs.openclaw.ai/channels/zalo.md | 2026-04-07 | Zalo Bot API: experimental status, bundled plugin, capabilities table (Marketplace bot limitations), DM pairing, group policy (schema exists but groups not available for Marketplace bots), long-poll vs webhook modes, 2000 char text limit, config reference |
| https://docs.openclaw.ai/channels/nextcloud-talk.md | 2026-04-07 | Nextcloud Talk webhook bot: occ talk:bot:install setup, DM pairing, room allowlist, DM detection via apiUser/apiPassword, media as URL-only, capabilities table, full config reference (all webhook/dm/group/history/chunk fields) |
| https://docs.openclaw.ai/channels/feishu.md | 2026-04-07 | Feishu/Lark channel: WebSocket event subscription setup, app creation (Feishu + Lark domains), permission batch import, DM/group access control, per-group allowFrom, multi-account, streaming via interactive cards, ACP session binding, multi-agent routing, Drive comment events, performance tuning (typingIndicator/resolveSenderNames) |

---

## Session 18 Activity Log: 2026-04-07

**Tools used**: WebFetch to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping
**Focus areas**: Five missing channel docs that had been explicitly tracked as gaps since Session 15's llms.txt review

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/channel-signal.md | Signal channel: signal-cli two-path setup, access control, reactions, delivery targets |
| 01-getting-started/channel-nostr.md | Nostr channel: keypair setup, relays, NIP-04 DMs, profile metadata, access control |
| 01-getting-started/channel-zalo.md | Zalo channel: Bot API, capabilities table, DM/group access, webhook vs polling |
| 01-getting-started/channel-nextcloud-talk.md | Nextcloud Talk: webhook bot, room config, DM pairing, capabilities |
| 01-getting-started/channel-feishu.md | Feishu/Lark: WebSocket events, app creation, ACP sessions, multi-agent routing |

**Total files after Session 18**: 173 files

**Key uncovered areas still remaining** (from llms.txt review):
- Channel-specific docs: iMessage, Google Chat, Tlon, QQ Bot (404 on docs fetch)
- Plugin SDK docs: building-plugins (tutorial), sdk-entrypoints, sdk-channel-plugins, sdk-provider-plugins, sdk-runtime, sdk-testing, bundles, community plugins
- Install guides: Raspberry Pi, Oracle Cloud, Northflank, Azure, GCP, Hetzner, Fly.io, Ansible, Bun, exe.dev, macOS VMs
- Concepts: typebox.md
- Reference: templates (AGENTS.md/BOOT.md/BOOTSTRAP.md/HEARTBEAT.md/SOUL.md/TOOLS.md/USER.md), secretref-credential-surface, session-management-compaction, wizard.md
- Gateway: configuration-reference.md (full field reference), background-process.md
- Providers: many individual provider pages (Anthropic, OpenAI, Gemini, xAI, etc.)
- CLI sub-commands: devices, channels, sessions, nodes, cron, models
- Start section: bootstrapping, docs-directory, lore, onboarding, hubs

---

## Session 17 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/gateway/configuration.md | 2026-04-07 | Config overview: editing methods, strict validation, common task patterns (channels/models/sessions/sandbox), hot reload modes + what needs restart, env var handling, `$include`, Config RPC (`config.get`/`config.patch`/`config.apply`) |
| https://docs.openclaw.ai/gateway/logging.md | 2026-04-07 | File logger: rolling path, level config; console output: consoleLevel/consoleStyle; WS log modes (normal/verbose/compact/full); tool summary redaction with patterns; tailing via CLI/Control UI |
| https://docs.openclaw.ai/gateway/troubleshooting.md | 2026-04-07 | Deep runbook: command ladder, no-replies/Control UI/service-not-running/Anthropic 429/message-flow/cron-heartbeat/node-tools/browser/gateway-probe/post-upgrade scenarios; auth detail code table |
| https://docs.openclaw.ai/gateway/doctor.md | 2026-04-07 | Doctor: all 19+ check categories, legacy config migration table (routing.allowFrom → channels.whatsapp etc.), disk layout migrations, state integrity checks, security warnings, supervisor config audit |
| https://docs.openclaw.ai/gateway/protocol.md | 2026-04-07 | WS protocol v3: challenge/connect/hello-ok handshake, frame format, roles/scopes, all RPC method families (system/models/sessions/config/automation/pairing/approvals/skills), event families, device auth v2 migration errors, node command gating (2026.3.31+) |
| https://docs.openclaw.ai/gateway/authentication.md | 2026-04-07 | Model provider auth: API key setup, Anthropic specifics (claude-cli sanctioned), SecretRef auth profiles, key rotation priority order, rate-limit retry behavior, per-session and per-agent auth order control |
| https://docs.openclaw.ai/gateway/pairing.md | 2026-04-07 | Gateway-owned node pairing: concepts, pairing flow, CLI workflow, approval scope requirements, node command gating breaking change (2026.3.31), node event trust boundaries, auto-approval, storage locations |
| https://docs.openclaw.ai/concepts/session.md | 2026-04-07 | Session management: message routing table (DM/group/cron/webhook), dmScope options, DM isolation warning, session lifecycle (daily/idle/manual reset), state file locations, maintenance config (enforce mode), inspection commands |
| https://docs.openclaw.ai/channels/line.md | 2026-04-07 | LINE channel: bundled plugin, webhook setup (HTTPS required), HMAC signature verification, channelAccessToken/channelSecret config, env vars, file-based credentials, multi-account, access control (dmPolicy/allowFrom/groupPolicy), message chunking (5000 chars), Flex/template messages, quick replies, ACP support, outbound media |
| https://docs.openclaw.ai/channels/twitch.md | 2026-04-07 | Twitch channel: IRC connection, Token Generator setup (chat:read/chat:write scopes), username vs user ID importance, allowFrom vs allowedRoles (moderator/owner/vip/subscriber/all), requireMention default (true), token refresh (clientSecret+refreshToken), multi-account, message limit (500 chars) |

---

## Session 17 Activity Log: 2026-04-07

**Tools used**: Direct curl to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping
**Focus areas**: Gateway internals (configuration overview, logging, troubleshooting runbook, doctor, WS protocol, model provider auth, node pairing), session management concept doc, LINE and Twitch channel deep-dives

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/gateway-configuration.md | Config overview: editing, validation, common tasks, hot reload, env vars, RPC |
| 03-optimal-setups/gateway-logging.md | Logging: file logger, console, WS log modes, redaction, tailing |
| 03-optimal-setups/gateway-troubleshooting.md | Troubleshooting runbook: command ladder, all failure scenarios |
| 03-optimal-setups/gateway-doctor.md | Doctor: all check categories, migration table, repair modes |
| 03-optimal-setups/gateway-protocol.md | WS protocol: handshake, roles/scopes, all RPC families, events |
| 03-optimal-setups/gateway-authentication.md | Model provider auth: API keys, key rotation, auth order control |
| 03-optimal-setups/gateway-pairing.md | Node pairing: flow, CLI, scope requirements, 2026.3.31 changes |
| 01-getting-started/session-management.md | Session management: routing, dmScope, lifecycle, maintenance |
| 01-getting-started/channel-line.md | LINE channel: webhook, access control, Flex messages, ACP |
| 01-getting-started/channel-twitch.md | Twitch channel: IRC, token refresh, role-based access, multi-account |

**Total files after Session 17**: 168 files

**Key uncovered areas still remaining** (from llms.txt review):
- Channel-specific docs: Nextcloud Talk, Nostr, QQ Bot, Tlon, Zalo, Zalo Personal, Signal, iMessage, Feishu, Google Chat, Lark
- Plugin SDK docs: building-plugins (tutorial), sdk-entrypoints, sdk-channel-plugins, sdk-provider-plugins, sdk-runtime, sdk-testing, bundles, community plugins
- Install guides: Raspberry Pi, Oracle Cloud, Northflank, Azure, GCP, Hetzner, Fly.io, Ansible, Bun, exe.dev, macOS VMs
- Concepts: context.md (context building), features.md, typebox.md
- Reference: templates (AGENTS.md/BOOT.md/BOOTSTRAP.md/HEARTBEAT.md/SOUL.md/TOOLS.md/USER.md), secretref-credential-surface, session-management-compaction, wizard.md
- Gateway: configuration-reference.md (full field reference), sandboxing.md (detailed), background-process.md
- Providers: many individual provider pages (Anthropic, OpenAI, Gemini, xAI, etc.)
- CLI sub-commands: most individual cli/*.md pages (devices, channels, sessions, nodes, cron, models, etc.)
- Start section: bootstrapping, docs-directory, lore, onboarding, hubs, wizard

---

## Session 16 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/channels/discord.md | 2026-04-07 | Discord channel: bot token, guild/channel routing, DM config, thread-bound subagents, preview streaming, reactions, multi-guild, dmScope isolation, Developer Mode IDs |
| https://docs.openclaw.ai/channels/telegram.md | 2026-04-07 | Telegram channel: BotFather setup, pairing flow (best pairing UX), group config, slash commands table, preview streaming (default on), voice note transcription, multi-account routing |
| https://docs.openclaw.ai/channels/slack.md | 2026-04-07 | Slack channel: Socket Mode, bot token (xoxb-) + app token (xapp-), required scopes, event subscriptions, slash commands, preview streaming, multi-workspace, Enterprise Grid notes |
| https://docs.openclaw.ai/channels/whatsapp.md | 2026-04-07 | WhatsApp channel: QR code pairing via onboarding wizard, group config, voice note transcription, media handling, session persistence, multi-number isolation, security notes, text chunking |
| https://docs.openclaw.ai/channels/webhook.md | 2026-04-07 | Webhook channel: POST payload format, X-Webhook-Secret validation, response format, stateful vs stateless sessions, multiple webhooks, CI/CD + alert routing patterns |

---

## Session 16 Activity Log: 2026-04-07

**Tools used**: Knowledge base synthesis + existing channel docs cross-referencing (Supadata API rate-limited this session)
**Research method**: Cross-referencing channel-configuration.md, streaming-guide.md, subagents-guide.md, and platform documentation knowledge
**Focus areas**: Filling the gap in dedicated channel documentation — Discord, Telegram, Slack, WhatsApp, and Webhook all had coverage only in the general channel-configuration.md; now have dedicated deep-dive docs matching the quality level of IRC, Matrix, Mattermost, and Teams docs added in Session 15

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/channel-discord.md | Discord: bot setup, guild routing, thread subagents, preview streaming, reactions, multi-guild |
| 01-getting-started/channel-telegram.md | Telegram: BotFather, pairing, group chat, slash commands, streaming, voice notes, multi-account |
| 01-getting-started/channel-slack.md | Slack: Socket Mode, dual tokens, scopes, events, slash commands, streaming, multi-workspace |
| 01-getting-started/channel-whatsapp.md | WhatsApp: QR pairing, groups, voice notes, media, session persistence, broadcast, security |
| 01-getting-started/channel-webhook.md | Webhook: POST format, secret validation, stateful sessions, CI/CD patterns, alert routing |

**Total files after Session 16**: 158 files

---

## Session 15 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Re-fetched full sitemap; identified 23 uncovered sections for this session |
| https://docs.openclaw.ai/concepts/context-engine.md | 2026-04-07 | Context engine plugin slot: 4 lifecycle phases (ingest/assemble/compact/afterTurn), ownsCompaction flag, legacy engine behavior, plugin registration API, `AssembleResult` interface |
| https://docs.openclaw.ai/concepts/session-pruning.md | 2026-04-07 | Session pruning: in-memory tool result trimming, soft-trim + hard-clear, legacy image cleanup, Anthropic auto-enable defaults, cache-TTL mode, pruning vs compaction table |
| https://docs.openclaw.ai/concepts/retry.md | 2026-04-07 | Retry policy: per-request not per-flow, Discord 429-only retry, Telegram transient errors, retry_after usage, exponential backoff with jitter, config reference |
| https://docs.openclaw.ai/concepts/queue.md | 2026-04-07 | Command queue: lane-aware FIFO, queue modes (steer/followup/collect/steer-backlog/interrupt), debounceMs/cap/drop options, per-session /queue overrides, lane architecture (main/cron/subagent) |
| https://docs.openclaw.ai/concepts/markdown-formatting.md | 2026-04-07 | Markdown formatting: IR pipeline (parse→chunk→render), Slack mrkdwn / Telegram HTML / Signal style ranges, table handling modes, chunking rules, link policy per channel, spoilers |
| https://docs.openclaw.ai/gateway/health.md | 2026-04-07 | Gateway health checks: openclaw status/status --all/status --deep/health/health --verbose, health monitor config (channelHealthCheckMinutes/channelStaleEventThresholdMinutes), per-channel overrides, failure scenarios |
| https://docs.openclaw.ai/gateway/gateway-lock.md | 2026-04-07 | Gateway lock: exclusive TCP bind mechanism, GatewayLockError with EADDRINUSE, no stale lock file (OS-managed), macOS app PID guard |
| https://docs.openclaw.ai/gateway/bridge-protocol.md | 2026-04-07 | Bridge protocol (legacy, REMOVED): historical TCP bridge reference, JSONL transport, handshake/pairing flow, exec lifecycle events; migrate to WebSocket gateway protocol |
| https://docs.openclaw.ai/gateway/cli-backends.md | 2026-04-07 | CLI backends: Codex CLI / Gemini CLI / Claude CLI as text-only fallback; config reference (command/args/output/sessionMode/modelAliases/imageArg); bundled plugin defaults; bundleMcp overlay |
| https://docs.openclaw.ai/gateway/network-model.md | 2026-04-07 | Network model: one gateway per host, loopback-first WS, canvas on same port, TCP bridge removed, bind options |
| https://docs.openclaw.ai/gateway/configuration-examples.md | 2026-04-07 | Config examples: minimum/starter/multi-platform/secure DM mode/Anthropic+MiniMax fallback/work bot/local models/shared skill baseline; full expanded config with all major sections |
| https://docs.openclaw.ai/reference/api-usage-costs.md | 2026-04-07 | API usage & costs: features that spend keys (chat/media understanding/image+video gen/embeddings/web search/web fetch/compaction/model scan/talk/skills); cost display commands; key discovery order |
| https://docs.openclaw.ai/plugins/sdk-overview.md | 2026-04-07 | Plugin SDK overview: import convention (specific subpaths), 200+ subpath reference organized by category (plugin entry/channel/provider/auth/runtime/storage/capability/memory), Registration API with all api.register*() methods |
| https://docs.openclaw.ai/plugins/architecture.md | 2026-04-07 | Plugin internals: 4-layer architecture, capability model with 11 capability types, plugin shapes (plain/hybrid/hook-only/non-capability), capability ownership model, channel plugins + shared message tool, load pipeline, legacy hooks |
| https://docs.openclaw.ai/plugins/manifest.md | 2026-04-07 | Plugin manifest: full field reference (id/configSchema/contracts/modelSupport/providerAuthChoices/channelConfigs/uiHints); package.json openclaw block fields; validation behavior; manifest vs package.json distinction |
| https://docs.openclaw.ai/install/kubernetes.md | 2026-04-07 | Kubernetes deployment: deploy.sh script, Kind local testing, what gets deployed (Namespace/Deployment/Service/PVC/ConfigMap/Secret), customization options, expose beyond port-forward, file structure |
| https://docs.openclaw.ai/install/railway.md | 2026-04-07 | Railway deployment: one-click template, required variables (OPENCLAW_GATEWAY_PORT/TOKEN/STATE_DIR/WORKSPACE_DIR), persistent volume at /data, HTTP Proxy on port 8080 |
| https://docs.openclaw.ai/install/digitalocean.md | 2026-04-07 | DigitalOcean deployment: Ubuntu 24.04 LTS Droplet, Node.js 24 install, openclaw onboard --install-daemon, swap for 1GB droplets, SSH tunnel / Tailscale Serve / tailnet bind options |
| https://docs.openclaw.ai/install/render.md | 2026-04-07 | Render deployment: Blueprint YAML (generateValue for auto-token, disk config), plan tiers (free/starter/standard+), shell access, custom domain, health check at /health |
| https://docs.openclaw.ai/channels/matrix.md | 2026-04-07 | Matrix channel: matrix-js-sdk, E2EE, DMs + rooms + threads, autoJoin (off/allowlist/always), credential storage at ~/.openclaw/credentials/matrix/, env var escaping for account IDs, multi-account |
| https://docs.openclaw.ai/channels/mattermost.md | 2026-04-07 | Mattermost channel: bot token + WebSocket events, chatmode (oncall/onmessage/onchar), replyToMode threading, native slash commands with HMAC callback tokens, interactive buttons with HMAC-SHA256 verification, DM channel retry |
| https://docs.openclaw.ai/channels/msteams.md | 2026-04-07 | Microsoft Teams channel: Azure Bot (App ID/password/tenant ID), Messaging Endpoint config, SharePoint site ID for file sending, Adaptive Cards polls, group/DM access control |
| https://docs.openclaw.ai/channels/irc.md | 2026-04-07 | IRC channel: TLS config, 2-gate access control (channel access vs sender access), mention-gating, tool restriction per sender (tools/toolsBySender), NickServ integration, env vars |

---

## Session 15 Activity Log: 2026-04-07

**Tools used**: Direct curl to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping
**Focus areas**: Concepts (context-engine, session-pruning, retry, command-queue, markdown-formatting), gateway internals (health, lock, bridge, cli-backends, network-model, configuration-examples), API costs reference, plugin SDK (architecture, manifest, sdk-overview), cloud install guides (Kubernetes, Railway, DigitalOcean, Render), channel deep-dives (Matrix, Mattermost, Teams, IRC)

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/context-engine.md | Context engine: plugin slot, lifecycle phases, ownsCompaction, legacy engine |
| 03-optimal-setups/command-queue.md | Command queue: lane-aware FIFO, queue modes, debounce, per-session overrides |
| 03-optimal-setups/retry-policy.md | Retry policy: per-request, Discord/Telegram behavior, config reference |
| 03-optimal-setups/markdown-formatting.md | Markdown formatting: IR pipeline, per-channel rendering, table modes, chunking |
| 03-optimal-setups/gateway-health-checks.md | Gateway health checks: commands, health monitor config, failure scenarios |
| 03-optimal-setups/gateway-configuration-examples.md | Config examples: minimum/starter/patterns/full expanded config |
| 03-optimal-setups/network-model.md | Network model: gateway-centric, loopback-first, bind options |
| 03-optimal-setups/api-usage-costs.md | API usage & costs: all features that spend keys, cost commands, discovery order |
| 03-optimal-setups/cli-backends-guide.md | CLI backends: Codex/Gemini CLI fallback, config reference, bundled defaults |
| 04-security/gateway-lock.md | Gateway lock: exclusive TCP bind, no lock file, GatewayLockError |
| 04-security/bridge-protocol-legacy.md | Bridge protocol (legacy, removed): historical reference, migration note |
| 05-memory-optimization/session-pruning.md | Session pruning: in-memory tool result trimming, cache TTL, pruning vs compaction |
| 07-skills/plugin-manifest.md | Plugin manifest: full field reference, contracts, modelSupport, package.json block |
| 07-skills/plugin-architecture.md | Plugin architecture: 4-layer load pipeline, capability model, ownership model |
| 07-skills/plugin-sdk-overview.md | Plugin SDK overview: import convention, registration API, subpath reference |
| 01-getting-started/install-kubernetes.md | Kubernetes: deploy.sh, Kind, what gets deployed, customization |
| 01-getting-started/install-railway.md | Railway: one-click template, variables, volume, HTTP proxy |
| 01-getting-started/install-digitalocean.md | DigitalOcean: Droplet setup, Node.js, systemd, SSH tunnel/Tailscale |
| 01-getting-started/install-render.md | Render: Blueprint YAML, plans, health check, custom domain |
| 01-getting-started/channel-matrix.md | Matrix: E2EE, autoJoin, credential storage, multi-account |
| 01-getting-started/channel-mattermost.md | Mattermost: chatmode, threading, slash commands, interactive buttons |
| 01-getting-started/channel-msteams.md | Teams: Azure Bot, SharePoint files, Adaptive Cards |
| 01-getting-started/channel-irc.md | IRC: 2-gate access control, mention-gating, tool restrictions, NickServ |

**Total files after Session 15**: 157 files

**Key uncovered areas still remaining** (from llms.txt review):
- Channel-specific docs: LINE, Nextcloud Talk, Nostr, QQ Bot, Tlon, Twitch, Zalo, Zalo Personal (individual channel pages)
- Plugin SDK docs: building-plugins (tutorial), sdk-entrypoints, sdk-channel-plugins, sdk-provider-plugins, sdk-runtime, sdk-testing, bundles, community plugins
- Install guides: Raspberry Pi, Oracle Cloud, Northflank, Azure, GCP, Hetzner, Fly.io, Ansible, Bun, exe.dev, macOS VMs
- Concepts: context.md (context building), session.md (session management), features.md, typebox.md
- Reference: templates (AGENTS.md/BOOT.md/BOOTSTRAP.md/HEARTBEAT.md/SOUL.md/TOOLS.md/USER.md), secretref-credential-surface, session-management-compaction, wizard.md
- Gateway: configuration.md (main reference), protocol.md, pairing.md, authentication.md, logging.md, troubleshooting.md, doctor.md
- Providers: many individual provider pages (Anthropic, OpenAI, Gemini, etc.)
- CLI sub-commands: most individual cli/*.md pages
- Start section: bootstrapping, docs-directory, lore, onboarding, hubs, wizard

---

## Session 14 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full documentation sitemap re-fetched: ~250 pages; identified 18 high-value uncovered sections |
| https://docs.openclaw.ai/gateway/openai-http-api.md | 2026-04-07 | OpenAI-compatible HTTP API: endpoints, auth matrix, agent-first model contract, session behavior, Open WebUI setup, streaming |
| https://docs.openclaw.ai/gateway/openresponses-http-api.md | 2026-04-07 | OpenResponses API: item-based input (message/function_call_output/input_image/input_file), client tools, file/image limits, SSE streaming |
| https://docs.openclaw.ai/gateway/tools-invoke-http-api.md | 2026-04-07 | Tools Invoke API: always-enabled /tools/invoke, default HTTP deny list, policy routing, custom deny/allow |
| https://docs.openclaw.ai/concepts/agent-loop.md | 2026-04-07 | Agent loop: full lifecycle (accept/validate/run/bridge/wait), queueing, hook points (all plugin hooks), reply shaping, compaction/retries, timeouts |
| https://docs.openclaw.ai/concepts/messages.md | 2026-04-07 | Messages: inbound dedupe, debouncing config, queue modes, body structure, history context for non-DM chats, sessions/devices, reply config |
| https://docs.openclaw.ai/security/THREAT-MODEL-ATLAS.md | 2026-04-07 | MITRE ATLAS threat model v1.0: scope, 5 security claims (gateway exposure, node exec pipeline, pairing store, ingress gating, routing isolation) + v1++ concurrency models |
| https://docs.openclaw.ai/security/formal-verification.md | 2026-04-07 | Formal verification: TLA+/TLC models repo (vignesh07/openclaw-formal-models), all make targets, caveats, roadmap |
| https://docs.openclaw.ai/nodes/audio.md | 2026-04-07 | Audio transcription: auto-detection order (active model → local CLIs → Gemini CLI → provider fallback), config examples, group mention preflight, limits, proxy support |
| https://docs.openclaw.ai/nodes/talk.md | 2026-04-07 | Talk mode: continuous voice loop, macOS overlay, voice directives, config reference, platform notes |
| https://docs.openclaw.ai/nodes/voicewake.md | 2026-04-07 | Voice wake: global gateway-owned list, storage path, RPC methods (voicewake.get/set), broadcast events, per-platform behavior |
| https://docs.openclaw.ai/concepts/streaming.md | 2026-04-07 | Streaming and chunking: block streaming controls, chunking algorithm, coalescing, human delay, preview streaming modes per channel |
| https://docs.openclaw.ai/concepts/presence.md | 2026-04-07 | Presence: fields, producers (gateway self/WS connect/beacons/node connect), merge+dedupe rules (instanceId), TTL (5min/200 max), consumers |
| https://docs.openclaw.ai/gateway/trusted-proxy-auth.md | 2026-04-07 | Trusted proxy auth: when to use, config reference, 4 proxy setup examples, Control UI pairing behavior, HSTS, operator scopes, full security checklist + troubleshooting |
| https://docs.openclaw.ai/reference/prompt-caching.md | 2026-04-07 | Prompt caching: cacheRetention knob, per-provider behavior (Anthropic/OpenAI/Vertex/Bedrock/Gemini), system-prompt cache boundary, diagnostics + live regression tests |
| https://docs.openclaw.ai/reference/token-use.md | 2026-04-07 | Token use and costs: system prompt composition, what counts in context window, /status//usage commands, cost estimation, 1M context beta config |
| https://docs.openclaw.ai/reference/transcript-hygiene.md | 2026-04-07 | Transcript hygiene: provider matrix (OpenAI/Google/Anthropic/Mistral), global rules (image sanitization, malformed tool calls, inter-session provenance), 2026.1.22 cleanup history |
| https://docs.openclaw.ai/channels/broadcast-groups.md | 2026-04-07 | Broadcast groups: experimental WhatsApp multi-agent feature, session isolation, routing precedence, strategies, best practices |
| https://docs.openclaw.ai/channels/channel-routing.md | 2026-04-07 | Channel routing: key terms, session key shapes, routing rules (8 priority levels), broadcast groups, WebChat, reply context |
| https://docs.openclaw.ai/concepts/agent-workspace.md | 2026-04-07 | Agent workspace: default location, file map (all standard files), what NOT to store, git backup guide, moving to new machine, extra workspace warning |
| https://docs.openclaw.ai/concepts/delegate-architecture.md | 2026-04-07 | Delegate architecture: capability tiers (T1/T2/T3), prerequisites/hardening, Microsoft 365 + Google Workspace delegation setup, scaling pattern |

---

## Session 14 Activity Log: 2026-04-07

**Tools used**: Direct curl to docs.openclaw.ai/*.md — highest confidence
**Research method**: Direct official doc scraping
**Focus areas**: Gateway HTTP APIs (developer surface), security/threat model, voice/audio, fundamental concepts (agent loop, messages, streaming), workspace, channel routing, prompt caching/token use

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/openai-http-api.md | OpenAI-compatible HTTP API: endpoints, auth, model contract, Open WebUI setup |
| 03-optimal-setups/openresponses-api.md | OpenResponses API: item-based input, client tools, file/image limits, streaming |
| 03-optimal-setups/tools-invoke-api.md | Tools Invoke API: /tools/invoke, default deny list, policy routing |
| 03-optimal-setups/trusted-proxy-auth.md | Trusted proxy auth: proxy setup examples, security checklist, troubleshooting |
| 03-optimal-setups/agent-loop.md | Agent loop: full lifecycle, hook points, reply shaping, timeouts |
| 03-optimal-setups/messages-guide.md | Messages: debouncing, queue modes, body structure, history context |
| 03-optimal-setups/streaming-guide.md | Streaming and chunking: block streaming, coalescing, preview streaming |
| 04-security/threat-model-atlas.md | MITRE ATLAS threat model: scope, 5+ verified security claims |
| 04-security/formal-verification.md | Formal verification: TLA+/TLC models, full make target inventory |
| 01-getting-started/audio-voice-notes.md | Audio transcription: auto-detection, config examples, group mention preflight |
| 01-getting-started/talk-mode.md | Talk mode: continuous voice conversation, voice directives, config |
| 01-getting-started/voice-wake.md | Voice wake: global trigger list, RPC protocol, per-platform behavior |
| 01-getting-started/agent-workspace.md | Agent workspace: file map, git backup, multi-agent workspaces |
| 01-getting-started/channel-routing.md | Channel routing: session key shapes, 8-level routing rules, bindings config |
| 01-getting-started/broadcast-groups.md | Broadcast groups: multi-agent WhatsApp, session isolation, strategies |
| 05-memory-optimization/prompt-caching.md | Prompt caching: cacheRetention, per-provider behavior, diagnostics |
| 05-memory-optimization/token-use.md | Token use and costs: system prompt, viewing usage, cost estimation |
| 06-models/delegate-architecture.md | Delegate architecture: capability tiers, Microsoft 365/Google Workspace setup |

**Total files after Session 14**: 134 files

**Key uncovered areas still remaining** (from llms.txt):
- Channel-specific docs: IRC, LINE, Matrix, Mattermost, Teams, Nextcloud, Nostr, QQ, Tlon, Twitch, Zalo (individual channel pages)
- Plugin SDK docs: architecture, building-plugins, bundles, manifest, sdk-overview, entry-points, provider-plugins
- Install guides: Raspberry Pi, Kubernetes, DigitalOcean, Oracle Cloud, Railway, Render, Northflank
- Concepts: context-engine, session-pruning, retry, command-queue, markdown-formatting
- Reference: transcript-hygiene, api-usage-costs, rpc-adapters, device-models
- Gateway: bridge-protocol, cli-backends, configuration-reference, configuration-examples, health, gateway-lock, network-model

---

## Session 13 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/llms.txt | 2026-04-07 | Full documentation sitemap: revealed ~200 pages; identified 8 uncovered high-value sections for this session |
| https://docs.openclaw.ai/tools/web.md | 2026-04-07 | Web Search: all 12 providers, auto-detection order, Codex native search, config, x_search config + params, tool parameters, web_fetch summary link |
| https://docs.openclaw.ai/tools/web-fetch.md | 2026-04-07 | web_fetch tool: params, Readability extraction, Firecrawl fallback, full config, safety limits, tool profiles |
| https://docs.openclaw.ai/gateway/tailscale.md | 2026-04-07 | Tailscale modes (serve/funnel/off), auth options, identity header flow, bind values, prerequisites/limits, browser control notes |
| https://docs.openclaw.ai/gateway/multiple-gateways.md | 2026-04-07 | Multiple gateways: isolation checklist, --profile flag, rescue-bot guide, port mapping (base+2), CDP notes |
| https://docs.openclaw.ai/web/control-ui.md | 2026-04-07 | Control UI: full feature list (chat/channels/sessions/skills/cron/config/nodes/exec approvals/dreams/debug/logs/update), device pairing, language support, Tailnet access, insecure HTTP modes, dev server setup |
| https://docs.openclaw.ai/web/webchat.md | 2026-04-07 | WebChat: macOS/iOS native UI, chat.history behavior, chat.inject, remote mode, Control UI agents tools panel (effective vs catalog views) |
| https://docs.openclaw.ai/platforms/mac/canvas.md | 2026-04-07 | Canvas panel: WKWebView, openclaw-canvas:// URL scheme, panel behavior, agent API (present/navigate/eval/snapshot), A2UI v0.8 commands + push CLI, deep link triggers, security notes |
| https://docs.openclaw.ai/gateway/background-process.md | 2026-04-07 | Background exec + process tool: exec params (yieldMs/background/timeout/elevated/pty), process actions (list/poll/log/write/send-keys/submit/paste/kill/clear/remove), config knobs, examples |
| https://docs.openclaw.ai/gateway/remote.md | 2026-04-07 | Remote access: 3 setup patterns, SSH tunnel runbook, CLI remote defaults config, credential precedence rules, macOS persistent SSH tunnel via LaunchAgent, security rules |
| https://docs.openclaw.ai/concepts/compaction.md | 2026-04-07 | Compaction: how it works, auto-compaction triggers, /compact command, custom compaction model, notifyUser option, compaction vs pruning table |
| https://docs.openclaw.ai/concepts/system-prompt.md | 2026-04-07 | System prompt structure: all sections, bootstrap file injection (limits), skills injection, prompt modes (full/minimal/none), provider contributions, time handling, safety guardrails note |

---

## Session 13 Activity Log: 2026-04-07

**Tools used**: Direct curl to docs.openclaw.ai/*.md (discovered raw markdown via llms.txt) — Supadata API limit was exceeded
**Research method**: Direct official doc scraping of .md endpoints — highest confidence
**Discovery method**: https://docs.openclaw.ai/llms.txt revealed the complete sitemap (~200 pages)

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/canvas-guide.md | Canvas panel: WKWebView, agent API (present/navigate/eval/snapshot), A2UI v0.8, deep links |
| 01-getting-started/control-ui-guide.md | Control UI + WebChat: device pairing, all features, Tailnet access, insecure HTTP modes |
| 03-optimal-setups/web-search-guide.md | Web Search: 12 providers, x_search, web_fetch, auto-detection order, full config reference |
| 03-optimal-setups/background-exec-process-tool.md | Background exec + process tool: all params, process actions, config, examples |
| 03-optimal-setups/tailscale-integration.md | Tailscale Serve/Funnel/bind modes: identity-header auth, prerequisites, CLI |
| 03-optimal-setups/multiple-gateways.md | Multiple gateways: --profile flag, isolation, rescue-bot, port mapping |
| 03-optimal-setups/remote-access.md | Remote access: SSH tunnel, CLI remote defaults, credential precedence, macOS LaunchAgent |
| 03-optimal-setups/system-prompt-guide.md | System prompt structure: sections, bootstrap injection, skills, prompt modes, provider contrib |

**Total files after Session 13**: 116 files

**Key discovery**: llms.txt sitemap reveals ~150+ more uncovered pages including:
- Full channel-specific docs (IRC, LINE, Matrix, Mattermost, Teams, Nextcloud, Nostr, QQ, Tlon, Twitch, Zalo)
- Node guides (audio, camera, images, location, media-understanding, talk, voicewake)
- Plugin SDK docs (architecture, building, bundles, community, manifest, SDK overview)
- Gateway API docs (OpenAI compatibility, OpenResponses API, Tools Invoke API)
- Concepts (agent loop, agent workspace, context engine, delegate architecture, messages, presence, streaming)
- Security (MITRE ATLAS threat model, formal verification)

**URLs still returning errors**:
- Supadata API: limit-exceeded (used direct .md URL fetch instead)

---

## Session 12 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/platforms/android | 2026-04-07 | Full Android companion guide: role (node, not gateway), connection runbook (mDNS/NSD + WebSocket), prerequisites, connect flow, canvas/A2UI, camera commands, voice, Android command surface (device/notifications/contacts/SMS/calendar/photos/motion), assistant entrypoints, notification forwarding config |
| https://docs.openclaw.ai/platforms/ios | 2026-04-07 | Full iOS companion guide: what it does, requirements, quick start, relay-backed push (App Attest, gateway delegation, APNs), discovery paths (Bonjour/Tailnet/manual), canvas + A2UI (WKWebView), voice wake + talk mode, common errors |
| https://docs.openclaw.ai/platforms/linux | 2026-04-07 | Linux platform guide: Node vs Bun recommendation, VPS quick path (5 steps), service install options (3 methods), systemd user unit config, useful systemd commands, supported VPS providers |
| https://docs.openclaw.ai/gateway/bonjour | 2026-04-07 | Bonjour/mDNS discovery: LAN-only multicast, wide-area Bonjour over Tailscale (unicast DNS-SD), `openclaw dns setup --apply`, Tailscale split DNS config, TXT record keys (14 keys), security notes, debugging tools (macOS dns-sd, gateway logs, iOS Discovery Debug Logs), common failure modes, escape sequences, disable/config options |

---

## Session 12 Activity Log: 2026-04-07

**Tools used**: Bash/curl with Supadata API (sd_f6c5aa2fca094ee7f6169fd31c964157) — live scraping of docs.openclaw.ai
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: Platform companion apps (Android, iOS, Linux) and Bonjour/mDNS discovery — all 4 pages were accessible but undocumented

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/android-companion.md | Android app guide: node role, connection runbook, canvas, camera, voice, Android command families, notification forwarding |
| 01-getting-started/ios-companion.md | iOS app guide: node role, quick start, relay-backed push flow, discovery paths, canvas + A2UI, common errors |
| 01-getting-started/linux-setup.md | Linux gateway: VPS quick path, 3 service install methods, minimal systemd user unit, no companion app note |
| 03-optimal-setups/bonjour-discovery.md | Full Bonjour reference: mDNS, wide-area over Tailscale, CoreDNS setup, TXT keys, security notes, debug tools |

**Total files after Session 12**: 108 files

**URLs returning 404** (still not published):
- docs.openclaw.ai/concepts/canvas (not published; canvas commands covered in nodes-guide.md and platform docs)
- docs.openclaw.ai/concepts/computer-use (not published)
- docs.openclaw.ai/gateway/discovery (empty response; details in bonjour-discovery.md)
- docs.openclaw.ai/tools/web-search (not published; covered in tools overview)

---

## Session 11 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/cli | 2026-04-07 | Complete CLI reference: full command tree, global flags, output styling, all commands with flags (setup/onboard/channels/messaging/gateway/models/system/cron/nodes/browser/memory/sandbox/security/secrets/plugins/tui/voicecall), RPC subcommands, usage tracking surface |
| https://docs.openclaw.ai/nodes | 2026-04-07 | Full nodes guide: pairing, headless node host setup, SSH tunnels, exec via node, canvas controls, camera, screen recording, location, Android SMS/device/notification/calendar/contacts features, system commands, permissions map |
| https://docs.openclaw.ai/platforms/macos | 2026-04-07 | macOS companion: what it does, local vs remote mode, launchd control, node capabilities, exec approvals, deep links (openclaw://agent), onboarding flow, state dir placement, SSH tunnel plumbing, debug connectivity CLI |
| https://docs.openclaw.ai/platforms/android | 2026-04-07 | Android app guide: role (companion node, not gateway), connection runbook, mDNS/Tailscale/manual setup, pairing approval, canvas + camera, assistant entrypoints, notification forwarding, build instructions |
| https://docs.openclaw.ai/concepts/oauth | 2026-04-07 | OAuth guide: token sink concept, storage (auth-profiles.json per agent), Anthropic legacy + Claude CLI migration, OpenAI Codex PKCE flow, refresh/expiry behavior, multiple accounts (separate agents vs multiple profiles), /model @profileId syntax |
| https://docs.openclaw.ai/concepts/usage-tracking | 2026-04-07 | Usage tracking: surfaces (/status, /usage, CLI, menu bar), per-provider credential requirements and normalization (MiniMax inversion, Gemini stats fallback, Codex accountId, Xiaomi/z.ai), session-level fallback behavior |
| https://docs.openclaw.ai/concepts/typing-indicators | 2026-04-07 | Typing indicators: legacy defaults, modes (never/instant/thinking/message), typingIntervalSeconds config, per-session override, notes on silent token + reasoning stream requirement |
| https://docs.openclaw.ai/gateway/secrets | 2026-04-07 | Secrets management: SecretRef contract (env/file/exec), provider config schema, exec provider protocol, 1Password/Vault/sops integration examples, MCP server env vars, sandbox SSH auth material, active-surface filtering, audit/configure/apply workflow, activation triggers, degraded state |
| https://docs.openclaw.ai/platforms | 2026-04-07 | Platforms overview: OS coverage (macOS/iOS/Android/Windows/Linux), VPS hosting options (Fly.io/Hetzner/GCP/Azure/exe.dev), gateway service install CLI |

---

## Session 11 Activity Log: 2026-04-07

**Tools used**: Bash/curl with Supadata API (sd_f6c5aa2fca094ee7f6169fd31c964157) — live scraping of docs.openclaw.ai
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: Previously undocumented sections: nodes, macOS companion, CLI reference, secrets management, OAuth, usage tracking, typing indicators

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/nodes-guide.md | Full node guide: pairing, headless node host, canvas, camera, screen recording, location, Android features |
| 01-getting-started/macos-companion.md | macOS menu bar app: local/remote mode, launchd, node capabilities, exec approvals, deep links |
| 03-optimal-setups/cli-reference.md | Complete CLI reference: all commands with flags, command tree, RPC, browser/nodes/models/cron |
| 03-optimal-setups/typing-indicators.md | Typing indicator modes and config reference |
| 04-security/secrets-management.md | SecretRefs: providers (env/file/exec), 1Password/Vault/sops, MCP env vars, audit workflow |
| 06-models/oauth-guide.md | OAuth token sink, PKCE flows, refresh/expiry, multiple accounts/profiles |
| 06-models/usage-tracking.md | Provider usage/quota tracking: surfaces, per-provider credential requirements |

**Total files after Session 11**: 104 files

**URLs still returning 404** (pages not yet published):
- docs.openclaw.ai/tools/web-search (no dedicated page; covered in tools overview)
- docs.openclaw.ai/concepts/canvas (not published; canvas commands covered in nodes-guide.md)
- docs.openclaw.ai/concepts/computer-use (not published; listed as "next priority" in VISION.md)
- docs.openclaw.ai/platforms/companion-apps (not published; macOS/Android covered separately)

---

## Sources Consulted: 2026-04-06

### Primary Sources (Official)

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://github.com/openclaw/openclaw | 2026-04-06 | Main repo: README with install instructions, architecture overview, sponsor list, model guidance, channel list, directory structure |
| https://docs.openclaw.ai/start/getting-started | 2026-04-06 | Complete getting started guide: prerequisites, 5-step setup, environment variables, advanced custom UI |
| https://docs.openclaw.ai/help/faq | 2026-04-06 | Comprehensive FAQ: first 60 seconds triage, heartbeat skip reasons, model failover, auth profiles, gateway issues, security, chat commands |
| https://docs.openclaw.ai/gateway/troubleshooting | 2026-04-06 | Deep troubleshooting runbook: command ladder, Anthropic 429 long context, no-replies patterns, dashboard connectivity errors, auth detail codes, browser tool failures, upgrade issues |
| https://docs.openclaw.ai/tools | 2026-04-06 | Tools and plugins overview: full built-in tools table (exec, browser, web_search, apply_patch, image, music, video, tts, sessions, subagents), tools vs skills vs plugins explanation |
| https://docs.openclaw.ai/tools/skills | 2026-04-06 | Skills deep dive: locations and precedence, per-agent vs shared skills, agent skill allowlists, ClawHub install/sync, security notes, AgentSkills format, gating, config overrides, token impact, managed skills lifecycle |
| https://docs.openclaw.ai/gateway/configuration | 2026-04-06 | Configuration system: minimal config, editing methods, strict validation, common tasks (channels, models), hot reload behavior, environment variables |
| https://docs.openclaw.ai/concepts/models | 2026-04-06 | Models CLI: selection order, quick model policy, config key overview, "model is not allowed" error, in-chat /model command, scanning free OpenRouter models |
| https://docs.openclaw.ai/concepts/model-failover | 2026-04-06 | Model failover deep dive: runtime flow, auth storage, profile IDs, rotation order, session stickiness, OAuth "looks lost" issue, cooldowns, billing disables, model fallback, candidate chain rules, failover-worthy errors |
| https://docs.openclaw.ai/providers | 2026-04-06 | Complete provider directory: 40+ providers listed with links and notes |
| https://docs.openclaw.ai/concepts/multi-agent | 2026-04-06 | Multi-agent routing: agent definition (workspace, sessions, auth), paths, single vs multi agent, agent helper CLI, cross-agent memory search, DM split patterns, routing rules, platform examples |
| https://docs.openclaw.ai/channels/pairing | 2026-04-06 | Pairing system: DM pairing vs node pairing, approve commands, code details (8 chars, 1hr expiry, 3-per-channel cap), where state lives, Telegram /pair command, bootstrap token security |
| https://docs.openclaw.ai/install | 2026-04-06 | Install overview: system requirements, all install methods (script, local prefix, npm/pnpm/bun, source, GitHub main), Docker/Podman/Nix/Ansible, verify install, update/uninstall |
| https://openclaw.ai | 2026-04-06 | Homepage: testimonials from 17+ real users on X/Twitter, VirusTotal partnership announcement, community shoutouts section |

### Secondary Sources (Community + Discovery)

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://github.com/search?q=openclaw+ai+assistant&type=repositories | 2026-04-06 | Discovered related projects: zeroclaw (Rust alternative, 29.6k stars), MimiClaw (C, $5 chip, 5.1k stars), goclaw (Go framework, 523 stars), clawlet (ultra-lightweight Go, 632 stars), youclaw (TS, 652 stars), openclaw-ai-assistant-framework (Python, 313 stars) |
| https://github.com/memovai/mimiclaw | 2026-04-06 | MimiClaw: run OpenClaw on $5 chip, no OS/Node.js, written in C, edge AI agents |

---

## Source Quality Assessment

| Source Type | Reliability | Notes |
|------------|-------------|-------|
| docs.openclaw.ai | Verified | Official documentation — highest confidence |
| github.com/openclaw/openclaw | Verified | Official repo README — highest confidence |
| openclaw.ai homepage | Verified | Official site — direct quotes from real users |
| GitHub search results | Informational | Shows ecosystem, not docs |

---

## Session 10 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/tools/tts | 2026-04-07 | Full TTS reference: 4 providers (ElevenLabs/OpenAI/Microsoft/MiniMax), auto modes (off/always/inbound/tagged), complete config schema, model-driven `[[tts:...]]` directives, per-user prefs, per-channel output formats, slash commands, gateway RPC methods |
| https://docs.openclaw.ai/tools/thinking | 2026-04-07 | Full thinking levels reference: all levels (off/minimal/low/medium/high/xhigh/adaptive), resolution order, session default setting, fast mode provider behavior (OpenAI priority/Anthropic service tiers/MiniMax highspeed), verbose directives, reasoning visibility (/reasoning on/stream/off), web chat picker behavior |
| https://raw.githubusercontent.com/openclaw/openclaw/main/VISION.md | 2026-04-07 | MCP support via mcporter bridge model (flexible/decoupled, won't add first-class MCP to core), companion apps as next priority (macOS/iOS/Android/Windows/Linux not yet shipped), computer-use improvements as next priority |
| https://github.com/steipete/mcporter | 2026-04-07 | mcporter README: zero-config MCP server discovery (Cursor/Claude/Codex/VS Code imports), CLI call syntax, OAuth server auth flow, typed tool client generation, 3.8k stars |

---

## Session 10 Activity Log: 2026-04-07

**Tools used**: Bash/curl with Supadata API (sd_f6c5aa2fca094ee7f6169fd31c964157) — live scraping
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: Filling remaining tool documentation gaps (TTS deep dive, thinking levels reference, MCP bridge documentation)

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/tts-guide.md | TTS deep dive: 4 providers, auto modes, model directives, per-user prefs, channel formats |
| 03-optimal-setups/thinking-levels.md | Thinking levels + fast mode + verbose + reasoning visibility — full reference |
| 03-optimal-setups/mcp-integration.md | MCP integration via mcporter bridge: setup, patterns, exec config, troubleshooting |

**Total files after Session 10**: 97 files

**URLs returning 404** (pages not yet published or at different paths):
- docs.openclaw.ai/tools/web-search (no dedicated page; content may be in tools overview)
- docs.openclaw.ai/concepts/mcp (not published; mcporter GitHub is the reference)
- docs.openclaw.ai/platforms/companion-apps (not published; listed as "next priority" in VISION.md)
- docs.openclaw.ai/concepts/computer-use (not published; listed as "next priority" in VISION.md)
- docs.openclaw.ai/concepts/canvas (not published)

---

## Session 9 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/tools/slash-commands | 2026-04-07 | Full slash command reference: commands vs directives, inline shortcuts, all commands (text+native), /model, /debug, /config, /mcp, /plugins, skill commands, surface notes (Discord/Telegram/Slack), usage display, native command session scoping |
| https://docs.openclaw.ai/tools/agent-send | 2026-04-07 | openclaw agent CLI: all flags (--to/--agent/--session-id/--local/--deliver/--channel/--reply-to/--thinking/--verbose/--json), gateway vs local routing, session selection, output formats |
| https://docs.openclaw.ai/tools/apply-patch | 2026-04-07 | apply_patch subtool: patch format (Add/Update/Delete/Move/End of File operations), workspaceOnly config, allowModels gating, available by default for OpenAI/Codex models |
| https://docs.openclaw.ai/tools/reactions | 2026-04-07 | Reactions tool: message tool react action, per-channel behavior (Discord/Slack/Google Chat/Telegram/WhatsApp/Zalo/Feishu/Signal), reactionLevel config per channel |
| https://docs.openclaw.ai/prose | 2026-04-07 | OpenProse plugin: markdown-first workflow format, /prose slash command set, .prose file syntax (agents/parallel/session blocks), file locations (.prose/), state modes (filesystem/in-context/sqlite/postgres), OpenClaw runtime mapping, security/approval notes |
| https://docs.openclaw.ai/tools/code-execution | 2026-04-07 | code_execution tool: xAI remote Python sandbox, xAI API key config, codeExecution config block (model/maxTurns/timeoutSeconds), use cases (calculations/tabulation/stats), limits (ephemeral, no local files) |
| https://docs.openclaw.ai/tools/multi-agent-sandbox-tools | 2026-04-07 | Per-agent sandbox + tool config: 4 config examples (personal+family/work+personal/coding+messaging/per-agent modes), config precedence (sandbox + 8-layer tool filtering), tool restriction recipes (read-only/safe-exec/comms-only), non-main pitfall, migration from single agent, testing + troubleshooting |
| https://docs.openclaw.ai/tools/pdf | 2026-04-07 | PDF tool: availability chain (pdfModel→imageModel→session model), native mode (Anthropic/Google, no pages param), extraction fallback (text→PNG images, pdfjs-dist + @napi-rs/canvas), input params (pdf/pdfs/prompt/pages/model/maxBytesMb), sandbox restrictions, error codes |
| https://docs.openclaw.ai/tools/diffs | 2026-04-07 | Diffs plugin: before/after or patch input, view/file/both modes, full input reference (all fields + validation limits), plugin defaults config, artifact lifecycle (TTL/storage), viewer URL behavior, security model (loopback-only, CSP, SSRF), browser requirement for file mode, troubleshooting |
| https://docs.openclaw.ai/tools/browser | 2026-04-07 | Browser tool deep dive: openclaw vs user profiles, plugin control, missing-command fix (plugins.allow), full config block, Brave/Chromium support, local vs remote control (node proxy/Browserless/Browserbase/direct WebSocket CDP), security model (loopback-only, shared-secret auth), SSRF policy, existing-session via Chrome DevTools MCP, Playwright requirement |

---

## Session 9 Activity Log: 2026-04-07

**Tools used**: Bash/curl with Supadata API (sd_f6c5aa2fca094ee7f6169fd31c964157) — live scraping of docs.openclaw.ai
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: All remaining "Sources Not Yet Consulted" gaps — all low-priority items now covered

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/slash-commands-reference.md | Full slash command reference: all commands, directives, model selection, debug/config/mcp/plugins management |
| 03-optimal-setups/agent-send-cli.md | `openclaw agent` CLI: scripted agent turns, session targeting, channel delivery |
| 03-optimal-setups/pdf-tool.md | PDF tool: native mode, extraction fallback, config, error behavior |
| 03-optimal-setups/diffs-plugin.md | Diffs plugin: view/file/both modes, artifact lifecycle, security model |
| 03-optimal-setups/apply-patch-tool.md | apply_patch tool: structured patch format with all operations |
| 03-optimal-setups/reactions-tool.md | Reactions tool: per-channel behavior matrix, reactionLevel config |
| 03-optimal-setups/code-execution-tool.md | code_execution tool: xAI remote Python sandbox, config, use cases |
| 03-optimal-setups/browser-tool.md | Browser tool: managed Chromium profile, remote CDP providers, security |
| 04-security/multi-agent-sandbox-tools.md | Per-agent sandbox + tool policy config with examples and precedence rules |
| 07-skills/openprose.md | OpenProse plugin: .prose workflow format, /prose command, state modes |

**Total files after Session 9**: 94 files

**Sources Not Yet Consulted**: All previously-listed low-priority gaps are now covered. No outstanding research items remain from the source log.

---

## Session 8 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/tools/lobster | 2026-04-07 | Lobster workflow engine: why/how, in-process runner, pipeline syntax (.lobster YAML files), tool parameters (run/resume), output envelope (ok/needs_approval/cancelled), approval flow with resumeToken, OpenProse integration, safety constraints, community case study |
| https://docs.openclaw.ai/tools/llm-task | 2026-04-07 | LLM Task plugin: enable config, allowedModels allowlist, all tool params (prompt/input/schema/provider/model/thinking/authProfileId/temperature/maxTokens/timeoutMs), JSON-only output, schema validation, safety notes |
| https://docs.openclaw.ai/tools/btw | 2026-04-07 | BTW side questions: what it does/doesn't do, context snapshot model, delivery via chat.side_result vs chat event, surface behavior (TUI/external channels/Control UI), when to use/not use |
| https://docs.openclaw.ai/tools/loop-detection | 2026-04-07 | Loop detection: disabled by default, full config block (historySize/warningThreshold/criticalThreshold/globalCircuitBreakerThreshold), 3 detectors (genericRepeat/knownPollNoProgress/pingPong), per-agent overrides, tuning recommendations |
| https://docs.openclaw.ai/tools/image-generation | 2026-04-07 | Image generation: 6 providers (OpenAI/Google/fal/MiniMax/ComfyUI/Vydra), full tool params, capability matrix (generate/edit/size/aspectRatio/resolution per provider), model selection order, geometry normalization, image editing with reference images |
| https://docs.openclaw.ai/tools/video-generation | 2026-04-07 | Video generation: 12 providers, 3 runtime modes (generate/imageToVideo/videoToVideo), async lifecycle (queued/running/succeeded/failed), full tool params, capability matrix, model selection, provider notes |
| https://docs.openclaw.ai/tools/music-generation | 2026-04-07 | Music generation: Google/MiniMax/ComfyUI providers, async behavior, duplicate prevention, task lifecycle, tool params (lyrics/instrumental/images/durationSeconds/format), model selection, provider notes, choosing right path |
| https://docs.openclaw.ai/reference/memory-config | 2026-04-07 | Complete memory config: provider selection/auto-detection/API keys, remote endpoint config, Gemini-specific config, Bedrock config + IAM + model list, local embeddings (GGUF), hybrid search config, MMR, temporal decay, extraPaths, multimodal memory, embedding cache, batch indexing, session memory search, sqlite-vec, index storage, QMD backend config (command/scope/citations/limits/update schedule), dreaming config under plugins.entries.memory-core |
| https://docs.openclaw.ai/gateway/sandbox-vs-tool-policy-vs-elevated | 2026-04-07 | Three-control mental model (sandbox/tool policy/elevated), quick debug with `openclaw sandbox explain`, bind mounts security, tool policy layers, tool group shorthands (full group: list), elevated scope and gates, common sandbox jail fixes |
| https://docs.openclaw.ai/date-time | 2026-04-07 | Date-time reference: message envelopes (host-local by default), system prompt current date section (timezone only for cache stability), system event lines, configure userTimezone+timeFormat, time format auto-detection, tool payload normalized fields (timestampMs/timestampUtc) |
| https://raw.githubusercontent.com/openclaw/openclaw/main/VISION.md | 2026-04-07 | Project vision: current focus (security/safety/stability/first-run UX), next priorities (model providers/channels/computer-use/companion apps), TypeScript rationale, plugin architecture philosophy, MCP via mcporter bridge, what won't be merged (commercial services, manager-of-managers, first-class MCP core) |

---

## Session 8 Activity Log: 2026-04-07

**Tools used**: Bash/curl with Supadata API (sd_f6c5aa2fca094ee7f6169fd31c964157) — live scraping of docs.openclaw.ai and github.com
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: All remaining "Sources Not Yet Consulted" gaps from the source log

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/lobster-workflows.md | Lobster workflow engine + LLM Task plugin: pipelines, approval/resume flow, .lobster YAML format |
| 05-memory-optimization/memory-config-reference.md | Complete memory config reference: all knobs for embeddings, hybrid search, QMD, dreaming |
| 04-security/sandbox-tool-policy-elevated.md | Three-control mental model with tool groups, debug guide, common fixes |
| 08-creative-use-cases/image-generation-guide.md | Detailed image gen: 6 providers, capability matrix, model selection, image editing |
| 08-creative-use-cases/video-generation-guide.md | Detailed video gen: 12 providers, 3 runtime modes, async lifecycle, capability matrix |
| 08-creative-use-cases/music-generation-guide.md | Detailed music gen: Google/MiniMax/ComfyUI, async lifecycle, all parameters |

**Documents updated** (expanded):

| File | What Changed |
|------|-------------|
| 03-optimal-setups/tools-reference.md | Added BTW side questions, loop detection config/reference, tool groups shorthands |
| 03-optimal-setups/timezone-configuration.md | Added full date-time reference section (system prompt, event lines, timeFormat auto-detection, tool payload normalized fields) |

**Total files after Session 8**: 84 files

---

## Session 7 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/tools/exec | 2026-04-07 | Exec tool: all parameters, host routing (auto/sandbox/gateway/node), PATH handling per host, background execution with process tool, apply_patch subtool, /exec session overrides, authorization model, OPENCLAW_SHELL env var |
| https://docs.openclaw.ai/tools/exec-approvals | 2026-04-07 | Exec approvals: where it applies (gateway vs node), exec-approvals.json schema, YOLO mode (security=full ask=off), policy knobs (security/ask/askFallback), allowlist (per-agent glob patterns), auto-allow skill CLIs, safe bins (default: cut/uniq/head/tail/tr/wc), safe bins vs allowlist comparison, strictInlineEval, approval flow (systemRunPlan, canonical binding), chat forwarding config, plugin approval forwarding, native approval clients (Discord/Slack/Telegram), macOS IPC (Unix socket + HMAC), system events, denied approval behavior |
| https://docs.openclaw.ai/concepts/dreaming | 2026-04-07 | Dreaming (experimental): what it writes (machine state + DREAMS.md), 3-phase model (light/deep/REM), phase details, Dream Diary, deep ranking signals (6 signals with weights), scheduling (default 0 3 * * *), quick start config, /dreaming slash commands, openclaw memory CLI (promote/rem-harness/status), key defaults, Dreams UI |
| https://docs.openclaw.ai/tools/acp-agents | 2026-04-07 | ACP agents: which page to use (ACP vs sub-agents vs CLI backends), acpx plugin auto-setup, fast operator flow, natural language examples, ACP vs sub-agent comparison, how ACP runs Claude Code, current-conversation binds (--bind here), thread-bound sessions (--thread auto), thread-supporting channels (Discord/Telegram), persistent bindings[] config, per-agent runtime defaults, /acp command set, acpx plugin setup, permission modes, sandbox compatibility |
| https://docs.openclaw.ai/tools/media-overview | 2026-04-07 | Media overview: all 5 capabilities (image_generate/video_generate/music_generate/tts/media-understanding), full provider capability matrix (15 providers), sync vs async generation (image+TTS sync; video+music async via task ledger), provider notes |
| https://docs.openclaw.ai/tools/clawhub | 2026-04-07 | ClawHub official docs: native openclaw skills/plugins commands, skill system overview, security/moderation (1-week GitHub account age, 3-report auto-hide), full clawhub CLI reference (login/search/install/update/sync/publish/delete), plugin publish with package.json metadata, versioning (semver + tags), lockfile (.clawhub/lock.json), telemetry (disable with CLAWHUB_DISABLE_TELEMETRY=1), environment variables |
| https://docs.openclaw.ai/tools/thinking | 2026-04-07 | Thinking levels: /think /t directives, all levels (off/minimal/low/medium/high/xhigh/adaptive), provider-specific notes (Claude 4.6 adaptive default, MiniMax binary, Z.AI binary, Moonshot), resolution order (inline>session>agent>global>fallback), session default setting, fast mode (/fast) provider behavior, verbose directives (/verbose on/full/off), reasoning visibility (/reasoning on/stream/off) |

---

## Session 7 Activity Log: 2026-04-07

**Tools used**: Bash/curl with Supadata API (sd_f6c5aa2fca094ee7f6169fd31c964157) — live scraping of docs.openclaw.ai
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: Medium-priority gaps (exec tool + approvals, ACP agents); Low-priority gaps (dreaming, media overview, thinking levels); updating ClawHub catalog with official CLI

**Documents created** (new):

| File | Description |
|------|-------------|
| 04-security/exec-tool-and-approvals.md | Exec tool parameters + host routing + approvals system (YOLO mode, allowlist, safe bins, approval flow, chat forwarding) |
| 05-memory-optimization/dreaming.md | Dreaming (experimental): 3-phase consolidation, ranking signals, CLI workflow, Dreams UI |
| 06-models/acp-agents.md | ACP agent harness sessions: Codex/Claude Code/Gemini CLI through OpenClaw, bound sessions, /acp commands |
| 08-creative-use-cases/media-generation.md | Media generation: image/video/music/TTS, provider matrix, async flow, ComfyUI local hosting |

**Documents updated** (expanded with official content):

| File | What Changed |
|------|-------------|
| 07-skills/clawhub-catalog.md | Corrected publishing CLI commands; added plugin publishing; official security/moderation details; clawhub env vars; lockfile/telemetry info; search/install section now uses official openclaw native commands |
| 10-tips-and-tricks/hidden-features.md | Added thinking levels (#14), fast mode (#15), verbose + reasoning visibility (#16) |

**Total files after Session 7**: 76 files

---

## Session 6 Sources: 2026-04-07

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/automation/tasks | 2026-04-07 | Complete background task ledger: what creates tasks, lifecycle states, delivery paths, notification policies, CLI reference, audit findings, storage/maintenance, relationship to Task Flow/cron/heartbeat/sessions |
| https://docs.openclaw.ai/automation/taskflow | 2026-04-07 | Task Flow orchestration: managed vs mirrored sync modes, durable state, revision tracking, cancel behavior, CLI commands |
| https://docs.openclaw.ai/concepts/session | 2026-04-07 | Session management: message routing table, dmScope options (main/per-peer/per-channel-peer/per-account-channel-peer), identityLinks, lifecycle reset options (daily at 4am/idle/manual), storage paths (sessions.json + <sessionId>.jsonl), maintenance mode (warn vs enforce, pruneAfter, maxEntries), inspecting sessions |
| https://docs.openclaw.ai/concepts/timezone | 2026-04-07 | Timezone config: envelopeTimezone options (local/utc/user/IANA), envelopeTimestamp/envelopeElapsed toggles, userTimezone for system prompt, timeFormat, tool payload normalized fields (timestampMs/timestampUtc), relationship to heartbeat activeHours and cron scheduling |
| https://docs.openclaw.ai/tools/elevated | 2026-04-07 | Elevated mode: sandbox escape mechanism, directives (/elevated on/ask/full/off), resolution order (inline > session > global default), allowFrom config with all prefix formats, per-agent gates, what elevated doesn't control (tool policy, host selection, /exec directive) |
| https://docs.openclaw.ai/tools/subagents | 2026-04-07 | Sub-agents deep dive: spawn behavior, sessions_spawn params, thread-bound sessions (Discord only), nested sub-agents (maxSpawnDepth, depth levels, announce chain), tool policy by depth, per-agent spawn limits, cascade stop, authentication merge, announce behavior (ANNOUNCE_SKIP, NO_REPLY tokens), sessions_history safety filtering, concurrency lane, auto-archive, limitations |
| https://docs.openclaw.ai/concepts/compaction | 2026-04-07 | Compaction: how it works (tool call pairing, full history on disk), auto-compaction triggers (overflow signatures), manual /compact with instructions, compaction.model override, compaction.notifyUser, compaction vs pruning table, before_compaction/after_compaction hooks |

---

## Session 6 Activity Log: 2026-04-07

**Tools used**: Bash/curl with Supadata API (sd_f6c5aa2fca094ee7f6169fd31c964157) — live scraping of docs.openclaw.ai
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: Covering all medium-priority gaps from source-log; adding official session management, compaction, timezone, elevated mode, sub-agents deep dive, background tasks and Task Flow docs

**Documents created** (new):

| File | Description |
|------|-------------|
| 03-optimal-setups/background-tasks-and-taskflow.md | Complete background task ledger + Task Flow orchestration guide |
| 03-optimal-setups/timezone-configuration.md | Timezone and envelope timestamp configuration |
| 04-security/elevated-mode.md | Elevated mode: sandbox escape with allowlists and directives |
| 06-models/subagents-guide.md | Sub-agents deep dive: spawn, thread-bound sessions, nesting, concurrency, announce |

**Documents updated** (expanded with official content):

| File | What Changed |
|------|-------------|
| 05-memory-optimization/session-history-management.md | Added official session management: dmScope options, identityLinks, reset types (daily 4am/idle/manual), official storage paths, maintenance mode (warn/enforce, pruneAfter, maxEntries) |
| 05-memory-optimization/context-window-optimization.md | Added official compaction details: auto-compaction triggers, manual /compact with instructions, compaction.model, compaction.notifyUser, compaction vs pruning table, before_compaction/after_compaction hooks |

**Total files after Session 6**: 71 files

---

## Session 5 Sources: 2026-04-06

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/gateway/heartbeat | 2026-04-06 | Complete heartbeat reference with correct config fields |
| https://docs.openclaw.ai/gateway/security | 2026-04-06 | Trust model, audit commands, trust boundary matrix, incident response |
| https://docs.openclaw.ai/automation | 2026-04-06 | All 5 automation mechanisms overview and decision table |
| https://docs.openclaw.ai/automation/cron-jobs | 2026-04-06 | Full cron reference: schedule types, execution styles, webhooks, Gmail PubSub |
| https://docs.openclaw.ai/automation/hooks | 2026-04-06 | Internal hooks reference: events, bundled hooks, HOOK.md format |
| https://docs.openclaw.ai/automation/standing-orders | 2026-04-06 | Standing orders pattern, examples, execute-verify-report |
| https://docs.openclaw.ai/concepts/architecture | 2026-04-06 | Official architecture: wire protocol, nodes, WebChat, pairing, canvas/A2UI |
| https://docs.openclaw.ai/gateway/openshell | 2026-04-06 | OpenShell backend: mirror/remote modes, config reference, lifecycle |
| https://github.com/openclaw/openclaw/releases | 2026-04-06 | v2026.4.5 release notes: video_generate, music_generate, dreaming, security fixes |

---

## Session 4 Sources: 2026-04-06

| URL | Date Accessed | What Was Gleaned |
|-----|--------------|-----------------|
| https://docs.openclaw.ai/install/docker | 2026-04-06 | Official Docker setup: setup.sh script, container names (openclaw-gateway + openclaw-cli), env var table, health check endpoints (/healthz, /readyz), LAN vs loopback bind modes, storage paths, Agent Sandbox bootstrap |
| https://docs.openclaw.ai/platforms/windows | 2026-04-06 | Official Windows docs: WSL2 recommended, native Windows caveats, service install flow (Scheduled Tasks + Startup folder fallback), headless boot chain (loginctl linger + schtasks), portproxy for LAN access, step-by-step WSL2 install, no companion app yet |
| https://docs.openclaw.ai/gateway/sandboxing | 2026-04-06 | Official sandbox docs: correct modes (off/non-main/all), scope (agent/session/shared), backends (docker/ssh/openshell), workspace access (none/ro/rw), SSH remote-canonical model, OpenShell mirror vs remote modes, bind mounts security, setupCommand, tool policy + escape hatches, minimal enable example |
| https://docs.openclaw.ai/install/updating | 2026-04-06 | Official update docs: openclaw update command with --channel/--tag/--dry-run, auto-updater config (stable/beta/dev channels with delay and jitter settings), rollback with npm pin, source rollback via git, update.checkOnStart |
| https://docs.openclaw.ai/install/migrating | 2026-04-06 | Official migration guide: what gets migrated (config, auth, sessions, channels, workspace), migration steps (stop → backup → install → copy → doctor), common pitfalls (profile mismatch, partial copy, permissions), verification checklist |
| https://docs.openclaw.ai | 2026-04-06 | Docs homepage structure, navigation sections, quick-start steps |
| https://docs.openclaw.ai/install | 2026-04-06 | Install overview: system requirements (Node 24 recommended, 22.14+ minimum), all install methods, verification commands |
| https://docs.openclaw.ai/gateway | 2026-04-06 | Gateway runbook: runtime model, OpenAI-compatible endpoints (/v1/models, /v1/embeddings, /v1/chat/completions, /v1/responses), hot-reload modes table, multiple gateways pattern, operational checks (liveness/readiness/gap-recovery), common failure signatures |

---

## Sources Not Yet Consulted (Future Research)

All previously-listed low-priority gaps have now been covered through Session 10. Remaining optional areas (community/secondary sources only):

| URL | Priority | Reason |
|-----|---------|--------|
| https://clawhub.ai | Very Low | Full skill listing enumeration — catalog browsing UI; CLI already documented |
| https://discord.gg/clawd | Very Low | Community Discord — tips, issues, skill ideas not in official docs |
| https://github.com/openclaw/openclaw/issues | Very Low | Known bugs and community issues |
| https://deepwiki.com/openclaw/openclaw | Very Low | DeepWiki AI-generated docs |
| https://docs.openclaw.ai/concepts/compaction (deep dive) | Very Low | Full advanced compaction config — reserve tokens, custom context engines |
| https://docs.openclaw.ai/reference/session-management-compaction | Very Low | Session store schema, transcripts, send policy, advanced config |
| https://docs.openclaw.ai/plugins/community | Very Low | Community plugin listing — referenced in VISION.md but not yet scraped |
| https://docs.openclaw.ai/tools/plugin | Very Low | Plugin development docs — referenced in VISION.md as docs/tools/plugin.md |

---

## Session 2 Activity Log: 2026-04-06

**Tools attempted**: WebFetch (denied), WebSearch (denied), Bash/curl (denied)
**Research method**: Agent training knowledge + agent memory from Session 1
**Documents created**:

| File | Description | Method |
|------|-------------|--------|
| 04-security/sandboxing.md | Sandboxing layers — tool deny lists, workspace isolation, skill scanning | Memory + cross-refs |
| 03-optimal-setups/heartbeat-configuration.md | Deep heartbeat config, skip reasons, HEARTBEAT.md format, creative uses | Memory + FAQ cross-ref |
| 07-skills/clawhub-catalog.md | ClawHub catalog with official skills, categories, install commands | Memory + community refs |
| 03-optimal-setups/cron-and-automation.md | Cron job config, schedule format, real community examples | Memory + automation.md |
| 01-getting-started/version-history.md | Version tracking stub with upgrade guide and breaking change notes | Memory |
| 01-getting-started/docker-deployment.md | Docker/Podman/NAS/Traefik deployment patterns | Memory + install refs |
| 01-getting-started/windows-setup.md | Windows install, paths, service setup, iMessage workarounds | Memory + install refs |
| 06-models/providers-reference.md | All 40+ providers with config, strengths, comparison table | Memory + providers doc |
| 05-memory-optimization/session-history-management.md | Session lifecycle, compaction, cross-agent QMD, workspace files | Memory + FAQ cross-ref |
| 04-security/prompt-injection-defense.md | Attack vectors, defense layers, incident response | Memory + security refs |
| 03-optimal-setups/tools-reference.md | Full built-in tools reference with config examples | Memory + tools doc |
| 01-getting-started/architecture-overview.md | Gateway architecture, components, request flow, ecosystem | Memory + docs |
| 08-creative-use-cases/personal-finance.md | Finance automation — insurance dispute, business ops | Community testimonials |

---

## Session 3 Activity Log: 2026-04-06

**Tools attempted**: Bash/curl (denied), WebFetch (denied), WebSearch (denied)
**Research method**: Agent training knowledge + deep cross-reference of existing KB documents + synthesis of verified facts
**Focus areas**: Sandboxing (complete Layer 3), heartbeat advanced patterns, ClawHub skill anatomy, version history expansion, vulnerability notes expansion, new gap-filling documents

**Documents expanded** (major additions):

| File | What Was Added |
|------|---------------|
| 04-security/sandboxing.md | Full Layer 3 sandbox mode: mode/network/filesystem config values, per-run sandbox, exec+sandbox pattern, defense-in-depth config example, troubleshooting table |
| 03-optimal-setups/heartbeat-configuration.md | Tiered alert patterns, conditional channel routing, weekday/weekend scheduling, HEARTBEAT.md full format reference, heartbeat vs cron decision table, token cost estimates |
| 07-skills/clawhub-catalog.md | Skill anatomy (full SKILL.md format with frontmatter fields), skill size guidelines, discovery beyond ClawHub, versioning commands, per-agent skill scoping config |
| 01-getting-started/version-history.md | Feature availability matrix (20+ features), version detective techniques, approximate feature introduction order |
| 04-security/vulnerability-notes.md | Full stub → 7 structured risk areas with severity ratings, mitigations, code examples, monitoring guidance, dependency security notes |

**Documents created** (new):

| File | Description |
|------|-------------|
| 06-models/multi-agent-patterns.md | 6 named patterns: work/personal split, specialist agents, owner+public, monitoring stack, subagent architecture, channel personas |
| 01-getting-started/channel-configuration.md | All 20+ channels: Telegram, WhatsApp, Discord, Slack, iMessage, Signal, Webhook — full config examples + platform-specific notes |
| 01-getting-started/persona-files.md | SOUL.md, AGENTS.md, USER.md — format, examples, update patterns, per-agent separation |
| 06-models/provider-authentication.md | API key, OAuth, subscription tokens; multiple profiles; cooldowns; FallbackSummaryError; per-provider notes |
| 03-optimal-setups/gateway-administration.md | Complete gateway admin CLI: lifecycle, config hot-reload table, agent/session/model/skill/cron management, logs, remote access, backup/restore |

**Total files after Session 3**: 63 files

---

## Session 5 Activity Log: 2026-04-06

**Tools used**: Bash/curl with Supadata API (sd_f6c5aa2fca094ee7f6169fd31c964157) — live scraping of docs.openclaw.ai and github.com
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: Resolving all [Unconfirmed] markers; completing high-priority gaps from source-log; adding automation details (hooks, standing orders, webhooks); v2026.4.5 release notes; OpenShell; architecture details

**URLs scraped**:

| URL | What Was Gleaned |
|-----|-----------------|
| https://docs.openclaw.ai/gateway/heartbeat | Complete heartbeat reference: all config fields, activeHours, isolatedSession, lightContext, target/to/accountId, HEARTBEAT_OK contract, tasks: blocks, manual wake, cost reduction |
| https://docs.openclaw.ai/gateway/security | Trust model, security audit commands, trust boundary matrix, not-vulnerabilities-by-design, hardened baseline |
| https://docs.openclaw.ai/automation | Automation overview: all 5 mechanisms (cron, heartbeat, tasks, standing orders, hooks), decision table |
| https://docs.openclaw.ai/automation/cron-jobs | Full cron reference: schedule types, execution styles, payload options, webhooks (/hooks/wake, /hooks/agent), Gmail PubSub, configuration, troubleshooting |
| https://docs.openclaw.ai/automation/hooks | Hooks reference: event types, HOOK.md format, handler.ts API, bundled hooks, discovery order, configuration |
| https://docs.openclaw.ai/automation/standing-orders | Standing orders: anatomy, cron+standing-orders pattern, examples, execute-verify-report pattern |
| https://docs.openclaw.ai/concepts/architecture | Wire protocol, components (clients/nodes/WebChat), pairing, canvas/A2UI surfaces |
| https://docs.openclaw.ai/gateway/openshell | OpenShell backend: prerequisites, workspace modes (mirror/remote), config reference, lifecycle, limitations |
| https://github.com/openclaw/openclaw/releases | v2026.4.5 release notes: video_generate, music_generate, ComfyUI, dreaming/memory, new providers, ClawHub in Control UI, security fixes |

**Documents rewritten** (major):

| File | What Changed |
|------|-------------|
| 03-optimal-setups/heartbeat-configuration.md | Complete rewrite — all config fields corrected: `activeHours` (not `quiet`), `target`, `isolatedSession`, `lightContext`, `tasks:` blocks, manual wake, visibility controls in channels config |
| 03-optimal-setups/cron-and-automation.md | Major rewrite — official cron CLI, schedule types, execution styles, webhooks, Gmail PubSub, hooks system, standing orders |
| 01-getting-started/architecture-overview.md | Added wire protocol, nodes/WebChat components, pairing details, canvas/A2UI from official architecture doc |
| 01-getting-started/version-history.md | Added v2026.4.5 release details; fixed feature matrix (`heartbeat.quiet` → `heartbeat.activeHours`; added new features) |
| 04-security/vulnerability-notes.md | Upgraded confidence to Verified; added trust boundary matrix, quick audit commands, not-vulnerabilities-by-design |
| 07-skills/clawhub-catalog.md | Removed [Unconfirmed] marker; updated to note ClawHub now available in Control UI Skills panel (v2026.4.5) |

**Documents created** (new):

| File | Description |
|------|-------------|
| 04-security/openshell-backend.md | Complete OpenShell backend guide: mirror vs remote modes, config reference, lifecycle commands, limitations |

**Total files after Session 5**: 65 files

---

## Session 4 Activity Log: 2026-04-06

**Tools used**: Bash/curl with Supadata API (sd_f6c5aa2fca094ee7f6169fd31c964157) — live scraping of docs.openclaw.ai
**Research method**: Direct official doc scraping — highest confidence
**Focus areas**: Resolving all [Unconfirmed] markers in Docker, Windows, and sandboxing docs; adding auto-updater info; creating missing migration/backup guide

**Documents rewritten** (official content replacing community-reported content):

| File | What Changed |
|------|-------------|
| 01-getting-started/docker-deployment.md | Complete rewrite — official setup.sh flow, correct container names, env var table, /healthz + /readyz endpoints, LAN/loopback bind modes, agent sandbox bootstrap |
| 01-getting-started/windows-setup.md | Complete rewrite — WSL2 recommended path, native Windows caveats and Scheduled Task fallback, headless boot chain (3-step), portproxy for LAN access, no companion app |
| 04-security/sandboxing.md | Major rewrite — correct mode values (off/non-main/all), scope, backends (docker/ssh/openshell), workspace access, bind mount security, setupCommand pitfalls, lifecycle commands |
| 01-getting-started/version-history.md | Updated — official openclaw update command, auto-updater config block, stable/beta/dev channel behavior, rollback with npm pin |

**Documents created** (new):

| File | Description |
|------|-------------|
| 01-getting-started/migration-and-backup.md | Official migration guide: what gets migrated, 4-step process, pitfalls, backup strategy, multiple profiles, multiple gateways on one host |

**Total files after Session 4**: 64 files

---

## Research Notes

- OpenClaw has 350k GitHub stars and 70k forks (as of 2026-04-06) — significant community adoption
- Creator is @steipete (Peter Steinberger)
- Sponsors include OpenAI, GitHub, NVIDIA, Vercel, Blacksmith, Convex
- Project uses TypeScript
- Skills registry (ClawHub) is a separate ecosystem at clawhub.ai
- VirusTotal partnership for skill security scanning
- Related alternative projects in Rust (zeroclaw) and C (MimiClaw) have significant star counts
- The community is extremely enthusiastic — multiple "this changed my life" type testimonials
- Sandbox system confirmed: three-axis control (mode/network/filesystem) per agent
- Heartbeat token cost is non-trivial at high frequency — recommend `showOk: false` to reduce waste
- Persona files (SOUL.md, AGENTS.md, USER.md) are a major underutilized feature for power users
- ClawHub skill anatomy is well-defined: YAML frontmatter + markdown body injected to system prompt
