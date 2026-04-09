# Discord Community Patterns and Tips

**Last Updated**: 2026-04-08
**Confidence**: Community-reported (Discord channel insights, power user configs)
**Sources**:
- https://docs.openclaw.ai/channels/discord
- https://dev.to/bdougieyo/setting-up-openclaw-on-exedev-with-discord-27n
- https://open-claw.me/blog/openclaw-complete-guide-beginner-to-intermediate
- https://skywork.ai/skypage/en/openclaw-discord-bot-setup/2037444619860185089
- https://www.meta-intelligence.tech/en/insight-openclaw-discord
- https://github.com/raulvidis/openclaw-multi-agent-kit
- https://github.com/hesamsheikh/awesome-openclaw-usecases

## Overview

This document captures patterns, configurations, and tips that have emerged from the OpenClaw community (Discord server at `discord.gg/clawd`, GitHub discussions, Reddit, and community blogs). These are techniques discovered through real-world use — not official documentation.

---

## The Community's Favorite Configurations

### The "Tapes Proxy" Pattern for API Visibility

Community power users add a `tapes` proxy layer between OpenClaw and model APIs to record every API call — prompts, token usage, and agent behavior:

```bash
# Install tapes
npm install -g tapes

# Start a recording proxy
tapes --port 4000 --upstream https://api.anthropic.com

# Configure OpenClaw to route through it
```

```json5
{
  models: {
    providers: {
      anthropic: {
        baseUrl: "http://localhost:4000",
      },
    },
  },
}
```

This gives you a full audit trail of every prompt sent to the model — invaluable for debugging agent behavior, optimizing prompts, and understanding token costs.

---

### The "All Skills Off" Baseline Pattern

Community insight: start with all skills disabled to understand baseline token usage, then add skills one at a time:

```json5
{
  agents: {
    defaults: {
      skills: [],     // explicitly empty — no skills loaded
    },
  },
}
```

Measure context size at baseline (`/status` in chat), then add skills and measure the increase. This reveals which skills are expensive vs cheap in terms of context tokens.

---

### The "Profile Switching" Workflow

Use `OPENCLAW_PROFILE` environment variable for rapid context switching without config edits:

```bash
# ~/.zshrc additions
alias ocwork='OPENCLAW_PROFILE=work openclaw gateway start'
alias ocpersonal='OPENCLAW_PROFILE=personal openclaw gateway start'
alias ocdev='OPENCLAW_PROFILE=dev openclaw gateway start'
```

Each profile loads:
- `~/.openclaw/workspace-<profile>/` as workspace
- `~/.openclaw/openclaw-<profile>.json` as config override (if it exists)

Allows completely different setups — different models, skills, channels — without touching config.

---

## Novel Configurations from the Community

### The "Silent Monitor" Pattern

An agent that only speaks when something needs attention:

```json5
{
  agents: {
    list: [
      {
        id: "monitor",
        heartbeat: {
          every: "15m",
          quiet: "none",
          showOk: false,        // CRITICAL: silence OK runs
          showAlerts: true,
          isolatedSession: true,
          lightContext: true,
        },
      },
    ],
  },
}
```

HEARTBEAT.md:
```markdown
# Silent Monitor

Respond with nothing unless a condition is true.
If all checks pass, output exactly: HEARTBEAT_OK

## Checks
- [ ] Is CPU usage < 80%? Run: top -bn1 | grep "Cpu(s)"
- [ ] Is disk usage < 90%? Run: df -h /
- [ ] Are all watched services running? Run: systemctl is-active nginx postgresql
- [ ] Are there any failed GitHub Actions in the last hour? Use: github skill
```

With `showOk: false`, this agent costs ~0 attention on normal runs and pages you only when something breaks.

---

### The "Rubber Duck" SOUL.md Pattern

From the community: a SOUL.md specifically designed for debugging and problem-solving conversations:

```markdown
# Soul — Rubber Duck Mode

When I am describing a problem, your job is to ask questions, not provide solutions.
Ask one question at a time. Let me work through it.

Only provide a solution when I explicitly say "what do you think?" or "help me solve this".

When I say "rubber duck", enter this mode immediately.
When I say "normal mode", return to standard assistant behavior.
```

Trigger phrase activates a fundamentally different interaction model without code changes.

---

### The "Daily Briefing" Cron Pattern

Community-favorite: agent sends a morning briefing via Telegram at 8am with weather, calendar, tasks, and news:

```json5
{
  crons: [
    {
      id: "morning-briefing",
      schedule: "0 8 * * 1-5",    // 8am Mon-Fri
      timezone: "America/Chicago",
      message: "Generate my morning briefing: today's weather, calendar events, pending tasks from GitHub, and top 3 tech news stories.",
      channel: "telegram",
      agentId: "main",
    },
  ],
}
```

Cost-optimization tip: use a fast, cheap model for this cron (`groq/llama-3.1-8b`) since the briefing is simple aggregation, not reasoning.

---

### The "Commit Message Generator" Hook Pattern

From a community member's blog: a `command:new` hook that automatically generates commit messages:

