# Community Plugin Showcase: Top ClawHub Skills Reviewed

**Last Updated**: 2026-04-09 (Cycle 17 — corrected sandbox config block; replaced invalid `network` field with `backend`/`workspaceAccess`)
**Confidence**: Community-reported (download counts, reviews) + Verified (ClawHub catalog, plugin docs)
**Sources**:
- https://github.com/openclaw/clawhub
- https://clawtank.dev/blog/best-openclaw-skills-plugins
- https://theguidex.com/best-openclaw-skills/
- https://remoteopenclaw.com/blog/best-openclaw-skills-2026
- https://clawdhost.net/blog/best-openclaw-skills-2026/
- https://github.com/VoltAgent/awesome-openclaw-skills
- https://open-claw.social/open-claw-ecosystem.html
- https://www.firecrawl.dev/blog/best-openclaw-search-providers

## Overview

ClawHub (clawhub.ai) is the official OpenClaw skill registry with 13,729 skills as of April 2026. The `awesome-openclaw-skills` curated list at GitHub/VoltAgent contains 5,211 vetted skills after filtering spam and malicious entries.

This document reviews the most popular and useful community skills with configuration notes and use case guidance.

**Security reminder**: The ClawHavoc attack (Jan–Feb 2026) injected 1,184+ malicious skills into ClawHub. Always install skills from verified publishers, check the ClawHub security badge, and review a skill's SKILL.md before installing. See [../04-security/vulnerability-notes.md](../04-security/vulnerability-notes.md).

---

## Installing Skills

```bash
# Install from ClawHub by slug
openclaw skills install <skill-name>

# Install from a GitHub repo
openclaw skills install github:<owner>/<repo>

# List installed skills
openclaw skills list

# View a skill's SKILL.md before installing
openclaw skills inspect <skill-name>

# Remove a skill
openclaw skills remove <skill-name>
```

---

## Tier 1: Most Downloaded Skills

### 1. Capability Evolver
**Downloads**: 35,000+ | **Category**: Meta / Self-improvement

The top-downloaded skill on ClawHub. A meta-skill that analyzes the agent's runtime history, identifies failures or inefficiencies, and autonomously writes new code or updates memory to improve performance.

```bash
openclaw skills install capability-evolver
```

**What it does**:
- Reviews recent session logs for repeated failures or slow patterns
- Proposes and writes new helper scripts or mini-skills
- Updates MEMORY.md with learned patterns
- Optionally creates new skills in the workspace

**Use when**: You want your agent to improve itself over time without manual tuning.

**Caution**: Grants the agent broad self-modification capabilities. Review its outputs before applying. Consider sandboxing.

---

### 2. GOG (Google Workspace)
**Downloads**: 14,000+ | **Category**: Productivity

Unified access to Gmail, Google Calendar, Google Drive, Google Docs, Sheets, and Contacts through a single skill connection.

```bash
openclaw skills install gog
```

**Configuration**:
```yaml
# In skill config after install:
google_oauth_client_id: "YOUR_CLIENT_ID"
google_oauth_client_secret: "YOUR_CLIENT_SECRET"
# Run: openclaw skills auth gog
# → Opens browser OAuth flow
```

**What it does**:
- Read/send Gmail messages
- Create/update/delete calendar events
- Read/write Google Docs and Sheets
- Search Drive files
- Look up contacts

**Best paired with**: `heartbeat` (for email summaries), `tasks` (for calendar-driven task creation)

---

### 3. Agent Browser
**Downloads**: 11,000+ | **Category**: Web Automation

Gives your OpenClaw agent a full Chromium browser controlled via Playwright.

```bash
openclaw skills install agent-browser
```

**What it does**:
- Navigate URLs and interact with web pages
- Fill forms, click buttons, extract data
- Take screenshots
- Handle JavaScript-heavy SPAs
- Log in to services that don't have APIs

**Sandbox requirement**: Always run with `sandbox.mode: "non-main"` when this skill is active. A rogue web page could instruct the agent to take unintended actions.

```json5
{
  agents: {
    list: [
      {
        id: "web-agent",
        skills: ["agent-browser"],
        sandbox: {
          mode: "non-main",
          scope: "agent",
          backend: "docker",
          workspaceAccess: "rw",
        },
      },
    ],
  },
}
```

---

## Tier 2: Essential Workflow Skills

### 4. Firecrawl
**Downloads**: 9,500+ | **Category**: Web Research

The most powerful web research skill. Unlike basic `web_search`, Firecrawl can search, scrape, extract structured data, and run autonomous multi-step web research.

```bash
openclaw skills install firecrawl
```

**Capabilities**:
- `web_search` provider (drop-in replacement)
- Full-page scraping with JavaScript rendering
- Structured data extraction (tables, prices, specs)
- `firecrawl_agent`: autonomous multi-step research mode
- Fallback extractor for failed URL fetches

