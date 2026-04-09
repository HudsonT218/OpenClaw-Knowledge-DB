# Content Creation with OpenClaw

**Last Updated**: 2026-04-06
**Confidence**: Community-reported
**Sources**:
- https://openclaw.ai (community showcase)
- https://docs.openclaw.ai/tools/skills
- https://clawhub.ai

## Overview

OpenClaw is well-suited as a long-running creative partner for writers, marketers, podcasters, and media creators. Because it is always-on and has persistent workspace memory, it can maintain project context, style guides, and ongoing creative work across multiple sessions.

---

## Core Capabilities for Content Creation

| Capability | How OpenClaw Delivers |
|------------|----------------------|
| Persistent project memory | `AGENT.md` and workspace files persist between sessions |
| Long-form drafting | Large context windows + session compaction |
| Multi-format output | Markdown, HTML, JSON, structured docs |
| Image generation | `image_generate` tool via providers like fal, DALL-E, ComfyUI |
| TTS narration | `tts` tool for audio/podcast drafts |
| Web research | Web tools for fact-checking and sourcing |
| Scheduled publishing prep | Cron jobs for content calendar management |

---

## Setting Up a Content Creation Workspace

### AGENT.md for a Writer Agent

Create `~/openclaw-workspaces/content/AGENT.md`:

```markdown
# Content Creation Agent

## Identity
You are a professional content creation assistant. You maintain my brand voice,
track all active projects, and help produce polished work.

## Brand Voice
- Tone: Conversational but authoritative
- Avoid jargon unless technical audience is specified
- Oxford comma always
- No em dashes in headers
- Reading level: 8th grade for general; technical where appropriate

## Active Projects
- Blog: Weekly newsletter "The Dispatch" (2,000 words, Thursdays)
- Podcast: "Deep Cuts" (show notes, episode descriptions)
- Social: LinkedIn (long-form) and Twitter/X (threads)

## File Structure
- /drafts/ — in-progress work
- /published/ — finished pieces with publish date
- /ideas/ — topic backlog
- /brand/ — voice guide, style rules, templates

## Workflow
1. New ideas go to /ideas/backlog.md
2. Assigned pieces get a draft file in /drafts/
3. When approved, move to /published/
```

### Recommended Skills

```bash
openclaw skills install web-research     # research and fact-checking
openclaw skills install obsidian         # if using Obsidian for notes
openclaw skills install github           # for version-controlled writing
```

---

## Blog and Newsletter Workflows

### Generating Article Drafts

```
"Draft a 1,500-word article on [topic] for The Dispatch. 
Use the brand voice from AGENT.md. 
Structure: hook → 3 main points → call to action.
Save the draft to /drafts/dispatch-[date]-[topic].md"
```

### Content Calendar Management

```json5
// Cron-based content reminders
{
  gateway: {
    cron: {
      jobs: [
        {
          id: "newsletter-prep",
          schedule: "0 9 * * 1",   // Monday 9am
          message: "It's Monday — help me plan this week's newsletter. Check /ideas/backlog.md for queued topics, review what went out last week in /published/, and suggest the best topic for Thursday's issue.",
        },
        {
          id: "draft-deadline",
          schedule: "0 14 * * 3",  // Wednesday 2pm
          message: "Newsletter draft is due tomorrow. Check /drafts/ for this week's draft. If it exists, review and suggest improvements. If it doesn't, prompt me to start now.",
        },
      ],
    },
  },
}
```

### Multi-Format Repurposing

Ask once, get multiple formats:

```
"Take the draft in /drafts/dispatch-2026-04-06-ai-trends.md and:
1. Write a 5-tweet thread version
2. Write a LinkedIn post version (800 words, more formal)
3. Write 3 possible email subject lines for the newsletter
Save all versions as separate files in /drafts/"
```

---

## Podcast and Audio Workflows

### Show Notes Generation

```
"I just recorded episode 47 of Deep Cuts. The guest was [name] and we discussed
[topics]. Generate:
- Show notes (400 words)
- Chapter markers with timestamps (I'll fill in timestamps)
- 5 pull quotes for social
- Episode description for Spotify/Apple (150 words max)
Save to /drafts/deep-cuts-ep47/"
```

### Script Drafting with TTS Preview

```
"Draft an intro script for episode 47. Keep it under 90 seconds when read aloud.
Then read it to me as a voice message so I can hear how it sounds."
```

The agent will draft the script, then call the `tts` tool to deliver an audio preview.

### Transcript Processing

