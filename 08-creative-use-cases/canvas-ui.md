# Canvas UI

**Last Updated**: 2026-04-08
**Confidence**: Verified
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/platforms/mac/canvas
- https://github.com/openclaw/openclaw/releases/tag/v2026.4.5

## Overview

Canvas is a lightweight visual workspace embedded in the OpenClaw macOS app via `WKWebView`. It lets agents render live HTML/CSS/JS interfaces, interactive widgets, and A2UI (agent-to-UI) surfaces that you can see and interact with in real time. Canvas sits alongside your chat panel and updates as the agent works.

The Canvas workspace is not just a static viewer — agents can actively control it: showing/hiding the panel, navigating to URLs, executing JavaScript, and capturing snapshots.

---

## Availability

Canvas is currently macOS-only. The macOS app embeds the Canvas panel natively. Linux and Windows users cannot use Canvas at this time. Canvas is served on the same Gateway port (default 18789) but the rendering panel is macOS-native.

---

## How to Enable/Disable

**Enable (default):** Canvas is on by default in the macOS app.

**Disable:** Settings → Allow Canvas → toggle off.

---

## Canvas Storage and URL Scheme

Canvas files are stored per-session:

```
~/Library/Application Support/OpenClaw/canvas/<session>/
```

Served via a custom URL scheme that prevents directory traversal:

```
openclaw-canvas://<session>/<path>
```

If no `index.html` exists in the session directory, a built-in scaffold page displays.

---

## Panel Behavior

| Behavior | Detail |
|----------|--------|
| Positioning | Borderless, resizable — near menu bar or cursor |
| Persistence | Remembers size and position per session |
| Auto-reload | Reloads when local files in the session directory change |
| Multi-session | One visible panel at a time; sessions switch as needed |

---

## Agent API Surface

Agents control Canvas via the Gateway WebSocket. Available operations:

| Operation | Description |
|-----------|-------------|
| Show/hide panel | Make Canvas visible or invisible |
| Navigate | Go to a local path, HTTP(S) URL, or `file://` URL |
| Execute JavaScript | Run JS in the Canvas context (for dynamic updates) |
| Capture snapshot | Take a screenshot of the current Canvas state |

CLI equivalents:
```bash
openclaw nodes canvas present      # show the panel
openclaw nodes canvas navigate <url>
openclaw nodes canvas eval "<js>"
openclaw nodes canvas snapshot
```

---

## A2UI Integration

A2UI (Agent-to-UI) is the structured protocol for agents to render interactive surfaces inside Canvas. It is hosted by the Gateway canvas host and rendered inside the Canvas panel.

**Default A2UI URL:**
```
http://<gateway-host>:18789/__openclaw__/a2ui/
```

**Supported A2UI commands (v0.8):**

| Command | Purpose |
|---------|---------|
| `beginRendering` | Start a rendering session |
| `surfaceUpdate` | Update a rendered surface |
| `dataModelUpdate` | Update the data model |
| `deleteSurface` | Remove a surface |

> **Note:** A2UI v0.9's `createSurface` is not yet supported as of v2026.4.5.

---

## Triggering Agent Runs from Canvas

Canvas pages can initiate agent runs using deep links:

```
openclaw://agent?message=<encoded_message>
```

This lets you embed buttons or links in Canvas HTML that trigger agent tasks.

---

## Security Model

- The custom `openclaw-canvas://` URL scheme blocks directory traversal
- External URLs require explicit agent navigation calls
- Canvas is only accessible locally via the macOS app — it is not served to external connections

---

## Common Agent Canvas Patterns

### Live Dashboard

Agent generates an HTML dashboard and opens it in Canvas:

```
"Build a live status dashboard for my projects and show it in Canvas"
→ Agent creates ~/Library/Application Support/OpenClaw/canvas/<session>/index.html
→ Agent calls canvas present + navigate
→ Dashboard renders in Canvas panel
```

### Iterative Data Visualization

