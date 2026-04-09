# Skill Library Patterns

**Last Updated**: 2026-04-08
**Confidence**: Community-reported (organizational patterns) + Verified (skill loading mechanics)
**Sources**:
- https://docs.openclaw.ai/tools/skills
- https://clawhub.ai
- https://github.com/openclaw/openclaw

## Overview

As you accumulate skills in OpenClaw — custom skills you wrote, skills installed from ClawHub, and bundled skills — the question becomes: how do you organize, version, and manage them at scale? This document covers practical patterns for building a maintainable skill library.

---

## Skill Loading Precedence (Quick Recap)

```
1. <workspace>/skills/          — highest precedence (agent-specific)
2. <workspace>/.agents/skills/  — workspace-wide
3. ~/.agents/skills/            — user-wide (all workspaces)
4. ~/.openclaw/skills/          — global install (all agents)
5. Bundled skills               — shipped with OpenClaw
6. skills.load.extraDirs        — additional configured directories
```

Understanding this precedence is the foundation of all skill library organization. A skill in your workspace overrides the same-named skill anywhere else in the chain.

---

## Pattern 1: The Flat Global Library

**Best for**: Solo users with 5-20 skills; simple needs; getting started.

Put all skills in `~/.openclaw/skills/`:

```
~/.openclaw/skills/
├── daily-briefing/
│   └── SKILL.md
├── github-pr-review/
│   └── SKILL.md
├── recipe-format/
│   └── SKILL.md
├── meeting-notes/
│   └── SKILL.md
└── expense-report/
    └── SKILL.md
```

All agents share all skills. Simple, but doesn't scale — as you add more skills, every agent gets all of them, increasing prompt overhead.

---

## Pattern 2: Agent-Scoped Libraries

**Best for**: Multi-agent setups where different agents need different skill sets.

Use config-based skill scoping to give each agent exactly what it needs:

```json5
{
  agents: {
    defaults: {
      skills: [],   // no skills by default — opt-in per agent
    },
    list: [
      {
        id: "work",
        skills: [
          "github-pr-review",
          "jira-lookup",
          "meeting-notes",
          "standup-format",
        ],
      },
      {
        id: "personal",
        skills: [
          "recipe-format",
          "expense-report",
          "daily-briefing",
          "travel-planning",
        ],
      },
      {
        id: "research",
        skills: [
          "academic-citation",
          "literature-review",
          "fact-check",
          "summarize-paper",
        ],
      },
    ],
  },
}
```

Benefits:
- Each agent only loads the tokens it needs
- Clear ownership of which agent uses which skills
- Easy to add/remove skills per role

---

## Pattern 3: Skill Inheritance via Defaults

**Best for**: Teams where most agents share a base skill set, with per-agent additions.

```json5
{
  agents: {
    defaults: {
      skills: [
        "basic-formatting",   // universal
        "task-tracking",      // universal
        "quick-answer",       // universal
      ],
    },
    list: [
      {
        id: "coder",
        skills: [
          // Inherits defaults plus adds these
          "basic-formatting",
          "task-tracking",
          "quick-answer",
          "github-pr-review",
          "code-review",
          "debugging-guide",
        ],
      },
      {
        id: "writer",
        skills: [
          "basic-formatting",
          "task-tracking",
          "quick-answer",
          "blog-post-format",
          "seo-checklist",
          "proofreading",
        ],
      },
    ],
  },
}
```

> **Note**: The `skills` field in each agent overrides (not extends) the default. You must include defaults manually if you want to inherit them. This is a common source of confusion — future OpenClaw versions may add an `extraSkills` field for additive inheritance.

---

## Pattern 4: Workspace-Per-Context Libraries

**Best for**: Power users who switch contexts (work, personal, freelance projects).

Create separate workspaces, each with its own `skills/` directory:

```
~/.openclaw/
├── workspace-work/
│   ├── SOUL.md
│   ├── USER.md
│   ├── HEARTBEAT.md
│   └── skills/
│       ├── github-pr-review/
│       ├── jira-lookup/
│       └── standup-format/
├── workspace-personal/
│   ├── SOUL.md
│   └── skills/
│       ├── recipe-format/
│       └── fitness-log/
└── workspace-freelance/
    ├── SOUL.md
    └── skills/
        ├── invoice-format/
        └── project-brief/
```

Each agent uses its dedicated workspace:
```json5
{
  agents: {
    list: [
      {
        id: "work",
        workspace: "~/.openclaw/workspace-work/",
      },
      {
        id: "personal",
        workspace: "~/.openclaw/workspace-personal/",
      },
    ],
  },
}
```

---

## Pattern 5: Versioned Skill Repository (Advanced)

**Best for**: Teams, power users who evolve skills over time, or anyone publishing skills.

Store your skills in a git repository. Install into OpenClaw via symlinks or `extraDirs`:

```bash
# Initialize a skill repo
mkdir ~/my-openclaw-skills
cd ~/my-openclaw-skills
git init
mkdir -p skills/{work,personal,shared}
```