If you provide a raw transcript (paste or file):

```
"Here's the raw transcript from episode 47 [paste or attach file].
Clean it up — remove filler words, fix grammar, add paragraph breaks.
Then extract the 10 most quotable moments and save them to /content/ep47-quotes.md"
```

---

## Social Media Workflows

### Thread Generation

```
"Write a Twitter/X thread about [topic] based on the article in /published/[file].
7-10 tweets. Hook in tweet 1 must be a bold claim or surprising stat.
Each tweet should stand alone. End with a CTA pointing to the full article."
```

### LinkedIn Long-Form

```
"Adapt the newsletter piece from /published/[file] into a LinkedIn post.
More personal tone — add a story opener. 600-800 words.
End with a question to drive comments."
```

### Content Calendar from Backlog

```
"Look at /ideas/backlog.md. I need 4 weeks of LinkedIn content — 3 posts per week.
Assign topics from the backlog, fill gaps with suggested new topics,
and output a content calendar in a markdown table."
```

---

## Image Generation for Content

### Generating Featured Images

```
"Generate a featured image for the article about AI trends.
Style: clean, minimal, tech aesthetic. No text in the image.
Dimensions: 1200x630 (standard blog featured image ratio).
Save to /assets/dispatch-2026-04-06-featured.png"
```

Provider config for image generation:

```json5
{
  agents: {
    defaults: {
      tools: {
        image_generate: {
          provider: "openai",     // openai | fal | replicate | comfyui
          model: "dall-e-3",
          size: "1792x1024",
          quality: "standard",   // standard | hd
        },
      },
    },
  },
}
```

### Social Card Generation

```
"Create a social card image for this quote:
'[quote text]'
Use a dark blue gradient background, white text, minimal design.
Dimensions: 1080x1080 for Instagram."
```

---

## Style Guide Enforcement

Create a `brand-voice.md` in your workspace that the agent references:

```markdown
# Brand Voice Guide

## Tone
- Warm and direct — like talking to a smart friend
- No corporate speak. Never write "leverage", "synergy", or "circle back"
- Use contractions (it's, we're, don't)

## Structure
- Short paragraphs (2-4 sentences max)
- Subheadings every 300 words
- One idea per paragraph

## Grammar Rules
- Oxford comma: always
- Em dash: use for asides — like this
- Numbers under 10: spell out

## Banned Phrases
- "In conclusion"
- "It's important to note"
- "At the end of the day"
- "Game-changer"
```

Reference it explicitly in prompts:

```
"Draft this article following the rules in /brand/brand-voice.md"
```

Or reference it in `AGENT.md` so the agent always knows about it.

---

## Long-Form Writing Projects

### Book or Long Report

Structure the workspace for a large project:

```
~/openclaw-workspaces/book-project/
├── AGENT.md              # project context, style, current chapter
├── outline.md            # full book outline
├── chapters/
│   ├── ch01-draft.md
│   ├── ch02-draft.md
│   └── ...
├── research/             # source notes
├── characters.md         # character notes (for fiction)
└── revision-notes.md     # feedback to incorporate
```

```
"Continue chapter 3 from where we left off in /chapters/ch03-draft.md.
Reference the character descriptions in /characters.md.
Write the next 1,000 words, staying consistent with the voice from chapters 1 and 2."
```

### Research-to-Draft Pipeline

```
"Research [topic] using web search. Find 5 credible sources. 
Save notes to /research/[topic]-notes.md.
Then draft a 1,200-word article based on your research.
Cite sources inline as footnotes."
```

---

## Heartbeat for Content Creators

```markdown
# HEARTBEAT.md

## Daily (9am)
- Check /ideas/backlog.md for any items tagged "urgent"
- Review any drafts in /drafts/ that haven't been updated in 3+ days
- Send me a reminder if a deadline is approaching (check /schedule.md)

## Weekly (Monday 8am)
- Review last week's published content in /published/
- Suggest 3 new content ideas based on what performed well
- Update the content calendar in /calendar.md
```

---

## Related Topics
- [automation.md](automation.md) — Cron and heartbeat scheduling
- [../07-skills/skill-pairing-guide.md](../07-skills/skill-pairing-guide.md) — Skill combinations for content work
- [../03-optimal-setups/voice-and-speech.md](../03-optimal-setups/voice-and-speech.md) — TTS for audio content
- [../10-tips-and-tricks/power-user-tips.md](../10-tips-and-tricks/power-user-tips.md) — Multi-model usage for creative tasks
