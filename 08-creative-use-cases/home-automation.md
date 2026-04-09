# Home Automation

**Last Updated**: 2026-04-08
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

## MQTT Integration

MQTT is the standard protocol for IoT devices. Many smart home setups use an MQTT broker (Mosquitto is the most common) as a central bus. OpenClaw can publish and subscribe to MQTT topics via the `mqtt` skill or the `exec` tool.

### Installing the MQTT Skill

```bash
openclaw skills install mqtt
```

Configure:
```json5
{
  plugins: {
    entries: {
      mqtt: {
        config: {
          brokerUrl: "mqtt://homeassistant.local:1883",
          username: "openclaw",
          password: "YOUR_MQTT_PASSWORD",
          clientId: "openclaw-agent",
        },
      },
    },
  },
}
```

### Sending Commands via MQTT

Once the skill is configured, you can direct the agent to publish messages:

```
"Turn off the living room lamp"
→ Agent publishes to: home/lights/living-room/set
→ Payload: {"state": "OFF"}
```

Common topic patterns:
```
home/lights/<room>/set          → {"state": "ON"|"OFF", "brightness": 0-255}
home/thermostat/set             → {"temperature": 68, "mode": "heat"}
home/switch/<device>/set        → {"state": "ON"|"OFF"}
home/alarm/set                  → {"action": "arm_home"|"disarm"}
```

### Subscribing to Sensor Data

The agent can read sensor readings from MQTT topics:

```markdown
# HEARTBEAT.md
## Every 5 minutes
- Read current CO2 level from home/sensors/living-room/co2
- If CO2 > 1200 ppm, publish to home/ventilation/set: {"state": "ON", "speed": "high"}
- If CO2 < 800 ppm and ventilation is on, publish: {"state": "OFF"}
```

### Mosquitto Configuration for OpenClaw

If you run your own Mosquitto broker:
```conf
# /etc/mosquitto/conf.d/openclaw.conf
listener 1883
allow_anonymous false
password_file /etc/mosquitto/passwd

# Allow OpenClaw client full access
acl_file /etc/mosquitto/acl

# acl file contents:
# user openclaw
# topic readwrite #
```

---

## Deep Home Assistant Integration

### Home Assistant REST API Patterns

The `home-assistant` skill uses the HA REST API. Key endpoints the agent can use:

```
GET  /api/states                          → all entity states
GET  /api/states/<entity_id>             → single entity state
POST /api/services/<domain>/<service>    → call a service
POST /api/events/<event_type>            → fire an event
GET  /api/history/period/<start>         → historical state data
```

### Calling HA Services Directly

For advanced control not covered by the skill's built-in commands:

```
"Turn on the kitchen scene called 'dinner'"
→ POST /api/services/scene/turn_on
  body: {"entity_id": "scene.dinner"}

"Run the 'good night' HA automation"
→ POST /api/services/automation/trigger
  body: {"entity_id": "automation.good_night"}
```

### Sensor Monitoring with Thresholds

Set up proactive alerts using heartbeat + HA sensor readings:

```markdown
# HEARTBEAT.md
## Every 10 minutes
- GET /api/states/sensor.basement_humidity
- If humidity > 75%, message me on Telegram:
  "Basement humidity is at {value}% — consider running dehumidifier"
- GET /api/states/sensor.outdoor_temperature  
- If outdoor temp < 35°F and I haven't gotten the alert today,
  remind me to cover the outdoor pipes

## Every hour
- GET /api/states/binary_sensor.front_door
- If door has been open > 20 minutes, alert me
```

### Long-Lived Access Token Setup

Required for the HA skill. Generate in Home Assistant:

```
Home Assistant → Profile (bottom left) → Long-Lived Access Tokens → Create Token
```

Copy the token and add to OpenClaw config:
```json5
{
  plugins: {
    entries: {
      "home-assistant": {
        config: {
          baseUrl: "http://homeassistant.local:8123",
          token: "eyJhbGciOiJIUzI1NiIs...",  // your HA token
        },
      },
    },
  },
}
```

The token does not expire unless revoked. Store it carefully — it grants full HA access.

### Exposing HA Externally (Webhook Channel)

If you want to trigger OpenClaw FROM Home Assistant automations:

1. Set up the OpenClaw webhook channel (see `01-getting-started/webhook-channel.md`)
2. In HA, create an automation with action type "Webhook"
3. Set the webhook URL to your OpenClaw gateway endpoint
4. Payload example:
```yaml
# HA automation
- platform: state
  entity_id: binary_sensor.motion_living_room
  to: "on"
action:
  - service: rest_command.openclaw_alert
    data:
      message: "Motion detected in living room at {{ now().strftime('%H:%M') }}"
```

---

## Presence Detection Patterns

### Phone-Based Presence

Use your phone's connection to home WiFi as a presence signal:

```markdown
# HEARTBEAT.md
## Every 2 minutes
- Check if device_tracker.my_iphone is "home" via HA API
- If I just arrived (last state was "not_home"):
  "Welcome home — disarm alarm, set lights to evening scene, 
   start coffee maker, check if there are any alerts I missed"
- If I just left (last state was "home"):
  "Goodbye mode — lock doors, set thermostat to away mode (65°F),
   turn off all non-essential devices, enable security monitoring"
```

### Multi-Person Household

```markdown
## Every 5 minutes
- Check presence for all household members
- If everyone is away:
  "Full away mode — enable all security, set temp to 62°F"
- If last person returns:
  "Welcome back — resume normal mode"
- If guests are present (guest_device_tracker is home):
  "Guest mode — disable personal automations, enable guest welcome scene"
```

---

## Energy Monitoring Integration

If your HA setup includes energy monitoring:

```
"What's my current power consumption?"
→ Agent reads sensor.current_power_consumption
→ "Your home is using 2.4 kW right now. 
   The biggest consumers are: HVAC (1.1 kW), 
   EV charger (0.9 kW), kitchen appliances (0.4 kW)"

"Show me this week's energy usage and flag anomalies"
→ Agent calls /api/history/period for energy sensors
→ Identifies spikes, compares to weekly average
→ "Tuesday at 3pm had an unusual spike to 5.8 kW — the HVAC 
   ran for 3 hours straight. Average for that time slot is 1.2 kW."
```

---

## Safety Guardrails for Home Automation

Home automation agents have real-world consequences. Recommended safety config:

```json5
{
  agents: {
    list: [
      {
        id: "home-automation",
        tools: {
          allow: ["web_fetch", "read", "write", "message"],
          deny: ["exec", "browser"],   // no arbitrary shell commands
        },
        skills: ["home-assistant", "mqtt"],
        // Require confirmation for irreversible actions
        confirmationRequired: ["alarm", "lock", "security"],
      },
    ],
  },
}
```

Key principles:
1. **Never auto-unlock doors** without explicit user confirmation
2. **Never disarm security systems** autonomously
3. **Rate-limit** high-frequency sensor polls — HA has API rate limits
4. **Test in HA simulator** before deploying to real devices
5. **Log all state changes** — `openclaw logs --follow` while testing

---

## Related Topics
- [automation.md](automation.md) — Cron and heartbeat setup
- [community-showcase.md](community-showcase.md) — Real examples
- [../07-skills/skill-pairing-guide.md](../07-skills/skill-pairing-guide.md) — Skill combinations
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Tool access control
