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

## Related Topics
- [best-skills.md](best-skills.md) — Skill catalog
- [custom-skill-creation.md](custom-skill-creation.md) — Writing skills
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Security
