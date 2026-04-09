# OpenClaw Community Governance

**Last Updated**: 2026-04-08
**Confidence**: Verified (GitHub labels, PR process) + Community-reported (RFC process, roadmap)
**Sources**:
- https://github.com/openclaw/openclaw (CONTRIBUTING.md, issue tracker)
- https://github.com/openclaw/openclaw/blob/main/CONTRIBUTING.md
- https://discord.gg/clawd (community Discord)
- Community discussions and Discord announcements

## Overview

OpenClaw is an open-source project under MIT license, maintained primarily by its creator (Peter Steinberger, @steipete) and a core team of contributors. The project's governance model is a **BDFL-style benevolent dictatorship** — the creator has final say on direction, with significant community influence on features and priorities through GitHub issues, RFCs, and Discord.

---

## Project Maintenance Structure

### Core Maintainers

- **@steipete** (Peter Steinberger) — Creator, BDFL. Final say on architectural decisions, merges to main, release cadence.
- **Core contributors** — A small team of regularly committing contributors with triage and merge permissions on their domains.

### Sponsors

The project is sponsored by major organizations, reflecting its enterprise adoption:
- OpenAI
- GitHub
- NVIDIA
- Vercel
- Blacksmith
- Convex

Sponsorship does not grant roadmap control — OpenClaw maintains independence, but sponsors' use cases inform priority.

### Community Roles

| Role | How to Get There |
|------|-----------------|
| User | Install and use OpenClaw |
| Contributor | Submit accepted PR or issue triage |
| ClawHub Publisher | Publish a skill with 100+ downloads |
| Discord Moderator | Invited by core team after sustained community helpfulness |
| Core Contributor | Invited after sustained high-quality contributions |

---

## How Decisions Are Made

### Small Changes (Bug Fixes, Small Features)

1. Open a GitHub issue describing the problem/proposal
2. Discussion on the issue thread
3. Submit a PR referencing the issue
4. One or more core contributors review
5. Maintainer approves and merges

For clear bug fixes and small improvements, this process is fast — often hours to days.

### Large Features (RFCs)

For significant architectural changes or new major features, OpenClaw uses an RFC (Request for Comments) process:

1. **RFC Issue**: Open a GitHub issue with the `RFC` label
2. **Proposal period**: 7–14 day comment period for community feedback
3. **Design discussion**: Core team discusses feasibility, scope, and architecture
4. **Decision**: Core maintainer accepts, rejects, or requests revision
5. **Implementation**: RFC author or another contributor implements if accepted
6. **PR + review**: Standard review process
7. **Merge**: To main, often behind a feature flag first

**Finding active RFCs**: GitHub issue search: `label:RFC is:open`

### Breaking Changes

Breaking changes require:
- RFC process (mandatory for any breaking config schema change)
- Migration guide in the PR or docs
- Entry in the `BREAKING.md` file
- Announcement in the OpenClaw Discord `#announcements` channel
- Entry in the migration guide ([migration-guide.md](../01-getting-started/migration-guide.md))

The team has been diligent about documenting breaking changes, particularly the v2026.3.2 ACP dispatch change and v2026.4.2 plugin reorganization.

---

## Contribution Guidelines

### Setting Up for Development

```bash
# Clone the repo
git clone https://github.com/openclaw/openclaw
cd openclaw

# Install dependencies (Node 22.14+ required, Node 24 recommended)
pnpm install

# Build
pnpm build

# Run the test suite
pnpm test              # Unit tests (11 shards, ~2-3 min)
pnpm test:e2e          # Gateway smoke tests
pnpm test:live         # Live provider tests (requires credentials)
```

### Contribution Types Welcome

| Type | Notes |
|------|-------|
| Bug fixes | Always welcome; reference the issue |
| Documentation improvements | Highly valued; docs live in `docs/` |
| Provider integrations | New providers: see existing provider implementations as templates |
| Channel plugins | New channels: see `src/channels/` for structure |
| Skill improvements | Ship via ClawHub rather than PRs where possible |
| Performance improvements | Requires benchmark data |
| Test coverage | Always welcome |

### What NOT to Contribute (Without Prior Discussion)

- Large refactors without an RFC
- Breaking config schema changes without an RFC
- New dependencies without justification (the team is conservative about adding deps)
- Changes that would remove community-contributed features without community input

### Code Style and Standards

```bash
# Linting and formatting (pre-commit hooks enforce this)
pnpm lint
pnpm format

# Type checking
pnpm typecheck
```

The codebase uses TypeScript with strict mode. PRs must pass all CI checks before review.

### Commit Message Convention

The project follows Conventional Commits:

```
feat: add Feishu channel support
fix: correct rate limit backoff calculation
docs: update ACP dispatch documentation
chore: bump dependency versions
breaking: require Node 22.14 minimum (was 20)
```

For breaking changes:
```
feat!: rename `registerHttpHandler` to `registerHttpRoute`

BREAKING CHANGE: The `registerHttpHandler()` Plugin SDK function has been
removed. Migrate to `registerHttpRoute()` which accepts a config object.

Migration: `registerHttpHandler(path, fn)` → `registerHttpRoute({path, method, handler: fn})`
```

---

## Roadmap

### How the Roadmap Works

