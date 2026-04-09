# Plugin System

**Last Updated**: 2026-04-09 (Cycle 20 — corrected plugin config to use plugins.entries.* format per v2026.4.2+)
**Confidence**: Community-reported
**Sources**:
- https://docs.openclaw.ai/tools/plugins
- https://clawhub.ai
- https://openclaw.ai (community discussion)

## Overview

Plugins extend OpenClaw's core capabilities by adding new tools, provider integrations, and UI elements. Unlike Skills (which are prompt-level markdown instructions), plugins are native code extensions — they add actual new `tool_*` functions the agent can call. This makes them more powerful but also requires more trust.

**Key distinction:**
- **Skills** = markdown files injected into the system prompt; teach the agent new behaviors using existing tools
- **Plugins** = compiled/scripted extensions that add new tools to the agent's tool catalog

---

## Plugin Architecture

```
~/.openclaw/
├── plugins/
│   ├── brave/
│   │   ├── plugin.json         # manifest
│   │   ├── index.js            # plugin entry point
│   │   └── README.md
│   ├── comfyui/
│   │   ├── plugin.json
│   │   └── ...
│   └── custom-plugin/
│       └── ...
```

### Plugin Manifest (`plugin.json`)

```json
{
  "id": "brave",
  "name": "Brave Search",
  "version": "1.2.0",
  "description": "Web search via Brave Search API",
  "author": "OpenClaw Community",
  "tools": ["web_search", "web_fetch"],
  "requires": {
    "env": ["BRAVE_API_KEY"],
    "config": []
  },
  "permissions": ["network"],
  "homepage": "https://clawhub.ai/plugins/brave"
}
```

---

## Installing Plugins

```bash
# Install from ClaWHub registry
openclaw plugins install brave
openclaw plugins install comfyui
openclaw plugins install home-assistant-extended

# Install from a local directory
openclaw plugins install ./my-plugin/

# Install from a git URL
openclaw plugins install https://github.com/user/openclaw-plugin-name

# Install a specific version
openclaw plugins install brave@1.2.0
```

---

## Managing Plugins

```bash
# List all installed plugins
openclaw plugins list

# Show detailed info about a plugin
openclaw plugins info brave

# Check if any plugins have updates
openclaw plugins outdated

# Update a specific plugin
openclaw plugins update brave

# Update all plugins
openclaw plugins update --all

# Disable a plugin without uninstalling it
openclaw plugins disable brave

# Re-enable a disabled plugin
openclaw plugins enable brave

# Uninstall a plugin
openclaw plugins uninstall brave
```

---

## Notable Plugins

### Search & Web

| Plugin | ID | Description | Requires |
|--------|----|-------------|---------|
| Brave Search | `brave` | Web search using Brave's privacy-focused search API | `BRAVE_API_KEY` |
| Serper | `serper` | Google-powered search via Serper.dev | `SERPER_API_KEY` |
| Tavily | `tavily` | AI-optimized web search and extraction | `TAVILY_API_KEY` |

### Image & Media Generation

| Plugin | ID | Description | Requires |
|--------|----|-------------|---------|
| ComfyUI | `comfyui` | Local Stable Diffusion via ComfyUI server | ComfyUI running locally |
| fal.ai | `fal` | Cloud image/video generation | `FAL_API_KEY` |
| Replicate | `replicate` | Replicate model marketplace | `REPLICATE_API_KEY` |
| ElevenLabs | `elevenlabs` | High-quality TTS and voice cloning | `ELEVENLABS_API_KEY` |

### Productivity & Integrations

| Plugin | ID | Description | Requires |
|--------|----|-------------|---------|
| Notion | `notion` | Read/write Notion pages and databases | Notion integration token |
| Linear | `linear` | Issue tracking via Linear | `LINEAR_API_KEY` |
| Jira | `jira` | Atlassian Jira integration | Jira API token |
| Airtable | `airtable` | Airtable base read/write | `AIRTABLE_API_KEY` |

### System & Dev Tools

| Plugin | ID | Description | Requires |
|--------|----|-------------|---------|
| Docker | `docker` | Docker container management | Docker daemon |
| Kubernetes | `k8s` | kubectl-based cluster management | kubeconfig |
| AWS | `aws` | AWS CLI integration | AWS credentials |

> **Note**: Plugin availability may vary. Check https://clawhub.ai for the current registry. Availability is Community-reported — verify before relying on specific plugins.

---

## Configuring Plugin Settings

Plugins can be configured in `openclaw.json` under `plugins.entries.<plugin-id>`:

