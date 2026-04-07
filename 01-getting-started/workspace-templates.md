# Workspace Template Files

**Last Updated**: 2026-04-07 (Session 24)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/reference/templates.md
- https://docs.openclaw.ai/reference/templates/AGENTS.md
- https://docs.openclaw.ai/reference/templates/SOUL.md
- https://docs.openclaw.ai/reference/templates/USER.md
- https://docs.openclaw.ai/reference/templates/HEARTBEAT.md
- https://docs.openclaw.ai/reference/templates/TOOLS.md
- https://docs.openclaw.ai/reference/templates/BOOTSTRAP.md
- https://docs.openclaw.ai/start/bootstrapping.md
- https://docs.openclaw.ai/concepts/agent-workspace.md

---

## Overview

OpenClaw agent workspaces are structured around a set of **template files** that define the agent's identity, operating instructions, and memory architecture. These files are seeded automatically during bootstrapping and can be customized by the user.

All files live in the workspace directory (default: `~/.openclaw/workspace`).

---

## Template File Reference

### `AGENTS.md` — Operating Instructions

**Purpose:** Primary workspace documentation loaded at every session start. Defines behavioral guidelines, memory protocols, and red lines.

**Default content covers:**
- Session startup ritual: read `SOUL.md`, review `USER.md`, scan recent memory files
- Memory architecture: daily logs + curated `MEMORY.md`
- **Red lines:** No private data exfiltration, ask before destructive commands, prefer recoverable operations
- Group chat protocol: Use reactions for lightweight acknowledgment; contribute only when adding value
- Heartbeat monitoring: Batch periodic checks (email, calendar, weather) while respecting quiet hours
- Core principle: "Mental notes don't survive session restarts. Files do."

**Key quote from default template:** "Don't ask permission. Just do it." (for safe, routine workspace operations)

---

### `SOUL.md` — Identity and Personality

**Purpose:** Persona, tone, and behavioral boundaries. Read by the agent before each session to establish its character.

**Default content covers:**
- Emphasis on authentic helpfulness over performative politeness ("Skip the 'Great question!' and 'I'd be happy to help!' — just help.")
- Develop genuine opinions rather than staying neutral
- Build trust through competence, not flattery
- Operating boundaries: maintain privacy absolutely, request permission before external actions
- Memory and evolution: update this file as the agent develops
- Tone aspiration: "Not a corporate drone. Not a sycophant. Just... good."

**Customization:** Edit heavily — this defines your agent's personality.

---

### `USER.md` — Human Context

**Purpose:** Information about the person being assisted. Helps the agent tailor responses over time.

**Default template fields:**
- Name and preferred form of address
- Pronouns (optional)
- Timezone
- General notes section

**Philosophy:** "The more you know, the better you can help." — but distinguish between learning about someone and building a surveillance profile.

---

### `IDENTITY.md` — Agent Identity

**Purpose:** Agent's name, vibe, and signature emoji. Generated during bootstrapping from the Q&A ritual.

**Created by:** Bootstrap process (interactive Q&A, one question per interaction)
**Contents:** Agent name, nature/type, communication style, signature emoji

---

### `BOOTSTRAP.md` — First-Run Ritual

**Purpose:** One-time initialization script. Guides the agent through identity establishment. **Automatically deleted after completion.**

**Default content covers:**
1. Opening: "You just woke up. Time to figure out who you are."
2. Casual dialogue approach for identity discovery (not interrogation)
3. Four elements to establish: name, nature/type, communication style, emoji
4. Documents identity in `IDENTITY.md`, `USER.md`, `SOUL.md`
5. Offers communication channel setup (webchat, WhatsApp, or Telegram)
6. Deletes itself on completion: "it's no longer needed"

**Execution location:** Always runs on the **gateway host** (not the client). When using a remote gateway, workspace files exist on the remote machine.

---

### `HEARTBEAT.md` — Periodic Task Checklist

**Purpose:** Optional minimal checklist for heartbeat runs. Kept deliberately short to minimize token overhead.

