# Custom Skill Creation

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/skills
- https://docs.openclaw.ai/tools/creating-skills
- https://agentskills.io (AgentSkills format)

## Overview

A skill is a directory containing a `SKILL.md` file with YAML frontmatter and instructions. Skills teach the agent _when and how_ to use tools. OpenClaw uses the **AgentSkills-compatible** format.

## Skill File Structure

```
~/.openclaw/skills/
└── my-skill/
    └── SKILL.md
```

Or in your workspace:
```
~/.openclaw/workspace/
└── skills/
    └── my-skill/
        └── SKILL.md
```

## SKILL.md Format

```markdown
---
name: my-skill
description: What this skill does (shown in skill picker)
version: 1.0.0
author: your-name

# Optional: gating (load-time filters)
openclaw:
  requires:
    binary: ["git"]          # only load if this binary exists
    env: ["MY_API_KEY"]     # only load if this env var is set
    config: ["plugins.entries.my-plugin"]  # only if config key exists
---

# My Skill

## When to use this skill
Describe the conditions under which this skill should activate...

## How to use it
Step by step instructions for the agent...

## Examples
Provide concrete examples of inputs and expected behavior...

## Tools available
- `exec` — for running commands
- `web_search` — for searching
- `message` — for sending messages
```

## Minimal Working Example

```markdown
---
name: weather-check
description: Check weather for any location
version: 1.0.0
---

# Weather Check

## When to use
When the user asks about weather, temperature, forecast, or climate for any location.

## How to use
1. Use `web_search` to search for "weather [location] today"
2. Parse the temperature, conditions, and forecast from results
3. Format a concise summary: current temp, conditions, and 3-day forecast

## Format
Reply in this format:
**Weather in [City]**: [Temp]°C, [Conditions]
**Today**: [high/low, description]
**Tomorrow**: [high/low, description]
```

## Gating (Conditional Loading)

Skills can be conditionally loaded based on environment:

```yaml
---
name: git-skill
openclaw:
  requires:
    binary: ["git"]           # skip if git not installed
---
```

```yaml
---
name: github-skill
openclaw:
  requires:
    env: ["GITHUB_TOKEN"]     # skip if no token set
---
```

```yaml
---
name: brave-search
openclaw:
  requires:
    config: ["plugins.entries.brave"]  # only if Brave plugin is configured
---
```

## Installing Your Custom Skill

```bash
# Install from a local directory
openclaw skills install ./my-skill/

# Or place directly in workspace skills folder
cp -r my-skill ~/.openclaw/workspace/skills/

# Or in shared skills (visible to all agents)
cp -r my-skill ~/.openclaw/skills/
```

## Agent Skill Allowlists

Control which agents have access to which skills:

```json5
{
  agents: {
    defaults: {
      skills: ["github", "weather-check"],  // baseline skills
    },
    list: [
      { id: "coding", skills: ["github", "git-skill", "code-review"] },
      { id: "minimal", skills: [] },  // no skills
    ],
  },
}
```

## Skills Watcher (Auto-Refresh)

OpenClaw watches skill directories and auto-refreshes when `SKILL.md` files change. No gateway restart needed during development.

## Token Impact

Skills add tokens to every session prompt. Keep skills focused and concise to minimize token overhead. Use gating to exclude skills that aren't relevant to all sessions.

Check token impact:
```bash
openclaw skills list   # shows loaded skills
openclaw status        # shows token usage
```

## Publishing to ClawHub

To share your skill publicly:
```bash
# Install the clawhub CLI
npm install -g clawhub

# Authenticate
clawhub login

# Publish
clawhub publish ./my-skill/
```

Then sync updates:
```bash
clawhub sync --all
```

Browse skills at: https://clawhub.ai

## Skills vs `openclaw infer` (v2026.4.7+)

The `openclaw infer` CLI command (added in v2026.4.7) runs single-shot inference calls directly through a provider — **it does not load skills**. Skills are injected into conversational agent sessions only.

If you need your skill's behavior in a non-conversational inference call, pass the SKILL.md content as the system prompt:

```bash
openclaw infer model \
  --system "$(cat ~/.openclaw/skills/my-skill/SKILL.md)" \
  "Your prompt here"
```

This is useful for scripted automation, testing skill instructions outside a full agent session, or batch processing tasks where you want the skill's behavior without launching the full gateway.

## Related Topics
- [best-skills.md](best-skills.md) — Community-recommended skills
- [skill-pairing-guide.md](skill-pairing-guide.md) — Combining skills
- [skill-troubleshooting.md](skill-troubleshooting.md) — Debug issues
- [../03-optimal-setups/cli-reference.md](../03-optimal-setups/cli-reference.md) — Full CLI reference including `openclaw infer`