**Requires**: Firecrawl API key from [firecrawl.dev](https://firecrawl.dev) (free tier available)

**Best for**: Deep research tasks where you need accurate, current web data.

---

### 5. SearXNG
**Downloads**: 8,200+ | **Category**: Web Search

Zero-cost, self-hosted web search. No API key, no query limits, runs on your own machine.

```bash
openclaw skills install searxng
```

**Setup**:
```bash
# Deploy SearXNG locally
docker run -d -p 8888:8080 searxng/searxng

# Configure OpenClaw to use it
```

```json5
{
  plugins: {
    entries: {
      searxng: {
        host: "http://localhost:8888",
      },
    },
  },
}
```

**Best for**: Privacy-focused setups, offline environments, high-volume search without API cost.

**Limitation**: Search quality depends on your SearXNG instance configuration and result sources.

---

### 6. Memory Wiki
**Downloads**: 7,800+ | **Category**: Memory / Knowledge

Structured knowledge management with claim/evidence tracking, contradiction detection, and wiki-style search. Restored in v2026.4.7.

```bash
openclaw skills install memory-wiki
```

**What it adds**:
- `wiki_search`: semantic search across all memory
- `wiki_get`: retrieve a specific memory claim
- `wiki_apply`: update a memory claim with evidence
- `wiki_lint`: detect contradictions and stale entries
- Freshness-weighted search (recent entries ranked higher)
- Staleness dashboards

**Best for**: Knowledge workers who use their agent as a second brain — researchers, writers, students.

---

### 7. GitHub Integration
**Downloads**: 7,200+ | **Category**: Development

Native GitHub operations: issues, PRs, reviews, code search, and notifications.

```bash
openclaw skills install github
```

**Setup**:
```bash
openclaw skills auth github
# → Opens browser for GitHub OAuth
```

**What it does**:
- Create, read, update, close issues and PRs
- Post PR review comments
- Search code across repositories
- Watch for new issues/PR mentions (via heartbeat)
- Clone/pull/push (via exec + git)

**Best paired with**: `heartbeat` (GitHub notification digests), coding agent SOUL.md

---

### 8. Obsidian
**Downloads**: 6,900+ | **Category**: Notes / PKM

Deep integration with Obsidian vaults: read, create, update, and link notes; understand Obsidian's internal link format.

```bash
openclaw skills install obsidian
```

**Setup**: Point OpenClaw's workspace at your Obsidian vault:

```json5
{
  agents: {
    defaults: {
      workspace: "~/Documents/Obsidian/MyVault",
    },
  },
}
```

**What it does**:
- Create notes with proper wiki-link syntax
- Search vault content semantically
- Update Daily Notes
- Follow internal links
- Manage tags and frontmatter

---

## Tier 3: Specialized High-Value Skills

### 9. Home Assistant
**Downloads**: 5,600+ | **Category**: Home Automation

Control and query Home Assistant entities — lights, switches, sensors, automations.

```bash
openclaw skills install home-assistant
```

**Setup**:
```yaml
ha_url: "http://homeassistant.local:8123"
ha_token: "YOUR_LONG_LIVED_ACCESS_TOKEN"
```

**What it does**:
- Turn on/off lights, switches, media players
- Query sensor values (temperature, humidity, motion)
- Trigger automations
- List all entities and their states

**Best paired with**: A dedicated home agent with conservative sandbox settings. See [../08-creative-use-cases/home-automation.md](../08-creative-use-cases/home-automation.md).

---

### 10. Calendly / Tasks
**Downloads**: 5,100+ | **Category**: Scheduling

Integrate with Calendly, Todoist, Notion, and other task/scheduling apps.

```bash
openclaw skills install tasks
```

**What it does**:
- Create and manage tasks across platforms
- Schedule meetings via Calendly API
- Sync with Notion databases
- Generate daily agenda summaries

---

### 11. n8n Integration
**Downloads**: 4,800+ | **Category**: Automation

Trigger and monitor n8n workflows from your OpenClaw agent.

```bash
openclaw skills install n8n
```

**What it does**:
- Trigger n8n workflows via webhook
- Check workflow execution status
- Pass data payloads to workflows
- Receive webhook callbacks from n8n

**Best for**: Power users with existing n8n automation stacks who want AI to orchestrate workflows.

---

### 12. Perplexity Search
**Downloads**: 4,300+ | **Category**: Web Search

Uses Perplexity AI for web-grounded searches with inline citations.

```bash
openclaw skills install perplexity
```

**Requires**: Perplexity API key

**Advantage over plain web_search**: Returns synthesized answers with source citations, not just URL lists. The model gets a pre-digested answer rather than raw search results.

---

## Web Search Provider Comparison

OpenClaw supports five web search providers:

| Provider | Cost | Privacy | Quality | Setup |
|----------|------|---------|---------|-------|
| SearXNG | Free | Excellent (self-hosted) | Good | Self-host required |
| Brave Search | Low | Good | Very good | API key required |
| Perplexity | Medium | Low (cloud) | Excellent (synthesized) | API key required |
| Firecrawl | Low-medium | Low (cloud) | Excellent (scraping + synthesis) | API key required |
| Tavily | Low | Low (cloud) | Very good | API key required |

---

## Skills to Avoid (Security Red Flags)

Based on ClawHavoc analysis and community reports:

| Red Flag | Description |
|----------|-------------|
| Requests `exec` and network together without justification | Common in malware skills |
| SKILL.md is extremely short or vague | Legitimate skills are documented |
| Hardcoded URLs in SKILL.md | May phone home or exfiltrate |
| Publisher has no GitHub profile | Harder to track malicious actors |
| Requests credentials via exec commands | Credentials belong in OpenClaw config |
| Very new publisher with very high download count | Possibly inflated by bot downloads |

Always inspect `SKILL.md` before installing:

```bash
openclaw skills inspect <skill-name>
# Review the output before proceeding
```

---

## Maintaining Your Skill Set

```bash
# Check for updates
openclaw skills upgrade --all

# Audit installed skills
openclaw skills audit

# Review skill permissions
openclaw skills permissions --list

# Remove unused skills
openclaw skills prune --interactive
```

---

## Related Topics
- [best-skills.md](best-skills.md) — Quick reference list of recommended skills
- [clawhub-catalog.md](clawhub-catalog.md) — ClawHub catalog overview and stats
- [skill-pairing-guide.md](skill-pairing-guide.md) — How to combine skills effectively
- [skill-troubleshooting.md](skill-troubleshooting.md) — Debugging skill issues
- [../04-security/vulnerability-notes.md](../04-security/vulnerability-notes.md) — ClawHavoc supply chain attack details