```json5
{
  plugins: {
    entries: {
      brave: {
        enabled: true,
        apiKey: "${env:BRAVE_API_KEY}",   // reference env var
        maxResults: 10,
        safeSearch: "moderate",
      },
      comfyui: {
        enabled: true,
        endpoint: "http://localhost:8188",
        defaultWorkflow: "sdxl-standard",
      },
      elevenlabs: {
        enabled: true,
        defaultVoice: "Rachel",
        model: "eleven_turbo_v2",
      },
    },
  },
}
```

> **v2026.4.2+ format**: Plugin config entries live under `plugins.entries.<id>`, not directly under `plugins.<id>`. The flat format (`plugins.brave`) was the pre-v2026.4.2 pattern and was removed as part of the xAI/Firecrawl config migration.

### Using Environment Variable References

To avoid hardcoding secrets:
```json5
{
  plugins: {
    entries: {
      brave: {
        apiKey: "${env:BRAVE_API_KEY}",
      },
    },
  },
}
```

OpenClaw will expand `${env:VAR_NAME}` at load time. If the env var is missing, the plugin is disabled with a warning.

---

## Writing a Custom Plugin

Custom plugins are Node.js (or Deno) modules that export a `register` function:

```js
// my-plugin/index.js
module.exports = {
  register(openclaw) {
    openclaw.tool("my_search", {
      description: "Search my internal database",
      parameters: {
        type: "object",
        properties: {
          query: { type: "string", description: "Search query" },
        },
        required: ["query"],
      },
      async execute({ query }) {
        // Your implementation here
        const results = await myDatabase.search(query);
        return { results };
      },
    });
  },
};
```

With manifest:
```json
{
  "id": "my-plugin",
  "name": "My Custom Plugin",
  "version": "1.0.0",
  "description": "Searches my internal database",
  "tools": ["my_search"],
  "permissions": ["network"]
}
```

Install locally:
```bash
openclaw plugins install ./my-plugin/
```

---

## Plugin vs Skill: When to Use Which

| Use Case | Plugin | Skill |
|----------|--------|-------|
| Adding a new tool the agent can call | Yes | No |
| Teaching agent new behaviors with existing tools | No | Yes |
| Integrating with a third-party API | Yes (if needs new tool) | Yes (if reusing web/fetch tools) |
| Custom prompt injection/persona | No | Yes |
| Requires compiled code or binary | Yes | No |
| Non-technical users creating customizations | No | Yes (markdown only) |

---

## Security Considerations

- **Plugins run as native code.** A malicious plugin has the same access as the OpenClaw process — including your filesystem and credentials.
- Always review a plugin's source before installing.
- Only install plugins from trusted sources (official ClaWHub registry or sources you've audited).
- Use the `permissions` field in `plugin.json` to understand what a plugin can access — `network`, `filesystem`, `shell` are the key ones.
- Consider running OpenClaw in a sandboxed user account if using community plugins.

```bash
# Check what permissions a plugin requests before installing
openclaw plugins info brave | grep permissions
```

---

## Troubleshooting Plugins

```bash
# Check if a plugin loaded successfully
openclaw plugins list --status

# View plugin load errors
openclaw logs --level error | grep plugin

# Test a specific plugin tool
openclaw tools test web_search '{"query": "test"}'

# Reinstall a plugin if it's in a bad state
openclaw plugins uninstall brave && openclaw plugins install brave
```

### Common Plugin Issues

| Error | Cause | Fix |
|-------|-------|-----|
| `Plugin failed to load: missing env var` | Required env var not set | Set the env var and restart gateway |
| `Tool 'web_search' already registered` | Two plugins register the same tool | Disable one of them |
| `Permission denied: network` | Plugin needs network access that's blocked | Check firewall / sandbox settings |
| `Plugin version mismatch` | Plugin requires newer OpenClaw version | Run `openclaw upgrade` |

---

## Related Topics
- [../07-skills/best-skills.md](../07-skills/best-skills.md) — Skills vs plugins
- [../07-skills/custom-skill-creation.md](../07-skills/custom-skill-creation.md) — Custom skill creation
- [software-config.md](software-config.md) — Full config reference
- [../04-security/hardening-guide.md](../04-security/hardening-guide.md) — Security best practices
- [../04-security/vulnerability-notes.md](../04-security/vulnerability-notes.md) — CVE-2026-32916: plugin subagent routes used synthetic admin scope (fixed v2026.3.11); CVE-2026-32978: tsx/jiti script runners had approval bypass (fixed v2026.3.11)