There is no single public roadmap document, but the direction can be inferred from:
1. Open RFCs on GitHub (`label:RFC`)
2. Items tagged `roadmap` in the issue tracker
3. @steipete's posts on X/Twitter
4. Discord `#announcements` and `#dev-updates` channels

### Current Trajectory (Q1-Q2 2026 patterns)

Based on recent releases and open issues:

| Theme | Evidence |
|-------|---------|
| Memory and knowledge improvements | memory-wiki, DREAMS.md, QMD backend (v2026.4.5–v2026.4.7) |
| Durable orchestration | TaskFlow (v2026.4.2), more TaskFlow features in pipeline |
| Voice and multimodal | 8+ TTS/STT providers, Voice Wake, video/music tools (v2026.4.5) |
| Mobile experience | Android Google Assistant (v2026.4.2), iOS improvements |
| Security hardening | ClawHavoc response, 80-check security audit command |
| Performance | QMD backend, Groq as fastest-inference provider, Edge deployment |

### Filing Feature Requests

1. Search existing issues to avoid duplicates
2. Use the Feature Request issue template
3. Describe: the problem, your use case, and a proposed solution
4. If the feature is large, file an RFC instead
5. Label: `feature-request` or `enhancement`

---

## Release Process

### Release Cadence

OpenClaw releases frequently — multiple times per week during active development periods. Version format: `v<year>.<month>.<day>` (e.g., `v2026.4.8`).

No separate "stable" vs "nightly" tracks — all releases are to `main`. Breaking changes are documented; patch releases are common.

### How to Track Releases

```bash
# Check your current version
openclaw --version

# Check for updates
openclaw update check

# Apply update
openclaw update apply

# Or via npm:
npm install -g openclaw@latest
```

GitHub release notes: https://github.com/openclaw/openclaw/releases

Subscribe to release notifications:
- GitHub: Watch the repo → Releases only
- Discord: `#releases` channel

---

## Security Vulnerability Reporting

OpenClaw takes security seriously, especially given the critical nature of a personal AI assistant with broad system access.

### Reporting Process

1. **Do NOT open a public GitHub issue for security vulnerabilities**
2. Email: security@openclaw.ai (reported contact — verify on repo)
3. Or use GitHub's private vulnerability reporting: `Security` tab → `Report a vulnerability`
4. Include: affected version, reproduction steps, impact assessment

### Response Timeline

- **Acknowledgment**: 24–48 hours
- **Initial assessment**: 72 hours
- **Patch timeline**: Depends on severity; critical patches typically within a week
- **Public disclosure**: After patch is available; coordinated with reporter

### Bug Bounty

> **Unconfirmed**: As of April 2026, there is no formal paid bug bounty program. The project acknowledges security reporters in release notes.

### Historical Context

The 2026 security landscape around OpenClaw has been significant:
- **CVE-2026-25253** (CVSS 8.8): WebSocket RCE patched in v2026.1.29
- **ClawHavoc**: Supply chain attack via malicious ClawHub skills (Jan–Feb 2026)
- 138 CVEs tracked; prompted the `openclaw security audit` command

The core team's response to these incidents has been rapid patching and new tooling (security audit command, sandboxing improvements). See [vulnerability-notes.md](../04-security/vulnerability-notes.md) for the full security history.

---

## Community Norms

### Discord (`discord.gg/clawd`)

Key channels:
| Channel | Purpose |
|---------|---------|
| `#announcements` | Official release announcements |
| `#help` | User support questions |
| `#show-and-tell` | Community showcases (skills, use cases) |
| `#dev-updates` | Development discussion |
| `#releases` | Automated release notifications |
| `#security` | Security discussions and CVE notices |
| `#clawhub` | Skill publishing and discovery |

Community norms:
- Search before asking — many questions are answered in pinned messages
- Include your version (`openclaw --version`) in bug reports
- Share your configs when asking for help (redact credentials)
- Celebrate others' work in `#show-and-tell`

### GitHub Etiquette

- Use the search before filing issues
- One issue per bug or feature request (not combined)
- Include reproduction steps for bugs
- Reference related issues and PRs
- Be patient — maintainers are volunteers with day jobs

---

## ClawHub Governance

ClawHub (clawhub.ai) is the community skills registry with its own governance:

- **Free and open**: No monetization, no paid tiers, no gating
- **No formal review**: Skills are published directly; community reports malicious content
- **Post-ClawHavoc**: Enhanced scanning runs against published skills (see [clawhub-publishing-guide.md](../07-skills/clawhub-publishing-guide.md))
- **Removal policy**: Malicious skills are removed by ClawHub operators; disputes via GitHub issues on the clawhub/registry repo
- **Discovery algorithm**: Download count (primary) + stars + tag completeness + changelog quality

---

## Related Topics

- [migration-guide.md](../01-getting-started/migration-guide.md) — Breaking change history and upgrade procedures
- [vulnerability-notes.md](../04-security/vulnerability-notes.md) — Security history and CVE tracking
- [clawhub-publishing-guide.md](../07-skills/clawhub-publishing-guide.md) — Contributing skills to ClawHub
- [tool-development.md](../07-skills/tool-development.md) — Contributing to the Plugin SDK
- [testing-and-cicd.md](testing-and-cicd.md) — Running the test suite when contributing
