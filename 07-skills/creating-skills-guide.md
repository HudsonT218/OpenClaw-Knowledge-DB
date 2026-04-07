# Creating Custom Skills

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/creating-skills.md

## Overview

Skills are directories containing a `SKILL.md` file that teaches agents **when and how to use tools**. They consist of YAML frontmatter (metadata) and markdown instructions that guide agent behavior.

---

## Quick Start: Five Steps

### Step 1: Create the Directory

```bash
mkdir -p ~/.openclaw/workspace/skills/my-skill
```

Skills are organized in `~/.openclaw/workspace/skills/` by default.

### Step 2: Create SKILL.md

```markdown
---
name: my_skill
description: One-line summary of what this skill enables the agent to do
metadata:
  openclaw:
    os: ["macos", "linux"]
    requires:
      bins: ["curl"]
      config: ["MY_API_KEY"]
---

# My Skill

When the user asks about [trigger condition], use this skill to [action].

## Usage

[Markdown instructions for the agent on how and when to invoke this skill]
```

### Step 3: Define Tool References (Optional)

Skills can reference custom tool schemas or existing system tools. Add tool definitions after the frontmatter if your skill provides new tools.

### Step 4: Load the Skill

Start a new session to pick up the skill:
```
/new
```
Or restart the gateway:
```bash
openclaw gateway restart
```

### Step 5: Test the Skill

```bash
# Test with a sample prompt
openclaw agent --message "trigger phrase for your skill"

# Verify skill is loaded
openclaw skills status
```

---

## SKILL.md Metadata Reference

### Required Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Snake_case identifier for the skill |
| `description` | string | Single-line summary shown to the agent |

### Optional Fields

| Field | Type | Description |
|-------|------|-------------|
| `metadata.openclaw.os` | string[] | OS filter: `"macos"`, `"linux"`, `"windows"` |
| `metadata.openclaw.requires.bins` | string[] | Required CLI binaries (skill hidden if missing) |
| `metadata.openclaw.requires.config` | string[] | Required config keys |
| `metadata.openclaw.install` | object | Install hints: `brew`, `node`, `go`, `uv` package managers |

---

## Skill Precedence

Skills load from multiple locations with specific priority (highest to lowest):

1. **Workspace-specific** skills (`~/.openclaw/workspace/skills/`)
2. **Agent-specific** skills
3. **Extra dirs** from `skills.load.extraDirs` config
4. **Bundled defaults** (shipped with OpenClaw)

Higher-priority skills with the same `name` override lower-priority ones.

---

## Writing Good Skill Instructions

**Do:**
- Instruct the model on **what to do**, not how to be an AI
- Define clear trigger conditions
- Specify the expected output format
- Include safety guidelines for exec operations

**Don't:**
- Tell the model general things it already knows
- Include instruction that belongs in `AGENTS.md` or `SOUL.md`
- Over-specify implementation details the model can figure out

---

## Example: Weather Skill

```markdown
---
name: weather_lookup
description: Get current weather and forecasts using the wttr.in service
metadata:
  openclaw:
    requires:
      bins: ["curl"]
---

# Weather Lookup

Use this skill when the user asks about current weather conditions or forecasts.

## How to Use

Query weather data using:
```bash
curl "wttr.in/<location>?format=3"    # One-line summary
curl "wttr.in/<location>?format=j1"   # JSON with full forecast
```

For location, use city names ("London"), coordinates ("48.8566,2.3522"), or IATA airport codes ("CDG").

## Output Format

Present weather information conversationally. For forecasts, use a table if showing multiple days.
```

---

## Publishing to ClawHub

Once your skill is working:

```bash
# Publish to ClawHub
clawhub publish ~/.openclaw/workspace/skills/my-skill/

# Dry run first
clawhub publish ~/.openclaw/workspace/skills/my-skill/ --dry-run
```

---

## Related

- [clawhub-catalog.md](clawhub-catalog.md) — ClawHub catalog and SKILL.md format reference
- [clawhub-cli.md](clawhub-cli.md) — ClawHub CLI for publishing and managing skills
- [skills-config-reference.md](../03-optimal-setups/skills-config-reference.md) — Skills config (extraDirs, per-agent allow, etc.)
- [custom-skill-creation.md](custom-skill-creation.md) — Original custom skill creation guide
