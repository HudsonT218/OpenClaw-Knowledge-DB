# Skill Troubleshooting

**Last Updated**: 2026-04-06
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/tools/skills
- https://docs.openclaw.ai/help/faq

## Overview

Common issues with skill loading, visibility, and behavior.

## Skill Not Loading

**Symptom**: Skill installed but agent doesn't seem to use it.

**Check 1: Skill is in the right location**
```bash
openclaw skills list    # list loaded skills
ls ~/.openclaw/workspace/skills/    # workspace skills
ls ~/.openclaw/skills/               # managed skills
```

**Check 2: Gating conditions not met**

If the SKILL.md has `openclaw.requires.binary`, `requires.env`, or `requires.config`, those conditions must be true for the skill to load.

```bash
# Check if required binary exists
which git

# Check if required env var is set
echo $MY_API_KEY

# Check config key
openclaw config get plugins.entries.my-plugin
```

**Check 3: Agent skill allowlist**

If `agents.defaults.skills` or `agents.list[].skills` is set, only those skills are loaded for that agent.

```bash
openclaw config get agents.defaults.skills
```

Fix: Add the skill to the allowlist or clear it:
```bash
openclaw config unset agents.defaults.skills
```

**Check 4: Skill name conflict**

If two skills have the same name, only the higher-precedence one loads. Check precedence order.

---

## Skill Not Behaving Correctly

**Symptom**: Skill loads but agent doesn't follow its instructions.

**Possible causes**:
1. Instructions are ambiguous — make them more specific
2. Another skill is contradicting these instructions — check for conflicts
3. Model is too weak — stronger models follow skill instructions better
4. Skill content is too long — agent may not read all of it

**Debug steps**:
```bash
# Check what skills are loaded
openclaw skills list

# Check session token usage
openclaw status

# View raw skill content
cat ~/.openclaw/workspace/skills/my-skill/SKILL.md
```

---

## Skill Updates Not Taking Effect

**Symptom**: Modified a SKILL.md but changes aren't reflected.

**Fix**: OpenClaw has a skills watcher that auto-refreshes. If it's not working:

```bash
openclaw gateway restart
```

Or force a session reset in chat:
```
/new     # start a new session (reloads all skills)
```

---

## Too Many Skills / Token Overflow

**Symptom**: Very long response times or context length errors.

**Cause**: Too many skill files are being loaded, adding too many tokens.

**Fix**:
```bash
# Check total skill token usage
openclaw skills list

# Use per-agent allowlists to limit skills
openclaw config set agents.defaults.skills '["github", "tasks"]'
```

Or add gating to skills that shouldn't always load:
```yaml
---
name: heavy-skill
openclaw:
  requires:
    env: ["ENABLE_HEAVY_SKILL"]   # only loads when explicitly enabled
---
```

---

## Skills Not Syncing from ClawHub

**Symptom**: `openclaw skills update --all` not pulling latest versions.

**Fix**:
```bash
# Check network / authentication
clawhub whoami

# Force re-install a specific skill
openclaw skills install <skill-slug> --force

# Check for errors
openclaw skills update --all --verbose
```

---

## Skill Security Issues

If you suspect a skill is behaving maliciously:

1. **Disable it immediately**:
   ```bash
   openclaw config set agents.defaults.skills '["safe-skill-1", "safe-skill-2"]'
   ```

2. **Read the SKILL.md**:
   ```bash
   cat ~/.openclaw/workspace/skills/<skill-name>/SKILL.md
   ```

3. **Check logs for unexpected tool calls**:
   ```bash
   openclaw logs --follow
   ```

4. **Remove the skill**:
   ```bash
   rm -rf ~/.openclaw/workspace/skills/<skill-name>/
   ```

5. **Report to ClawHub** if it's a published skill.

---

---

## Memory-Wiki Skill Issues (v2026.4.7+)

The memory-wiki stack was restored as a bundled plugin in v2026.4.7 with structured claim/evidence fields and staleness dashboards. Common issues:

**Symptom**: `memory-wiki` commands not recognized / plugin not loaded.

**Check**: Confirm you're on v2026.4.7+:
```bash
openclaw --version
```

If on an earlier version, update:
```bash
openclaw update
```

**Symptom**: Claims are not surfacing in responses even though they were written.

**Cause**: Freshness-weighted search may be deprioritizing old or low-confidence claims.

**Fix**: Use the staleness dashboard to identify and refresh stale claims:
```bash
openclaw memory-wiki status        # view claim health summary
openclaw memory-wiki lint          # run claim-health linting
openclaw memory-wiki sync          # sync local wiki to memory host
```

**Symptom**: Contradiction detected between two claims.

**Behavior**: The memory-wiki plugin runs contradiction clustering automatically. Contradictions are flagged in `openclaw memory-wiki status` output.

**Resolution**: Manually resolve via the query/apply tooling:
```bash
openclaw memory-wiki query "topic of contradiction"
openclaw memory-wiki apply --resolve-contradiction <claim-id>
```

**Symptom**: Memory-wiki digest not updating.

**Fix**: Force a digest recompile:
```bash
openclaw memory-wiki sync --force-digest
openclaw gateway restart    # if sync alone doesn't help
```

---

## Skills and the `openclaw infer` Hub (v2026.4.7+)

`openclaw infer` is a first-class CLI hub for provider-backed inference added in v2026.4.7. It's separate from the conversational agent — it runs single-shot inference calls directly:

```bash
# Text inference
openclaw infer model "Summarize this file" --file report.pdf

# Image generation
openclaw infer image "a photorealistic lobster in space" --provider fal/flux-1.1-pro

# Audio transcription
openclaw infer audio transcribe recording.mp3

# TTS
openclaw infer tts "Hello world" --voice nova

# Web extraction
openclaw infer web "https://example.com/article"

# Embeddings
openclaw infer embed "Text to embed"
```

**Skills and `openclaw infer` interact differently** than conversational skills. Skills in `SKILL.md` format are injected into conversational sessions — they do not affect `openclaw infer` calls, which bypass the agent system prompt entirely.

If you want `openclaw infer` to use a skill's logic, you need to provide the skill instructions explicitly:
```bash
openclaw infer model --system "$(cat ~/.openclaw/skills/my-skill/SKILL.md)" "Your prompt here"
```

**Common confusion**: Users expecting that installing a skill will modify `openclaw infer` output. It won't — `openclaw infer` is a direct inference call, not an agent session.

---

## Related Topics
- [best-skills.md](best-skills.md) — Skill catalog
- [custom-skill-creation.md](custom-skill-creation.md) — Writing skills
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Security
- [../03-optimal-setups/cli-reference.md](../03-optimal-setups/cli-reference.md) — Full CLI reference including `openclaw infer`
