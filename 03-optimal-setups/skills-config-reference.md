# Skills Configuration Reference

**Last Updated**: 2026-04-07 (Session 30)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/skills-config.md

## Overview

Skills settings reside under the `skills` key in `openclaw.json`. This page documents the full configuration structure including loading, installation, per-agent control, and per-skill overrides.

---

## Top-Level Structure

```json5
{
  skills: {
    load: {
      extraDirs: ["~/my-skills"],
      watch: true
    },
    install: {
      preferBrew: false,
      nodeManager: "pnpm"  // "npm" | "pnpm" | "yarn" | "bun"
    },
    allowBundled: ["search", "pdf", "browser"],  // allowlist for bundled skills only
  }
}
```

---

## Loading Configuration

### `skills.load.extraDirs`

Array of additional directories to scan for skills beyond the built-in roots:

```json5
{
  skills: {
    load: {
      extraDirs: ["~/my-custom-skills", "/opt/team-skills"]
    }
  }
}
```

**Built-in skill roots** (always included):
- `~/.openclaw/skills/`
- Each agent's workspace directory

### `skills.load.watch`

When `true` (default), OpenClaw monitors skill directories and automatically reloads skills when files change — useful for skill development.

```json5
{
  skills: {
    load: {
      watch: true  // default: true
    }
  }
}
```

---

## Installation Configuration

### `skills.install.preferBrew`

When `true`, prefer Homebrew-based installers over npm for system dependencies. Default: `false`.

### `skills.install.nodeManager`

Select the package manager for npm-based skill installations:

| Value | Package Manager |
|-------|----------------|
| `"npm"` | npm (default) |
| `"pnpm"` | pnpm |
| `"yarn"` | Yarn |
| `"bun"` | Bun |

---

## Bundled Skills Allowlist

`skills.allowBundled` creates an allowlist for bundled skills only (skills shipped with OpenClaw), while leaving externally installed skills unrestricted:

```json5
{
  skills: {
    allowBundled: ["search", "browser", "pdf", "code-execution"]
  }
}
```

Leave this unset to allow all bundled skills.

---

## Per-Agent Skill Control

Control which skills are available on a per-agent basis via `agents.defaults.skills` (global default) or `agents.list[<id>].skills` (per-agent override).

```json5
{
  agents: {
    defaults: {
      skills: {
        allow: ["search", "pdf", "browser"]
      }
    },
    list: {
      "work-agent": {
        skills: {
          allow: ["search", "code-execution", "github"]
        }
      },
      "minimal-agent": {
        skills: {
          allow: []  // no skills for this agent
        }
      }
    }
  }
}
```

> **Critical**: An explicit `skills.allow` list for an agent sets the **final skill set** — it does **not** merge with defaults. The agent-level list completely replaces the inherited allowlist.

---

## Per-Skill Overrides

Individual skills can be configured with environment variables, API keys, and toggled on/off:

```json5
{
  plugins: {
    entries: {
      "my-skill": {
        enabled: true,
        config: {
          // skill-specific config here
          apiKey: { source: "env", provider: "default", id: "MY_SKILL_API_KEY" },
          env: {
            SKILL_TIMEOUT: "30000"
          }
        }
      }
    }
  }
}
```

### Key per-skill fields

| Field | Purpose |
|-------|---------|
| `enabled` | Toggle skill on/off without removing config |
| `config.apiKey` | API key (plaintext or SecretRef) |
| `config.env` | Environment variables injected when skill runs |

---

## Sandboxed Skills

Skills running in Docker sandbox containers do **not** inherit the host environment. You must explicitly pass required environment variables:

```json5
{
  plugins: {
    entries: {
      "my-sandboxed-skill": {
        enabled: true,
        config: {
          env: {
            DATABASE_URL: { source: "env", provider: "default", id: "DATABASE_URL" }
          }
        }
      }
    }
  }
}
```

---

## Listing and Managing Skills

```bash
# List all installed skills
openclaw skills list

# Show skills available for a specific agent
openclaw skills list --agent work-agent

# Install a skill from ClawHub
openclaw skills install @openclaw/github

# Install from npm
openclaw skills install my-custom-skill

# Uninstall a skill
openclaw skills uninstall my-custom-skill

# Reload skills (after config changes)
openclaw skills reload
```

---

## Related

- [custom-skill-creation.md](../07-skills/custom-skill-creation.md) — Building your own skills
- [clawhub-catalog.md](../07-skills/clawhub-catalog.md) — Available skills on ClawHub
- [plugin-building-guide.md](../07-skills/plugin-building-guide.md) — Plugin SDK reference
- [sandbox-tool-policy-elevated.md](../04-security/sandbox-tool-policy-elevated.md) — How sandbox affects skills
