# ClawHub CLI

**Last Updated**: 2026-04-07 (Session 31)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/clawhub.md

## Overview

ClawHub is the public registry for OpenClaw skills and plugins. Users can search, install, and manage capabilities through native `openclaw` commands or the dedicated `clawhub` CLI. Publishers use the ClawHub CLI for authenticated workflows like publishing and deletion.

---

## Installation Methods

Skills and plugins can be installed without the ClawHub CLI using native commands:

```bash
# Search skills
openclaw skills search <query>

# Install a skill
openclaw skills install <skill-name>

# Install a plugin
openclaw plugins install <package-name>
```

The ClawHub CLI provides additional authenticated operations:

```bash
# Install ClawHub CLI
npm install -g clawhub

# Authenticate (browser-based or token)
clawhub login
```

---

## For Users

```bash
# Search by topic or tags
openclaw skills search "web scraping"
clawhub search "productivity tools"

# Install into active workspace
openclaw skills install <skill-name>

# Update all installed skills
openclaw skills update
```

---

## For Publishers

```bash
# Publish a skill
clawhub publish ./my-skill/

# Publish with dry-run
clawhub publish ./my-skill/ --dry-run

# Batch sync a local skills directory
clawhub sync ./skills-directory/

# Publish a plugin package from GitHub
clawhub package publish your-org/your-plugin

# Dry-run plugin publish
clawhub package publish your-org/your-plugin --dry-run

# Remove a published skill
clawhub delete <skill-name>
```

> **Note**: Use `clawhub package publish` for plugin packages. The legacy `clawhub publish` alias is for skills only.

---

## Registry Features

| Feature | Description |
|---------|-------------|
| **Vector search** | Semantic search across all published skills |
| **Versioning** | Semantic versioning with changelog tracking |
| **Community feedback** | Stars and comments on skills |
| **Moderation** | Report system; multiply-reported skills auto-hidden pending review |

---

## Security Model

The registry uses an **open publication model** with abuse prevention:
- GitHub account must be **at least one week old** to publish
- Users can report problematic skills
- Multiple reports trigger automatic hiding pending moderator review

---

## CLI Authentication

```bash
# Browser-based login
clawhub login

# Token-based login
clawhub login --token <token>

# Check login status
clawhub whoami
```

Credentials are stored in a configurable config file location.

---

## Environment Variables

| Variable | Purpose |
|---------|---------|
| `CLAWHUB_REGISTRY_URL` | Override registry URL |
| `CLAWHUB_WORKING_DIR` | Override working directory |
| `CLAWHUB_NO_TELEMETRY=1` | Opt out of usage tracking during sync |

---

## OpenClaw Integration

When you run `openclaw plugins install <package>`, OpenClaw:
1. Tries ClawHub first (by default)
2. Falls back to npm automatically if not found on ClawHub

To force ClawHub explicitly:
```bash
openclaw plugins install clawhub:@myorg/openclaw-my-plugin
```

---

## Related

- [clawhub-catalog.md](clawhub-catalog.md) — ClawHub catalog reference and SKILL.md format
- [creating-skills-guide.md](creating-skills-guide.md) — Creating and publishing custom skills
- [plugin-building-guide.md](plugin-building-guide.md) — Building plugins for publication
- [plugin-sdk-setup-config.md](plugin-sdk-setup-config.md) — Plugin package.json and manifest setup