1. Agent fetches data (CSV, API response)
2. Agent renders chart using Chart.js in Canvas
3. You ask follow-up questions → agent updates the chart via JavaScript eval

### Interactive Forms

Agent builds an HTML form in Canvas with a submit button → clicking submit fires a deep link → agent processes the form submission.

---

## Limitations

| Limitation | Detail |
|-----------|--------|
| macOS only | No Canvas panel on Linux or Windows |
| A2UI v0.8 | `createSurface` (v0.9) not yet supported |
| Single panel | Only one session's Canvas visible at a time |
| WKWebView sandbox | Canvas runs in a WebKit sandbox — some JS APIs are restricted |

---

---

## Concrete Canvas Workflow Patterns

### Pattern 1: Live Project Tracker

Build a persistent HTML dashboard tracking GitHub issues and CI status:

```html
<!-- Agent writes this to the session index.html -->
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <style>
    body { font-family: system-ui; background: #0d1117; color: #e6edf3; padding: 20px; }
    .card { background: #161b22; border-radius: 8px; padding: 16px; margin: 12px 0; }
    .status-ok { color: #3fb950; }
    .status-fail { color: #f85149; }
  </style>
</head>
<body>
  <h2>Project Status</h2>
  <div class="card" id="ci-status">Loading CI...</div>
  <div class="card" id="open-prs">Loading PRs...</div>
  <script>
    // Agent updates these via canvas eval
    function updateCI(status) { document.getElementById('ci-status').innerHTML = status; }
    function updatePRs(prs) { document.getElementById('open-prs').innerHTML = prs; }
  </script>
</body>
</html>
```

Agent workflow:
```
1. Agent writes the HTML scaffold to canvas/<session>/index.html
2. Agent calls: canvas present + canvas navigate openclaw-canvas://<session>/index.html
3. Agent fetches GitHub API data
4. Agent calls: canvas eval "updateCI('<span class=\"status-ok\">All green</span>')"
5. Agent repeats on heartbeat to keep data fresh
```

---

### Pattern 2: Interactive Data Explorer

Agent builds a chart that responds to follow-up questions:

```
You: "Show me my sales data as a bar chart in Canvas"
Agent:
  1. Reads ~/Documents/sales-2026.csv from workspace
  2. Writes index.html with Chart.js bar chart
  3. Opens Canvas
  
You: "Break it down by region"
Agent:
  4. Calls canvas eval with new Chart.js dataset segmented by region
  (no reload needed — updates in place)

You: "Download this as PNG"
Agent:
  5. Calls canvas eval "canvas.toDataURL('image/png')" 
  6. Saves the result to workspace/charts/sales-chart.png
```

---

### Pattern 3: Agent Control Panel (A2UI)

Build a multi-button control panel using A2UI so the agent renders a proper interactive surface:

```
You: "Create a smart home control panel in Canvas with buttons 
     for lights, thermostat, and security"

Agent flow:
1. Sends beginRendering to A2UI endpoint
2. Sends surfaceUpdate with HTML containing button grid
3. Buttons fire openclaw://agent?message=<encoded> deep links
4. Clicking "Lights Off" triggers: openclaw://agent?message=turn%20off%20all%20lights
5. Agent receives the trigger, calls Home Assistant, confirms via dataModelUpdate
```

Panel deep link format:
```html
<button onclick="location.href='openclaw://agent?message=turn+off+lights'">
  Lights Off
</button>
```

---

### Pattern 4: Real-Time Log Viewer

For developer use cases — stream log output into Canvas:

```
You: "Monitor my app logs in Canvas and highlight errors in red"

Agent:
1. Writes HTML page with a scrolling <pre> element
2. Opens Canvas panel
3. Reads log file periodically (or tails via exec tool)
4. Calls canvas eval to append new lines:
   appendLog('<span style="color:#f85149">ERROR: DB timeout</span>')
5. Auto-scrolls to bottom with each update
```

---

### Pattern 5: Document Review Interface

