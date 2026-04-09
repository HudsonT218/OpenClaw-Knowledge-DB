# OpenClaw as a Research Assistant

**Last Updated**: 2026-04-08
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

---

## Research Workflow Patterns

### Pattern 1: Source-Managed Research Report

A disciplined multi-step workflow that tracks every source:

```
You: "Research the current state of solid-state batteries. 
     Track your sources, rate credibility, and flag contradictions."

Agent:
Step 1 — web_search: "solid state batteries 2025 2026 commercial"
Step 2 — For each result: web_fetch the page, extract key claims
Step 3 — x_search: recent posts from known battery researchers
Step 4 — Fetch any arXiv or Nature links found in search results
Step 5 — Write sources.md: URL, date, key claims, credibility (1-5)
Step 6 — Write report.md: synthesis, contradictions highlighted
Step 7 — Send you a Telegram summary with the full report in workspace
```

Sources file structure the agent can maintain:
```markdown
# Research Sources — Solid State Batteries
| # | URL | Date | Key Claim | Credibility |
|---|-----|------|-----------|-------------|
| 1 | nature.com/... | 2026-01-15 | Toyota hits 1000 cycles | 5/5 |
| 2 | techcrunch.com/... | 2026-02-03 | Solid Power delays | 3/5 |
...
```

---

### Pattern 2: Ongoing Market Watch

Set up recurring research with delta detection — only alert when something new happens:

```markdown
# HEARTBEAT.md
## Every Monday at 8am
- Search for news about: [competitor names], [your market], [your technology area]
- Compare with last week's brief (saved in workspace/market-watch-prev.md)
- Only message me if there are genuinely new developments
- Save new brief as workspace/market-watch-YYYY-MM-DD.md
- Archive previous brief to workspace/market-watch-archive/
```

```json5
{
  gateway: {
    cron: {
      jobs: [{
        id: "market-watch",
        schedule: "0 8 * * 1",
        message: "Run weekly market watch per HEARTBEAT.md instructions"
      }]
    }
  }
}
```

---

### Pattern 3: Literature Review Automation

For academic or technical research — systematic review across multiple databases:

```
You: "Do a literature review on transformer attention mechanisms from 2023-2026.
     Use Google Scholar, arXiv, and Semantic Scholar.
     Create a structured Obsidian vault with one note per paper."

Agent workflow:
1. Search Google Scholar: site:scholar.google.com "attention mechanism" after:2023
2. Search arXiv via web_fetch: https://arxiv.org/search/?query=attention+mechanism&start=2023
3. For each paper found:
   a. Extract: title, authors, year, abstract, methodology, key findings
   b. Create: ~/Documents/Obsidian/papers/<slug>.md with standard template
   c. Add entry to: ~/Documents/Obsidian/literature-review-index.md
4. Generate: summary.md with themes, contradictions, research gaps
```

Obsidian note template for papers:
```markdown
---
title: "{{title}}"
authors: [{{authors}}]
year: {{year}}
tags: [paper, {{topic}}]
---

## Summary
{{abstract_summary}}

## Key Findings
{{findings}}

## Methodology
{{method}}

## Relevance to My Work
{{notes}}

## Source
{{url}}
```

---

### Pattern 4: Investment / Due Diligence Research

Structured company research workflow:

```
You: "Research [company] for potential investment. 
     Cover: business model, financials, team, competitors, risks."

Agent:
1. Fetch company website, product pages, pricing
2. Search for recent news (last 12 months)
3. Find LinkedIn for team/founder backgrounds (web_fetch)
4. Search Crunchbase or PitchBook for funding history
5. Search for customer reviews on G2, Trustpilot
6. Search X/Twitter for founder and company mentions
7. Look for SEC filings if public
8. Write structured due-diligence.md to workspace
```

---

### Pattern 5: Person Research (For Networking/Sales)

Before a meeting or outreach:

```
"Research [person name] at [company]. 
Find their background, recent writing, public talks, and areas of interest.
Prepare talking points for our meeting tomorrow."
```

Agent searches:
- LinkedIn profile
- Company bio page
- Recent X/Twitter posts
- Published articles or blog posts
- Conference talk videos (transcripts via YouTube)
- Podcast appearances

Output: `prep-notes-[name]-[date].md` in workspace with structured profile + talking points.

---

## Source Management Best Practices

### Workspace Source Log

Maintain a running source log for all research sessions:

```json5
{
  agents: {
    defaults: {
      workspace: "~/Documents/research",
    },
  },
}
```

Instruct the agent in `AGENT.md`:
```markdown
# Research Behavior
- For every research task, maintain a sources.md file in the task subfolder
- Log: URL, date accessed, content summary, credibility rating (1-5)
- Flag sources older than 2 years as potentially outdated
- Prefer primary sources (official docs, papers, official announcements)
  over secondary (blog posts, news articles)
- Note contradictions between sources explicitly
```

---

### Citation Format Preferences

Tell the agent your preferred citation format in AGENT.md:

```markdown
# Citation Format
- Use numbered inline citations: [1], [2]
- Collect all citations in a "## References" section at the end
- Format: [n] Author. "Title." Source. Date. URL.
```

---

## Research-Optimized Model Config

Different research tasks benefit from different models:

```json5
{
  agents: {
    defaults: {
      model: {
        primary: "anthropic/claude-opus-4-6",    // deep analysis, synthesis
        fallbacks: [
          "perplexity/sonar-pro",                // web-connected, great for current events
          "openai/gpt-4.1",                      // broad knowledge, good summarizer
        ],
      },
    },
  },
}
```

Route research tasks explicitly:
- **Perplexity** for: "what happened this week", current events, recent prices
- **Claude Opus** for: synthesis, analysis, long documents, contradictions
- **GPT-4.1** for: quick summaries, structured data extraction

---

## Handling Paywalled Content

Common strategies:
1. **Try the PDF link first**: many papers are on arXiv or ResearchGate for free
2. **Use Google Scholar**: links to open-access versions
3. **DOI.org**: `https://doi.org/<doi>` sometimes redirects to open versions
4. **Semantic Scholar**: `https://api.semanticscholar.org/graph/v1/paper/<id>` — free API with abstracts and references

Instruct the agent:
```
"For each paper, try the DOI link first, then arXiv, 
then Semantic Scholar. Only note 'paywalled' as a last resort."
```

---

## Related Topics
- [automation.md](automation.md) — Schedule recurring research
- [community-showcase.md](community-showcase.md) — Real use cases
- [../07-skills/best-skills.md](../07-skills/best-skills.md) — Research skills
- [../06-models/best-models-ranked.md](../06-models/best-models-ranked.md) — Best models for research
