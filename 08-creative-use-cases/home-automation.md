# Home Automation

**Last Updated**: 2026-04-06
**Confidence**: Community-reported
**Sources**:
- https://openclaw.ai (community testimonials — @antonplex)
- https://docs.openclaw.ai/tools/skills

## Overview

OpenClaw can control smart home devices, set automations based on personal data (biometrics, calendar, habits), and act as a central home intelligence hub.

## Verified Community Use Cases

### Smart Air Purifier Control (@antonplex)
> "Just got my Winix air purifier, Claude code discovered and confirmed controls working within minutes. Now handing off to my @openclaw so it can handle controlling my room's air quality according to my biomarker optimization goals."

**Pattern**:
1. Claude Code discovers device API
2. Control logic built in minutes
3. Handed to OpenClaw for autonomous 24/7 management
4. Rules driven by personal biomarker/health data

---

## Home Automation Architecture

```
Smart Home Devices (IoT)
    ↕
Home Assistant / Hub
    ↕
OpenClaw (via home-assistant skill or direct API)
    ↕
You (via WhatsApp/Telegram)
```

---

## Home Assistant Integration

The community has built Home Assistant skills for OpenClaw:

```bash
# Install home-assistant skill
openclaw skills install home-assistant
```

Configure the HA connection:
```json5
{
  plugins: {
    entries: {
      "home-assistant": {
        config: {
          baseUrl: "http://homeassistant.local:8123",
          token: "YOUR_LONG_LIVED_ACCESS_TOKEN",
        },
      },
    },
  },
}
```

With this, you can:
```
"Turn off all lights in the living room"
"Set the thermostat to 68°F for tonight"
"What devices are currently on?"
"Lock all doors and set the alarm"
```

---

## Biometric-Driven Automation

Connect health data to home controls:

```markdown
# HEARTBEAT.md
## Every hour during sleep hours (22:00-07:00)
- Check Oura/Whoop sleep stage via health API
- If I'm in deep sleep, dim all lights to 0% and set temp to 65°F
- If I'm in light sleep, pre-warm room to 68°F
- If I'm awake, start coffee maker
```

---

## Morning Routine Automation

```json5
{
  gateway: {
    cron: {
      jobs: [
        {
          id: "morning-routine",
          schedule: "0 7 * * *",
          message: "Run morning routine:\n1. Check today's calendar\n2. Turn on coffee maker\n3. Gradually increase bedroom lights to 100% over 10 minutes\n4. Send me a good morning message with today's weather and schedule"
        }
      ]
    }
  }
}
```

---

## Security and Safety Automations

```
"Monitor the front door camera and alert me on WhatsApp if 
you detect any unusual activity between 11pm and 6am"

"If the smoke alarm sensor triggers, immediately message me 
and my emergency contacts on WhatsApp"

"Lock all doors automatically at 10pm every night"
```

---

## Example: Full Home Intelligence Setup

```markdown
# HEARTBEAT.md

## Every 15 minutes
- Check if anyone is home (presence detection)
- Adjust HVAC based on occupancy

## Nightly at 10pm
- Lock all exterior doors
- Set alarm system to "home" mode
- Dim all lights to 10% in common areas
- Turn off all TVs

## Daily at 6am
- Start morning scene (gradual lights, coffee, news briefing)
- Check weather and adjust day's automations accordingly

## Weekly on Sunday at 6pm
- Send me a home maintenance reminder checklist
- Check if any smart devices need firmware updates
```

---

## Tips

1. **Start with one device** — get comfortable with the Home Assistant skill before scaling up
2. **Use Telegram for control** — fast and reliable for quick commands
3. **Add safety guardrails** — use tool allowlists to prevent the agent from making irreversible changes without confirmation
4. **Test automations manually first** — send commands manually before adding to heartbeat
5. **Log everything initially** — `openclaw logs --follow` while testing new automations

---

## Related Topics
- [automation.md](automation.md) — Cron and heartbeat setup
- [community-showcase.md](community-showcase.md) — Real examples
- [../07-skills/skill-pairing-guide.md](../07-skills/skill-pairing-guide.md) — Skill combinations
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Tool access control