Repository structure:
```
~/my-openclaw-skills/
├── README.md
├── shared/
│   ├── quick-answer/SKILL.md
│   └── task-tracking/SKILL.md
├── work/
│   ├── github-pr-review/SKILL.md
│   ├── jira-lookup/SKILL.md
│   └── standup-format/SKILL.md
└── personal/
    ├── recipe-format/SKILL.md
    └── fitness-log/SKILL.md
```

Configure OpenClaw to load from the repo:
```json5
{
  skills: {
    load: {
      extraDirs: [
        "~/my-openclaw-skills/shared",
        "~/my-openclaw-skills/work",
      ],
    },
  },
}
```

Git workflow for evolving skills:
```bash
cd ~/my-openclaw-skills

# Edit a skill
vim work/github-pr-review/SKILL.md

# Commit the change
git add .
git commit -m "Improve PR review skill: add security checks"

# Push to share with team
git push origin main

# Team members pull updates
git pull origin main
# (OpenClaw hot-reloads, no restart needed)
```

---

## Pattern 6: Skill Bundles

Group related skills into "bundles" for easy install/remove:

```bash
# Create a bundle directory
mkdir -p ~/.openclaw/skill-bundles/coding/
```

Bundle directory contains symlinks to individual skills:
```bash
ln -s ~/.openclaw/skills/github-pr-review ~/.openclaw/skill-bundles/coding/
ln -s ~/.openclaw/skills/code-review ~/.openclaw/skill-bundles/coding/
ln -s ~/.openclaw/skills/debugging-guide ~/.openclaw/skill-bundles/coding/
```

Configure a bundle by pointing an agent at the bundle directory:
```json5
{
  agents: {
    list: [
      {
        id: "coder",
        workspace: "~/.openclaw/workspace-work/",
      },
    ],
  },
  skills: {
    load: {
      extraDirs: ["~/.openclaw/skill-bundles/coding"],
    },
  },
}
```

---

## Skill Naming Conventions

A consistent naming scheme makes a large skill library manageable:

| Convention | Example | Notes |
|------------|---------|-------|
| Domain prefix | `github-pr-review`, `jira-lookup` | Groups skills by integration |
| Action prefix | `format-invoice`, `summarize-paper` | Groups skills by action type |
| Context prefix | `work-standup`, `personal-journal` | Groups by usage context |
| Kebab-case | `my-skill-name` | Always use hyphens, not underscores |
| No version in name | `github-pr-review` (not `github-pr-review-v2`) | Use version field in frontmatter |

---

## Managing ClawHub Skills

Skills installed via `openclaw skills install <name>` are downloaded and stored in `~/.openclaw/skills/`. Treat them as managed dependencies:

```bash
# List installed ClawHub skills
openclaw skills list --source clawhub

# Update all ClawHub skills
openclaw skills update --all

# Update a specific skill
openclaw skills update github-pr-review

# Remove a ClawHub skill
openclaw skills remove github-pr-review

# Lock a skill at a specific version (prevents auto-update)
openclaw skills install github-pr-review@1.2.0 --pin
```

---

## Skill Token Budget Management

At scale, skills can add significant token overhead. Monitor and manage:

```bash
# Check token cost of all loaded skills
openclaw status   # shows total prompt size per agent

# Check cost of a specific skill
openclaw skills show github-pr-review --tokens

# Compare prompt size with/without a skill
# (disable skill, check /status, re-enable)
```

Token targets:
- Individual skill: < 800 tokens
- Total skill overhead: < 3000 tokens per agent
- Agent with >5000 tokens of skills: consider splitting into specialist agents

---

## Debugging Skill Conflicts

When multiple skills with the same name exist at different precedence levels:

```bash
# See which skills are loaded and where they came from
openclaw skills list --verbose

# Check if a skill is being shadowed
openclaw skills show github-pr-review   # shows which file is actually used

# Force use of a specific skill location
openclaw agent inspect main   # shows full skill resolution for the agent
```

---

## Skill Testing Framework

For organizations or power users who want systematic skill testing:

```bash
#!/usr/bin/env bash
# test-skills.sh — run a test suite against all skills

SKILLS=(
  "github-pr-review:Review this PR: [link]"
  "meeting-notes:Transcribe this meeting: [text]"
  "daily-briefing:Give me my daily briefing"
)

for skill_test in "${SKILLS[@]}"; do
  skill="${skill_test%%:*}"
  prompt="${skill_test#*:}"

  echo "Testing skill: $skill"
  response=$(openclaw agent send --agent main "$prompt" 2>&1)

  if echo "$response" | grep -q "Error\|error\|failed"; then
    echo "  FAIL: $skill produced an error"
    echo "  Response: $response"
  else
    echo "  PASS: $skill responded without errors"
  fi
done
```

---

## Related Topics

- [custom-skill-creation.md](custom-skill-creation.md) — Writing SKILL.md files
- [skill-development-workflow.md](skill-development-workflow.md) — End-to-end development
- [clawhub-catalog.md](clawhub-catalog.md) — ClawHub catalog
- [skill-pairing-guide.md](skill-pairing-guide.md) — Combining skills effectively
- [skill-troubleshooting.md](skill-troubleshooting.md) — Debugging
- [../05-memory-optimization/context-window-optimization.md](../05-memory-optimization/context-window-optimization.md) — Token management
