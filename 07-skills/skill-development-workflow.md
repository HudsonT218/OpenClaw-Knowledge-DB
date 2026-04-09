# Skill Development Workflow

**Last Updated**: 2026-04-08
**Confidence**: Verified (install mechanics, hot-reload) + Community-reported (workflow patterns)
**Sources**:
- https://docs.openclaw.ai/tools/skills
- https://docs.openclaw.ai/tools/creating-skills
- https://clawhub.ai

## Overview

This document describes the full end-to-end workflow for developing a custom OpenClaw skill — from initial idea to a production-ready, published skill. It covers the development loop, testing techniques, debugging strategies, and publication to ClawHub.

---

## Prerequisites

- OpenClaw installed and gateway running (`openclaw status`)
- A text editor
- Familiarity with Markdown and YAML frontmatter
- (For publishing) A ClawHub account at https://clawhub.ai

---

## Step 1: Plan Your Skill

Before writing, answer these questions:

1. **What does the agent need to do differently?** Describe the behavior in one sentence.
2. **When should this skill activate?** What triggers or conditions make it relevant?
3. **What tools does the agent need?** (`exec`, `browser`, `web_search`, `files`, etc.)
4. **What are the expected inputs and outputs?** Give 2-3 concrete examples.
5. **Are there gating conditions?** (requires a specific binary, env var, or config key)

A well-scoped skill does one thing well. If you find yourself writing a skill that covers 5 different behaviors, split it.

---

## Step 2: Create the Skill Directory

```bash
# Choose a slug -- lowercase, hyphens, no spaces
mkdir -p ~/.openclaw/skills/my-skill/
touch ~/.openclaw/skills/my-skill/SKILL.md
```

Or create it in your workspace for agent-specific scoping:
```bash
mkdir -p ~/.openclaw/workspace/skills/my-skill/
touch ~/.openclaw/workspace/skills/my-skill/SKILL.md
```

---

## Step 3: Write the SKILL.md

Use this template:

```markdown
---
name: my-skill
description: One-line description shown in skill picker and ClawHub
version: 0.1.0
author: your-name

# Optional gating
openclaw:
  requires:
    binary: []      # e.g., ["git", "ffmpeg"]
    env: []         # e.g., ["MY_API_KEY"]
    config: []      # e.g., ["plugins.entries.my-plugin"]
---

# My Skill

## When to use this skill
Describe the exact conditions under which the agent should apply this skill.
Be specific -- vague triggers cause false activations.

Example triggers:
- "When the user asks about [topic]"
- "When the user sends a file with extension .xyz"
- "When the user asks you to [action] in [context]"

## How to use it

1. [First step -- be explicit about what tool to call]
2. [Second step]
3. [Third step -- include error handling notes]

## Examples

### Example 1: [Scenario name]
Input: "..."
Expected behavior: ...

### Example 2: [Scenario name]
Input: "..."
Expected behavior: ...

## Output format
Describe how to format the response (markdown, plain text, table, etc.)

## Error handling
If [condition fails], respond with: "..."
```

---

## Step 4: Test the Skill in Development

### Hot-Reload (No Restart Needed)

OpenClaw watches skill directories and reloads when `SKILL.md` changes. Edit the file and the next message to the agent will use the updated skill.

```bash
# Confirm skill is loaded
openclaw skills list

# Check it appears in the expected agent
openclaw agent inspect main
```

### Send Test Messages

In your messaging app (or via webhook/CLI), send messages that should trigger the skill:

```bash
# Send a test message via CLI
openclaw agent send --agent main "Trigger my new skill with this test message"
```

### View Agent Reasoning

Enable thinking visibility to see whether the agent is applying the skill:
```
/debug   # in chat -- shows model reasoning (if supported)
```

Or check logs:
```bash
openclaw logs --agent main --follow --grep "my-skill"
```

---

## Step 5: Iterate on the Skill

Common issues and how to fix them:

| Problem | Likely Cause | Fix |
|---------|-------------|-----|
| Skill never activates | "When to use" trigger too narrow | Broaden the trigger description |
| Skill activates on wrong messages | "When to use" too vague | Add negative examples or narrowing conditions |
| Agent ignores the instructions | Instructions too long/complex | Simplify; break into numbered steps |
| Wrong output format | Format section missing or unclear | Add an explicit output format section with an example |
| Tool call fails | Wrong tool name | Check tool name against `openclaw tools list` |
| Skill causes slow responses | Too many instructions | Trim; move context to USER.md or per-session context |

### Token Cost Check

```bash
# Check how many tokens the skill adds
openclaw status   # compare total prompt size with/without skill
```

Target: a well-written skill adds 200-800 tokens. If your skill is adding 2000+ tokens, trim it.

---

## Step 6: Scope the Skill Appropriately

Decide whether the skill should be:

1. **Global** (all agents): Place in `~/.openclaw/skills/`
2. **Per-agent** (workspace-scoped): Place in `~/.openclaw/workspace-<agent>/skills/`
3. **Config-scoped** (only listed agents): Use `agents[].skills` in config

Config scoping example:
```json5
{
  agents: {
    defaults: {
      skills: ["github", "tasks"],         // base skills for all agents
    },
    list: [
      {
        id: "coding",
        skills: ["github", "tasks", "my-skill"],  // adds my-skill only here
      },
      {
        id: "personal",
        skills: ["tasks"],                  // my-skill not available here
      },
    ],
  },
}
```

---

## Step 7: Version the Skill

Once the skill is working well, increment the version number before sharing or publishing:

```yaml
---
name: my-skill
version: 1.0.0   # bump from 0.x.x to 1.0.0 when ready for production
---
```

Versioning conventions:
- `0.x.x` — development / unstable
- `1.0.0` — initial stable release
- `1.0.1` — bug fix
- `1.1.0` — new feature, backward compatible
- `2.0.0` — breaking change (e.g., renamed fields, changed trigger behavior)

---

## Step 8: Publish to ClawHub (Optional)

Share your skill with the OpenClaw community:

```bash
# Install the ClawHub CLI
npm install -g clawhub

# Authenticate
clawhub login

# From your skill directory
cd ~/.openclaw/skills/my-skill/
clawhub publish .
```

Publishing requirements:
- `name`, `description`, `version`, `author` all set in frontmatter
- Meaningful description (shown in the ClawHub catalog)
- At least one concrete example in the skill body
- No hardcoded secrets or user-specific file paths

After publishing, others can install with:
```bash
openclaw skills install my-skill
```

---

## Skill Development Checklist

- [ ] Skill slug is lowercase with hyphens
- [ ] `description` field is one clear sentence
- [ ] "When to use" section has specific, testable triggers
- [ ] Instructions are numbered steps (not paragraphs)
- [ ] At least 2 concrete input/output examples included
- [ ] Output format is explicitly specified
- [ ] Error handling notes are included
- [ ] Gating conditions set (`requires.binary`, `requires.env`) where applicable
- [ ] Token cost checked (target: < 800 tokens added)
- [ ] Tested with real messages across 3+ different phrasings
- [ ] Version set appropriately
- [ ] Scoped to the right agents (global vs per-agent vs config-scoped)

---

## Related Topics

- [custom-skill-creation.md](custom-skill-creation.md) — SKILL.md format reference
- [clawhub-catalog.md](clawhub-catalog.md) — ClawHub catalog and publishing
- [skill-pairing-guide.md](skill-pairing-guide.md) — Combining skills effectively
- [skill-troubleshooting.md](skill-troubleshooting.md) — Debugging skill loading
- [../05-memory-optimization/context-window-optimization.md](../05-memory-optimization/context-window-optimization.md) — Token cost management
