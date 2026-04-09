# ClawHub Publishing Guide

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/clawhub
- https://clawhub.ai

## Overview

ClawHub is the open community registry for OpenClaw skills and plugins. Anyone can publish — the barrier to entry is intentionally low (only a GitHub account age requirement). The registry provides versioning, changelog tracking, star ratings, and download counts. As of April 2026, it hosts 13,729+ skills.

**Economics**: ClawHub is free and open. There is no built-in monetization, revenue sharing, or paid certification tier. The ecosystem runs on community contribution and reputation signals (stars, downloads, reviews) rather than financial incentives.

---

## What Can Be Published

| Type | Description | Tool |
|------|-------------|------|
| Skills | Markdown instruction files (`skill.md`) that extend agent capabilities | `clawhub skill publish` |
| Plugins | npm packages providing tools, channels, providers | `clawhub package publish` |
| Skill bundles | Curated collections of related skills | `clawhub skill publish` (tagged) |

---

## Prerequisites

1. **GitHub account** (age requirement applies — new accounts may be restricted)
2. **clawhub CLI** installed:
   ```bash
   npm install -g clawhub
   # or
   openclaw plugins install clawhub
   ```
3. **Authentication**:
   ```bash
   clawhub auth login     # authenticates via GitHub OAuth
   clawhub whoami         # verify login
   ```

---

## Publishing a Skill

### Single Skill

```bash
clawhub skill publish <path-to-skill-directory>
```

During publication you specify:
- **slug**: URL identifier (e.g., `my-username/my-skill`)
- **display name**: Human-readable title
- **version**: Semantic version (e.g., `1.0.0`)
- **changelog**: What's new in this version
- **tags**: Categorization for discovery (e.g., `productivity`, `coding`, `web`)

### Skill File Structure

A publishable skill directory contains:
```
my-skill/
├── skill.md          # main skill instructions (required)
├── README.md         # documentation shown on ClawHub page
├── clawhub.json      # metadata (slug, version, tags, description)
└── examples/         # optional example conversations
```

`clawhub.json` example:
```json
{
  "slug": "username/my-skill",
  "name": "My Skill",
  "version": "1.0.0",
  "description": "What this skill does in one sentence",
  "tags": ["productivity", "automation"],
  "license": "MIT",
  "repository": "https://github.com/username/my-skill"
}
```

### Interactive vs Flags

```bash
# Interactive (prompts for metadata)
clawhub skill publish ./my-skill/

# With flags (non-interactive)
clawhub skill publish ./my-skill/ \
  --slug "username/my-skill" \
  --version "1.2.0" \
  --changelog "Added support for X" \
  --tag "productivity" \
  --tag "automation"
```

---

## Bulk Publishing with `clawhub sync`

For skill collections or repositories with multiple skills:

```bash
# Scan directory and publish new/updated versions
clawhub sync ./skills/

# Dry run first
clawhub sync --dry-run ./skills/

# Sync specific pattern
clawhub sync --pattern "*/skill.md" ./skills/
```

`clawhub sync` compares local versions to registry versions and only publishes what has changed.

---

## Publishing a Plugin

Plugins are npm packages published from GitHub:

```bash
# Publish from GitHub repository
clawhub package publish --repo https://github.com/username/openclaw-my-plugin

# Dry run
clawhub package publish --dry-run --repo https://github.com/username/openclaw-my-plugin
```

### Plugin Requirements for Publishing

- Valid `package.json` with `name`, `version`, `description`
- OpenClaw Plugin SDK entry point (`definePluginEntry` or `defineChannelPluginEntry`)
- Published to npm (or accessible GitHub release)
- `openclaw` keyword in `package.json` keywords for discoverability

---

## Versioning

ClawHub uses **semantic versioning** (semver):

| Version Type | When to Use |
|-------------|-------------|
| Patch (`1.0.x`) | Bug fixes, small prompt improvements |
| Minor (`1.x.0`) | New capabilities, backward-compatible |
| Major (`x.0.0`) | Breaking changes in skill behavior |

```bash
# Publish a patch update
clawhub skill publish ./my-skill/ --version "1.0.1" --changelog "Fixed edge case in X"

# Publish a minor update  
clawhub skill publish ./my-skill/ --version "1.1.0" --changelog "Added Y capability"
```

---

## Discovery and Quality Signals

ClawHub surfaces skills via:

| Signal | Description |
|--------|-------------|
| Download count | Total installs; primary discovery metric |
| Star rating | Community upvotes |
| Community feedback | Comment thread on skill page |
| Tags | Category-based browsing |
| Changelog quality | Well-documented updates build trust |
| Download velocity | New skills surfaced by recent activity |

**Top skills by downloads (April 2026)**:
- Capability Evolver: 35K+ downloads
- GOG (Google Workspace): 14K+ downloads
- Agent Browser: 11K+ downloads
- Firecrawl: 9.5K+ downloads
- SearXNG: 8.2K+ downloads
- Memory Wiki: 7.8K+ downloads

---

## Skill Management Commands

```bash
# List your published skills
clawhub skill list --mine

# View a published skill
clawhub skill show username/my-skill

# Update metadata without publishing new version
clawhub skill update username/my-skill --description "Better description"

# Deprecate a skill (marks as deprecated, keeps installable)
clawhub skill deprecate username/my-skill --message "Use username/new-skill instead"

# Unpublish (removes from registry — use sparingly)
clawhub skill unpublish username/my-skill@1.0.0
```

---

## User Installation Flow

When a user installs your skill:

```bash
# Install specific skill
openclaw skills install username/my-skill

# Install specific version
openclaw skills install username/my-skill@1.0.0

# Update all skills
openclaw skills update
```

Skills install to `~/.openclaw/skills/` by default, following the skill precedence order:
`workspace/skills > workspace/.agents/skills > ~/.agents/skills > ~/.openclaw/skills > bundled`

---

## Best Practices for Publishing

### Skill Quality

1. **Clear title and description**: One-sentence description of what the skill does
2. **Focused scope**: One skill = one capability; don't bundle unrelated behaviors
3. **Example conversations**: Include in README to show what the skill can do
4. **Honest limitations**: Document what the skill doesn't handle
5. **Version discipline**: Bump version on any meaningful change; write real changelogs

### Skill File Quality (`skill.md`)

```markdown
# My Skill Name

## Purpose
One paragraph explaining exactly what this skill does.

## Usage
- Example: "Do X for me"
- Example: "Run Y with these parameters: ..."

## Requirements
- Requires: elevated access (if needed)
- Requires: API key for Z (if needed)

## Limitations
- Does not support: ...
- Best for: ...
```

### Tagging Strategy

Use established tags for discoverability:
`productivity`, `coding`, `web`, `automation`, `research`, `writing`, `data`, `security`, `finance`, `communication`, `media`, `learning`

---

## What ClawHub Does NOT Offer

- No monetization or payment processing
- No paid tiers or premium skill features
- No official certification or verification badges
- No revenue sharing
- No exclusive content gating

The registry is open by design — quality is signaled by the community through downloads and stars, not by commercial gatekeeping.

---

## Related Topics

- [best-skills.md](best-skills.md) — Top-ranked skills by category
- [clawhub-catalog.md](clawhub-catalog.md) — Full ClawHub skill catalog overview
- [custom-skill-creation.md](custom-skill-creation.md) — How to write skills
- [tool-development.md](tool-development.md) — Writing plugins with the Plugin SDK
- [skill-development-workflow.md](skill-development-workflow.md) — End-to-end skill development