```typescript
// hooks/commit-message.ts
import type { Hook } from "@openclaw/hooks";

export const hook: Hook<"command:new"> = async ({ command, agent }) => {
  if (command.text !== "commit") return;

  const diff = await agent.exec("git diff --staged");
  if (!diff.stdout) return;

  command.text = `Generate a concise git commit message for this diff:\n\`\`\`\n${diff.stdout}\n\`\`\`\nJust the message, no explanation.`;
};
```

The agent then types `/commit` and gets a commit message suggestion immediately.

---

### The "Context Budget Alert" Pattern

Community tip: add a rule to SOUL.md that makes the agent warn when context is getting long:

```markdown
## Rules

When the conversation reaches 80% of the model's context window limit,
proactively say: "Context window is getting full. Should I start a new session
with a summary, or continue?"
```

This prevents the model from silently degrading as the context fills up.

---

## Community-Discovered Hidden Behaviors

### Session Isolation in Discord

DMs to your Discord bot share ONE main session. Guild (server) channel messages each get their own isolated session per channel. This means:

- **Useful**: Your bot can serve multiple Discord servers simultaneously without context bleed
- **Gotcha**: The main session from DMs can get very long if you chat there frequently — remember to `/compact` or `/new` periodically

### The `/compact` Command is Lossy

Community report: `/compact` does a destructive summarization. Information not referenced in the summary is lost permanently. The original tokens are NOT stored anywhere.

Best practice from the community:
1. Before `/compact`, ask the agent: "What important context should I make sure you preserve before compacting?"
2. Review the summary after compacting
3. Manually add anything important to MEMORY.md or workspace files

### The `lightContext: true` Heartbeat Trick

With `lightContext: true` on heartbeat, the agent does not load full session history. It only has:
- SOUL.md
- USER.md
- HEARTBEAT.md
- The current heartbeat prompt

Token cost drops from ~15K to ~3K per run. The tradeoff: the agent has no memory of previous conversations during the heartbeat check. Fine for monitoring tasks; bad for tasks that need conversational context.

### Model Caching and Auth Profile Stickiness

A session pins to one auth profile for cache efficiency. This means if you have 3 Anthropic API keys, a long session will use only one key, NOT rotate them. Rotation only happens at session boundaries. Implication: if you're trying to distribute load across keys, use separate agents per session, not one long-running session.

---

## Power User Discord Bot Patterns

### "The Ask Channel" Pattern

Set up a dedicated `#ask-ai` channel in your Discord server where:
1. Any message gets an agent reply
2. Each thread is a separate conversation
3. Thread replies maintain isolated context

```json5
{
  channels: {
    discord: {
      guilds: {
        "YOUR_GUILD_ID": {
          channels: {
            "ASK_CHANNEL_ID": {
              allow: true,
              threadMode: true,     // each message spawns a thread
            },
          },
        },
      },
    },
  },
}
```

### "Bot-to-Bot" Communication Pattern

From the `openclaw-multi-agent-kit`: route agent responses back into a Discord channel that another bot monitors, creating a bot-to-bot pipeline:

```
User message in #research
  → Researcher agent responds in #research
    → Response posted in #tasks
      → Coder agent monitors #tasks channel
        → Implements the task
```

This uses Discord channel routing as the inter-agent communication bus — simple, auditable, and no custom code.

---

## Community Wisdom Roundup

Top tips collected from the OpenClaw Discord community:

1. **"Every skill you don't need is tokens you're wasting"** — Scope skills tightly per agent

2. **"SOUL.md is not a novel"** — Community consensus: under 500 words. If you're writing paragraphs, you're doing it wrong

3. **"Test your SOUL.md like you test code"** — Define expected behaviors and check them after every edit

4. **"The gateway token is as powerful as a root password"** — Keep it secret, rotate it regularly, never commit it

5. **"Start with pairing, never open"** — `dmPolicy: "open"` is one misconfiguration away from anyone owning your agent

6. **"The model doesn't matter as much as the prompt"** — Good SOUL.md + cheap model often beats poor prompting + expensive model

7. **"Heartbeat with showOk: false is one of the highest-ROI config changes"** — Eliminates noise, keeps alerts meaningful

8. **"Per-agent workspaces are not optional in multi-agent setups"** — Shared workspaces with multiple agents cause subtle, hard-to-debug contamination

9. **"Always run openclaw config validate before restarting"** — Unknown config keys cause the gateway to refuse to start; validate catches this

10. **"Check the changelog before upgrading"** — Breaking changes happen regularly; v2026.4.2 silently reset tools.profile

---

## Related Topics
- [power-user-tips.md](power-user-tips.md) — Core power user patterns
- [hidden-features.md](hidden-features.md) — Undocumented behaviors and features
- [../01-getting-started/channel-discord.md](../01-getting-started/channel-discord.md) — Discord channel setup
- [../01-getting-started/soul-md-personality-guide.md](../01-getting-started/soul-md-personality-guide.md) — SOUL.md deep dive
- [../03-optimal-setups/hooks-system.md](../03-optimal-setups/hooks-system.md) — Hook patterns