For reviewing long documents with annotations:

```
You: "Load my contract draft in Canvas with a sidebar for comments"

Agent:
1. Reads contract.pdf or .md from workspace
2. Renders two-pane HTML: document text left, comment sidebar right
3. Highlights clauses flagged for review
4. You click a section → deep link fires → agent explains that clause
5. Agent adds your comment to a review-notes.md in workspace
```

---

## A2UI Deep Dive

### A2UI vs. Direct HTML

| Approach | When to Use |
|----------|-------------|
| Direct HTML (index.html) | Custom layouts, rich CSS, one-off visualizations |
| A2UI surfaceUpdate | Structured interfaces, persistent surfaces that update incrementally |
| A2UI dataModelUpdate | Keeping UI state synchronized with agent data |

### A2UI Session Lifecycle

```
beginRendering          → opens a session, returns session ID
surfaceUpdate           → set or replace a named surface (pane/widget)
dataModelUpdate         → push new data to an existing surface
deleteSurface           → remove a surface when done
```

Multiple `surfaceUpdate` calls within one session add or replace named surfaces — useful for a dashboard with independent panels that update at different rates.

### Handling A2UI in Agent Prompts

When writing agent instructions for A2UI:

```markdown
# AGENT.md
## Canvas Behavior
- Use A2UI for any persistent UI surfaces
- Always call beginRendering before surfaceUpdate
- Include a "Close" button in every surface using:
  onclick="location.href='openclaw://agent?message=close+canvas'"
- Prefer dark background (#0d1117) for readability on macOS
```

---

## Canvas Snapshot Use Cases

`canvas snapshot` captures the current Canvas state as a PNG. Useful for:

- **Automated reporting**: Agent generates a chart, snapshots it, attaches the PNG to an email or Slack message
- **Visual regression testing**: Snapshot a UI after each code change, compare with previous
- **Async sharing**: Take a snapshot, send via Telegram when the user is away

```bash
# CLI snapshot
openclaw nodes canvas snapshot
# → saves PNG to ~/Library/Application Support/OpenClaw/canvas/<session>/snapshot.png
```

From an agent task:
```
"Build my weekly metrics dashboard, take a snapshot, 
and send the image to my Telegram"
```

---

## Canvas + Multi-Agent Patterns

Canvas works with SubAgent architectures:

```
Orchestrator agent:
  - Manages overall Canvas session
  - Owns the index.html scaffold

SubAgent A (data fetcher):
  - Runs queries, writes JSON to canvas/<session>/data/
  - Calls canvas eval to trigger chart refresh

SubAgent B (analyzer):  
  - Reads the data files
  - Calls surfaceUpdate with insight panel
```

The orchestrator keeps the panel visible while sub-agents populate it asynchronously. Users see results appear live.

---

## Troubleshooting Canvas

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Panel does not appear | Canvas disabled in Settings | Settings → Allow Canvas → Enable |
| "No index.html" scaffold shows | Agent did not write the file yet | Check workspace path; verify agent wrote to correct session directory |
| Deep links do nothing | URL-encoding issue in the href | Encode spaces as `+` or `%20`; test with `openclaw://agent?message=hello` |
| JS eval returns error | WKWebView sandbox restriction | Avoid `eval()`, `localStorage`, and cross-origin fetch inside Canvas |
| Canvas shows blank after navigate | Incorrect session path | Use `openclaw-canvas://<session>/index.html` not `file://` for local files |
| A2UI commands fail | v0.9 command used against v0.8 | Check version: `openclaw --version`; avoid `createSurface` until updated |

---

## Related Topics

- [../03-optimal-setups/tools-reference.md](../03-optimal-setups/tools-reference.md) — All agent tools
- [../06-models/advanced-agent-architectures.md](../06-models/advanced-agent-architectures.md) — A2A and SubAgent patterns
- [../09-faq/api-reference.md](../09-faq/api-reference.md) — Gateway WebSocket API
