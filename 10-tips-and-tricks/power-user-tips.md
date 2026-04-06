# Power User Tips

**Last Updated**: 2026-04-06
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

## Related Topics
- [hidden-features.md](hidden-features.md) — Lesser-known features
- [community-wisdom.md](community-wisdom.md) — Community tips
- [../03-optimal-setups/performance-tuning.md](../03-optimal-setups/performance-tuning.md) — Performance tuning
