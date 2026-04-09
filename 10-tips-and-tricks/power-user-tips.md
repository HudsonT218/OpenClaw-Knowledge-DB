# Power User Tips

**Last Updated**: 2026-04-08
**Confidence**: Verified + Community-reported
**Sources**:
- https://docs.openclaw.ai/help/faq
- https://docs.openclaw.ai/concepts/models
- https://docs.openclaw.ai/gateway/configuration
- https://openclaw.ai (community)

## CLI Power Commands

```bash
# One-liner config changes (no editor needed)
openclaw config set agents.defaults.model.primary "anthropic/claude-opus-4-6"
openclaw config get agents.defaults.model
openclaw config unset agents.defaults.models

# Print full config schema for editor tooling
openclaw config schema

# Look up a specific config path's schema
openclaw config schema lookup agents.defaults.model

# See all available models + auth status
openclaw models status

# Scan for free OpenRouter models
openclaw models list --scan-openrouter-free

# Deep health probe (includes channel probes)
openclaw status --deep

# Shareable diagnostic report (tokens redacted)
openclaw status --all

# Open dashboard directly
openclaw dashboard
```

## In-Chat Commands

```bash
/model            # open model picker
/model list       # numbered model list
/model 3          # switch to model #3
/model status     # current model + auth profile
/new              # start fresh session
/reset            # reset session (keeps history)
/abort            # stop current run
/status           # session status + token usage
/skills           # list loaded skills
```

## Session Management

```bash
openclaw sessions list              # see all sessions
openclaw sessions abort <id>        # stop a specific session
openclaw sessions history <id>      # session history
```

## Config Editing Without Restarting

The gateway watches `~/.openclaw/openclaw.json` and hot-reloads most changes. Edit directly, or use `openclaw config set`:

```bash
# Change heartbeat interval without restart
openclaw config set agents.defaults.heartbeat.every "1h"

# Add a channel without restart
openclaw config set channels.telegram.enabled true
```

## Multi-Agent Quick Setup

```bash
# Add agents
openclaw agents add work
openclaw agents add personal
openclaw agents add coding

# Verify with bindings
openclaw agents list --bindings

# Add binding via config
openclaw config set 'agents.list[0].bindings[0]' '{"channel": "telegram", "account": "work-bot"}'
```

## Model Switching Mid-Conversation

```bash
# Switch to a specific model
/model anthropic/claude-opus-4-6

# Use a numbered alias
/model 1

# Pin to a specific auth profile
/model anthropic/claude-sonnet-4-6@anthropic:my-key-profile
```

## Useful Environment Variables

```bash
OPENCLAW_HOME           # override home directory
OPENCLAW_STATE_DIR      # override state directory
OPENCLAW_CONFIG_PATH    # override config file location
OPENCLAW_PROFILE        # switch workspace profile
```

Example — run a second instance with different config:
```bash
OPENCLAW_CONFIG_PATH=~/.openclaw/alt-config.json openclaw gateway --port 18790
```

## Git Install for AI-Assisted Debugging

```bash
# Install from git checkout so AI tools can read source
curl -fsSL https://openclaw.ai/install.sh | bash -s -- --install-method git

# Then give Claude Code / Codex the source:
# "Read ~/openclaw-source and help me debug this issue..."
```

## Log Filtering

```bash
# Follow logs with filtering
openclaw logs --follow | grep -i "error"
openclaw logs --follow | grep -i "model"
openclaw logs --follow | grep -i "pairing"

# Access log file directly if RPC is down
tail -f "$(ls -t /tmp/openclaw/openclaw-*.log | head -1)"
```

## Token Optimization Tips

1. **Use `agents.defaults.imageMaxDimensionPx`** to cap image downscaling:
   ```json5
   { agents: { defaults: { imageMaxDimensionPx: 800 } } }
   ```

2. **Per-agent skill allowlists** — only load relevant skills per agent

3. **Gated skills** — add `openclaw.requires.env` guards to skills you don't always need

4. **Session compaction** — OpenClaw auto-compacts sessions; don't disable this

5. **Use Sonnet instead of Opus for routine tasks** — 5-10x cheaper per token

---

## Agent Specialization Pattern

Instead of one all-purpose agent, advanced setups use multiple agents with narrow responsibilities. This improves reliability, reduces errors, and enables per-agent model cost optimization.

