# OpenClaw as a Research Assistant

**Last Updated**: 2026-04-06
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/tools
- https://openclaw.ai

## Overview

OpenClaw is a powerful research assistant thanks to its built-in web search, browser automation, file I/O, and integration with note-taking tools like Obsidian.

## Built-in Research Tools

| Tool | Capability |
|------|-----------|
| `web_search` | General web search |
| `x_search` | Search X/Twitter posts |
| `web_fetch` | Fetch and parse any URL |
| `browser` | Full browser control — navigate, click, screenshot |
| `pdf` | Process PDF documents |
| `read/write` | File I/O in workspace |

## Research Workflows

### Deep Research on a Topic

```
"Research the current state of room-temperature superconductors. 
Find the 5 most important papers from the last year, 
summarize each, and save a report to my workspace."
```

Result: Agent searches web, fetches papers, summarizes, writes `research-superconductors-2026.md` to workspace.

---

### Competitive Intelligence

```
"Research my competitors in the [market] space:
- Pricing pages
- Feature lists  
- Recent news/announcements
- Product reviews

Create a comparison table and save it to my workspace."
```

---

### Obsidian Second Brain

Community example (@christinetyip):
> "Builds my second brain while I chat. Memory moves across agents."

Setup:
1. Set workspace to your Obsidian vault
2. Agent automatically creates/updates notes based on conversations
3. Notes link to each other using `[[wiki-links]]`

```json5
{
  agents: {
    defaults: {
      workspace: "~/Documents/Obsidian/MyVault",
    },
  },
}
```

Skills to pair:
- `obsidian` skill for note management
- `web-research` skill for structured web research

---

### Literature Review

```
"Search for academic papers on [topic]. 
For each paper found:
1. Get the title, authors, abstract, and key findings
2. Create a note in my Obsidian vault with a structured summary
3. Add it to my literature-review.md index file"
```

---

### Daily News Briefing

```json5
{
  gateway: {
    cron: {
      jobs: [{
        id: "news-briefing",
        schedule: "0 7 * * *",
        message: "Search for today's top news in: AI/ML, tech industry, my local area. Summarize in 5 bullet points each. Send via Telegram."
      }]
    }
  }
}
```

---

### Research on Demand via Telegram

```
You → Telegram → OpenClaw:
"Research the funding history of Anthropic and create a timeline"

OpenClaw:
→ Searches web for Anthropic funding rounds
→ Finds crunchbase, techcrunch, etc.
→ Creates structured timeline
→ Sends you a summary + saves full report to workspace
```

---

## Perplexity Integration

For research-heavy setups, use Perplexity as a provider (has built-in web search):

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-sonnet-4-6",
        fallbacks: ["perplexity/sonar-pro"],  // great for research queries
      },
    },
  },
}
```

---

## Browser-Based Research

For content that requires JavaScript rendering or login:

```
"Go to [URL], log in with my credentials from the 1Password skill,
navigate to the reports section, and download the Q4 2025 report."
```

The `browser` tool can:
- Navigate to any URL
- Click elements
- Take screenshots (great for visual content)
- Fill forms
- Execute JavaScript

---

## Related Topics
- [automation.md](automation.md) — Schedule recurring research
- [community-showcase.md](community-showcase.md) — Real use cases
- [../07-skills/best-skills.md](../07-skills/best-skills.md) — Research skills
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Best models for research