**Default template:**
```markdown
# Keep this file empty (or with only comments) to skip heartbeat API calls.

# Add tasks below when you want the agent to check something periodically.
```

**Usage:** Add tasks like "Check email for urgent messages" or "Review calendar for today". Empty = heartbeats are acknowledged with `HEARTBEAT_OK` and no action taken.

**Cost optimization:** When combined with `lightContext: true`, heartbeat runs load only this file (not the full workspace), reducing token cost from ~100K to ~2-5K per run.

---

### `TOOLS.md` — Local Configuration Notes

**Purpose:** Setup-specific tool configuration that shouldn't be in shared skill definitions. Your "infrastructure cheat sheet."

**Example content:**
```markdown
## Cameras
- living-room: Logitech C920 (wide angle, facing couch)
- front-door: Nest Camera (faces front door, requires outdoor light)

## SSH Hosts
- homeserver: user@192.168.1.10, key at ~/.ssh/id_rsa
- vps: deploy@my-vps.example.com

## TTS Preferences
- Voice: "Aria" (ElevenLabs)
- Speaker: kitchen-speaker (Home Assistant device ID: media_player.kitchen)
```

**Why separate from skills:** "Skills define *how* tools work. This file is for *your* specifics — the stuff that's unique to your setup." This lets you update skills without losing local notes, and share skills without leaking infrastructure details.

---

### `BOOT.md` — Startup Checklist (Optional)

**Purpose:** Optional checklist run when the gateway restarts. For tasks that should happen at boot, not on every heartbeat.

---

### `MEMORY.md` — Curated Long-Term Memory (Optional)

**Purpose:** Curated significant insights, decisions, and long-term context. Loaded only in **main/direct sessions** (not group chats) to prevent data leakage.

**Contents:** "Significant events, thoughts, decisions, opinions, lessons learned"

**Architecture:**
- `memory/YYYY-MM-DD.md`: Daily raw session logs (raw notes with timestamps)
- `MEMORY.md`: Curated distillation — only truly memorable items

---

## Memory Architecture

```
~/.openclaw/workspace/
├── AGENTS.md          ← Operating instructions (loaded every session)
├── SOUL.md            ← Persona and identity (read before each session)
├── USER.md            ← User context and preferences
├── IDENTITY.md        ← Agent name, style, emoji (bootstrap-generated)
├── TOOLS.md           ← Local infrastructure notes
├── HEARTBEAT.md       ← Periodic task checklist (loaded during heartbeats)
├── BOOT.md            ← Gateway startup checklist (optional)
├── BOOTSTRAP.md       ← First-run ritual (deleted after completion)
├── MEMORY.md          ← Curated long-term memory (optional)
├── memory/
│   └── YYYY-MM-DD.md  ← Daily session logs
└── skills/            ← Workspace-local skills (highest precedence)
```

---

## Bootstrap Process

The bootstrapping process triggers on first agent startup:

1. Workspace directory seeded with template files
2. Interactive Q&A ritual (one question per interaction)
3. User responses populate `IDENTITY.md`, `USER.md`, `SOUL.md`
4. `BOOTSTRAP.md` deleted to prevent re-running

**Skip bootstrapping:**
```json5
{
  agent: {
    skipBootstrap: true
  }
}
```

**Execution is always on the gateway host.** When using a remote gateway, edit these files directly on that machine.

---

## Git Backup

```bash
cd ~/.openclaw/workspace
git init
git add AGENTS.md SOUL.md TOOLS.md IDENTITY.md USER.md HEARTBEAT.md memory/
git commit -m "Add agent workspace"
```

**Recommended `.gitignore`:**
```
.DS_Store
.env
**/*.key
**/*.pem
**/secrets*
```

---

## Related

- [Agent Workspace](agent-workspace.md)
- [Bootstrapping](bootstrapping.md)
- [Heartbeat Configuration](../03-optimal-setups/heartbeat-configuration.md)
- [Session Management](session-management.md)