```json5
{
  agents: {
    list: [
      {
        id: "main",
        description: "Primary assistant for daily tasks",
        model: { primary: "anthropic/claude-sonnet-4-6" },
        bindings: [{ channel: "telegram", account: "main-bot" }],
      },
      {
        id: "coder",
        description: "Code generation and debugging only",
        model: { primary: "anthropic/claude-opus-4-6" },  // best reasoning
        bindings: [{ channel: "discord", account: "coder-bot" }],
      },
      {
        id: "researcher",
        description: "Research with live web access",
        model: { primary: "perplexity/sonar-pro" },  // built-in web search
        bindings: [{ channel: "telegram", account: "research-bot" }],
      },
      {
        id: "heartbeat",
        description: "Lightweight background monitor",
        model: {
          primary: "google/gemini-2.5-flash-lite",  // cheap, fast
          fallbacks: ["deepseek/deepseek-v3.2"],
        },
      },
    ],
  },
}
```

**Why it works**: Each agent focuses on a narrow task → easier to debug → better system reliability → lower costs because you match model tier to task complexity.

---

## Workflow-First Design

Before writing SOUL.md instructions, define your repeatable workflows. This is the "do-this-exactly" layer that makes your agent reliable rather than creative-but-inconsistent.

Example workflow definition (in SOUL.md or as a skill):

```markdown
## Morning Briefing Workflow
When asked for a morning briefing, always:
1. Check TASKS.md for open items flagged as "today"
2. Check calendar for today's meetings (via calendar skill)
3. Scan unread Telegram messages for anything flagged urgent
4. Summarize in exactly this format:
   - Today's top 3 priorities
   - Meetings: [time] [title]
   - Urgent items requiring my attention
5. Ask: "Any updates before I start tracking?"
```

Consistency beats creativity for workflows you run every day.

---

## Human-Approval Gates for High-Stakes Actions

For irreversible or high-stakes operations, route an approval request through your Telegram before execution:

```markdown
## SOUL.md — Approval Required

Before taking any of these actions, send me an approval request and wait:
- Sending emails to external recipients
- Writing to any database or production system
- Posting to social media
- Deleting files
- Spending money (API calls > $1 estimated)

Format the approval request as:
"APPROVAL NEEDED: [action] [details] — Reply 'yes [id]' or 'no [id]'"
```

This is both a security principle (least privilege) and a reliability principle — agents that can't accidentally do irreversible things are much easier to trust with more access over time.

---

## Second-Brain Pattern

For users who want OpenClaw to continuously feed a knowledge system (Notion, Obsidian, etc.):

```markdown
## SOUL.md — Second Brain Integration

After any conversation where I mention:
- A book, article, or resource worth saving
- A decision I've made and why
- A new contact or relationship detail
- A project idea
- A fact I'll want to look up again

→ Automatically append to NOTES.md with:
  - Date
  - Category tag
  - One-line summary
  - Full context

Weekly: Summarize NOTES.md additions and push a digest to my Notion database
(via the Notion skill at https://playbooks.com/skills/notion)
```

Community benchmarks show this pattern reduces time spent manually updating Notion by 30–50% for heavy Notion users.

---

## Inbox Triage Pattern

For email/Slack power users who want AI-assisted triage:

```markdown
## HEARTBEAT.md

## Every 30 minutes
- Check Gmail inbox (via gmail skill)
- For each unread email:
  - Label as: urgent / action-needed / info-only / can-archive
  - If urgent: send me a Telegram summary
  - If action-needed: create a task in TASKS.md
  - If info-only or can-archive: label in Gmail and skip
- Report count: [urgent] [action-needed] [info] [archived]
```

---

## Config Diff: Before vs After Power User Setup

```bash
# See what you've changed from defaults
openclaw config diff

# Export your config for sharing (tokens redacted)
openclaw status --all > openclaw-status-$(date +%Y%m%d).txt
```

---

## Useful One-Liners

```bash
# Reset a specific agent's session history (keeps config)
openclaw sessions clear --agent heartbeat

# List all models with their current auth/availability status
openclaw models status --json | python3 -m json.tool

# Reload config without full gateway restart (most changes hot-reload)
openclaw gateway reload

# Check which skills are loaded per agent
openclaw skills list --agent main

# Export current config schema to JSON for IDE autocomplete
openclaw config schema > ~/.openclaw/schema.json

# Run OpenClaw with a different profile (test config, etc.)
OPENCLAW_PROFILE=test openclaw gateway --port 18791
```

---

## Related Topics
- [hidden-features.md](hidden-features.md) — Lesser-known features
- [community-wisdom.md](community-wisdom.md) — Community tips
- [../03-optimal-setups/performance-tuning.md](../03-optimal-setups/performance-tuning.md) — Performance tuning
- [../06-models/model-routing.md](../06-models/model-routing.md) — Multi-tier model routing
- [../08-creative-use-cases/automation.md](../08-creative-use-cases/automation.md) — Automation patterns
