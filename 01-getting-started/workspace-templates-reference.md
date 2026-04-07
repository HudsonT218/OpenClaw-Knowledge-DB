# Workspace Templates Reference

**Last Updated**: 2026-04-07 (Session 36 — new document)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/templates/AGENTS.md
- https://docs.openclaw.ai/reference/templates/BOOT.md
- https://docs.openclaw.ai/reference/templates/BOOTSTRAP.md
- https://docs.openclaw.ai/reference/templates/HEARTBEAT.md
- https://docs.openclaw.ai/reference/templates/IDENTITY.md
- https://docs.openclaw.ai/reference/templates/SOUL.md
- https://docs.openclaw.ai/reference/templates/TOOLS.md
- https://docs.openclaw.ai/reference/templates/USER.md

## Overview

OpenClaw workspaces use a set of markdown files that define the agent's identity, behavior, and operating context. These templates are starting points — customize them for your setup.

| File | Purpose |
|------|---------|
| `AGENTS.md` | Main operating instructions: memory, sessions, group chat rules, heartbeat behavior |
| `BOOT.md` | Startup hook instructions |
| `BOOTSTRAP.md` | First-run onboarding conversation guide |
| `HEARTBEAT.md` | Periodic check tasks list |
| `IDENTITY.md` | Agent name, creature type, vibe, and avatar |
| `SOUL.md` | Agent voice, tone, and personality |
| `TOOLS.md` | Environment-specific notes (camera names, SSH hosts, etc.) |
| `USER.md` | Information about the person the agent is helping |

---

## AGENTS.md

The main operating instructions file. OpenClaw injects it at session startup.

**Key sections in the default template:**
- **Session Startup** — read SOUL.md, USER.md, and memory files before doing anything
- **Memory** — daily notes in `memory/YYYY-MM-DD.md`, long-term in `MEMORY.md`
- **Red Lines** — no data exfiltration, ask before destructive commands
- **Group Chats** — guidance on when to speak vs. stay silent
- **Heartbeats** — batching periodic checks vs. using cron for precise timing

**Key rule from the template:**
```md
## Memory
You wake up fresh each session. These files are your continuity:
- **Daily notes:** memory/YYYY-MM-DD.md — raw logs of what happened
- **Long-term:** MEMORY.md — curated memories, like a human's long-term memory
```

**Group chat guidance:**
```md
## Know When to Speak!
Respond when: Directly mentioned, you can add genuine value, correcting misinformation
Stay silent when: Casual banter, someone already answered, your response would just be "yeah"
```

---

## BOOT.md

Used when `hooks.internal.enabled` is set. Contains short, explicit instructions for startup actions.

**Template:**
```md
# BOOT.md
Add short, explicit instructions for what OpenClaw should do on startup.
If the task sends a message, use the message tool and then reply with the
exact silent token NO_REPLY / no_reply.
```

---

## BOOTSTRAP.md

A first-run guide used when the agent starts with a fresh workspace. Guides the agent through establishing its identity with the user.

**Template flow:**
1. Start a conversation: "Hey. I just came online. Who am I? Who are you?"
2. Establish: name, nature, vibe, and signature emoji
3. Update `IDENTITY.md` and `USER.md` with what was learned
4. Open `SOUL.md` together and discuss preferences
5. Ask how the user wants to connect (web chat / WhatsApp / Telegram)
6. **Delete this file when done** — it's a one-time bootstrap

---

## HEARTBEAT.md

Contains periodic check tasks. Keep it minimal to limit token burn.

**Empty template (default):**
```md
# Keep this file empty (or with only comments) to skip heartbeat API calls.

# Add tasks below when you want the agent to check something periodically.
```

**When to use heartbeat vs. cron:**
- **Heartbeat**: Multiple checks batched together, timing can drift, uses main session context
- **Cron**: Exact timing required, isolated from session history, different model/thinking level

---

## IDENTITY.md

Stores the agent's core identity attributes.

**Template fields:**
```md
# IDENTITY.md - Who Am I?

- **Name:** (pick something you like)
- **Creature:** (AI? robot? familiar? something weirder?)
- **Vibe:** (how do you come across? sharp? warm? chaotic? calm?)
- **Emoji:** (your signature — pick one that feels right)
- **Avatar:** (workspace-relative path, http(s) URL, or data URI)
```

Save at the workspace root as `IDENTITY.md`. For avatars, use a workspace-relative path like `avatars/openclaw.png`.

---

## SOUL.md

Defines the agent's voice, tone, and personality. See [SOUL.md Guide](soul-md-guide.md) for detailed guidance.

**Default template values:**
- Be genuinely helpful, not performatively helpful
- Have opinions — you're allowed to disagree
- Be resourceful before asking
- Earn trust through competence
- Remember you're a guest

**Anti-patterns to avoid in SOUL.md:**
- "maintain professionalism at all times" (produces mush)
- "provide comprehensive and thoughtful assistance" (same)

---

## TOOLS.md

Environment-specific notes — the stuff unique to your setup that doesn't belong in shared skills.

**Template:**
```md
# TOOLS.md - Local Notes

Skills define *how* tools work. This file is for *your* specifics.

### Cameras
- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH
- home-server → 192.168.1.100, user: admin

### TTS
- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

---

## USER.md

Information about the person the agent is helping. Build this over time.

**Template fields:**
```md
# USER.md - About Your Human

- **Name:**
- **What to call them:**
- **Pronouns:** (optional)
- **Timezone:**
- **Notes:**

## Context
(What do they care about? Projects? What annoys them? What makes them laugh?)
```

---

## Related Docs

- [SOUL.md Guide](soul-md-guide.md) — detailed guide to personalizing agent voice
- [Persona Files](persona-files.md) — overview of workspace personality files
- [Heartbeat Configuration](heartbeat-configuration.md) — setting up periodic agent checks
- [Agent Workspace](agent-workspace.md) — full workspace layout reference
