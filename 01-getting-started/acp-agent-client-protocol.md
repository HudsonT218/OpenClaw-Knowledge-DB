# Agent Client Protocol (ACP)

**Last Updated**: 2026-04-08
**Confidence**: Verified (breaking change notes, live docs) + Community-reported (dispatch internals)
**Sources**:
- https://docs.openclaw.ai/concepts/acp
- https://github.com/openclaw/openclaw/releases/tag/v2026.3.2
- https://github.com/openclaw/openclaw/pull/44916

## Overview

The Agent Client Protocol (ACP) is OpenClaw's internal runtime dispatch mechanism that decouples the request routing layer from individual agent execution contexts. Enabled by default since **v2026.3.2**, ACP replaced the older direct-call model and is the foundation for multi-agent coordination, SubAgent spawning, and typed message dispatch.

Set via `runtime.type: "acp"` in `openclaw.json`, or triggered automatically when multi-agent or SubAgent features are in use.

---

## What ACP Does

Before ACP, a message arriving at the gateway was directly handed to the agent runner in the same process context. With ACP:

1. An incoming message (or cron tick, heartbeat event, or API request) is **dispatched** as an ACP event to the correct agent runtime
2. The agent runtime processes the event in an isolated execution context
3. Results are returned via ACP response frames
4. Other agents can subscribe to these response events for coordination

This enables:
- Parallel agent execution without shared state
- Cross-agent message passing with typed envelopes
- Tool call interception at the dispatch boundary (used by hooks)
- Cleaner SubAgent delegation with typed results

---

## Configuration

### Enabling ACP Explicitly

ACP dispatch is enabled by default from v2026.3.2 onward. To set it explicitly:

```json5
{
  runtime: {
    type: "acp",         // "acp" (default since v2026.3.2) | "legacy"
    dispatch: {
      timeout: 30000,    // Per-agent dispatch timeout in ms (default: 30000)
      maxConcurrent: 10, // Max concurrent agent dispatches (default: 10)
    },
  },
}
```

### The v2026.3.2 Breaking Change

In v2026.3.2, ACP dispatch was enabled by default. This had two side effects:

1. **`tools.profile` reset to `"messaging"`** — ACP dispatch changes how tool profiles are initialized. If your coding agent lost file/shell tools after upgrading to v2026.3.2, this is why.

   **Fix**:
   ```bash
   openclaw config set tools.profile coding
   # Or in openclaw.json:
   # tools: { profile: "coding" }
   ```

2. **`registerHttpHandler()` was removed** — The legacy HTTP handler registration API no longer works under ACP. Plugins must migrate to `registerHttpRoute()` (note: different function name).

   **Migration**:
   ```typescript
   // Old (pre-v2026.3.2 — no longer works):
   plugin.registerHttpHandler("/my-endpoint", handler);
   
   // New (v2026.3.2+):
   plugin.registerHttpRoute({
     path: "/my-endpoint",
     method: "POST",
     handler,
   });
   ```

---

## ACP Dispatch Flow

```
Inbound message / API call / cron event
         │
         ▼
  Gateway Dispatcher (ACP)
         │
         ├─ Resolve target agent (by channel binding, agent ID, or routing rule)
         ├─ Apply hooks: message:received, message:preprocessed
         ├─ Enqueue to agent's ACP queue
         │
         ▼
  Agent Runtime (isolated context)
         │
         ├─ Load session state
         ├─ Execute tool calls (via ACP tool bridge)
         ├─ Generate response
         │
         ▼
  ACP Response Frame → Gateway → Channel delivery
         │
         └─ Hooks: before_agent_reply, message:sent
```

---

## ACP Message Envelope Format

ACP dispatches carry a typed envelope:

```typescript
interface AcpDispatch {
  id: string;              // UUID for this dispatch
  agentId: string;         // Target agent
  sessionId: string;       // Session context
  type: "message" | "event" | "tool_result" | "heartbeat" | "cron";
  payload: {
    content: string;       // Message text or event data
    metadata?: Record<string, unknown>;
    channel?: string;      // Source channel
    sender?: string;       // Sender identifier
  };
  priority?: "high" | "normal" | "low"; // Default: "normal"
  timeout?: number;        // Per-dispatch timeout override
}
```

---

## ACP and SubAgents

ACP is the transport layer for SubAgent spawning. When an orchestrator agent calls `sessions_spawn`:

1. The parent agent sends an ACP dispatch with `type: "message"` to the new SubAgent session
2. The SubAgent runs in its own ACP context (separate tool scope, separate memory)
3. Results are returned as `type: "tool_result"` dispatch frames back to the parent
4. Depth tracking is enforced at the ACP layer — a depth-2 SubAgent cannot emit `sessions_spawn`

This is why SubAgent results are strongly typed and can be inspected by hooks at each boundary.

For SubAgent depth and session architecture, see [advanced-agent-architectures.md](../06-models/advanced-agent-architectures.md).

---

## ACP Event Types

| Type | When Triggered |
|------|---------------|
| `message` | New user message from any channel |
| `event` | Internal gateway event (presence, health, etc.) |
| `tool_result` | Response from a tool call (SubAgent or native tool) |
| `heartbeat` | Periodic heartbeat tick |
| `cron` | Scheduled cron job trigger |
| `hook` | Hook invocation from another agent (A2A) |

---

## ACP and Multi-Agent Coordination (A2A)

For Agent-to-Agent (A2A) communication, ACP provides the dispatch path. One agent can send a typed ACP message to another agent by its `agentId`:

```typescript
// In a TypeScript tool/hook handler:
const result = await ctx.dispatch({
  agentId: "research-agent",
  type: "message",
  payload: {
    content: "Research this topic and return a summary",
    metadata: { returnTo: ctx.agentId, correlationId: "task-123" },
  },
});
```

The `dispatch()` function is available in the Plugin SDK context object.

---

## ACP Live Test Mode

For testing, OpenClaw ships a Docker live runner:

```bash
pnpm test:docker:live-acp-bind
```

This spins up a real ACP-connected multi-agent setup against a test gateway, useful for verifying dispatch behavior and SubAgent coordination.

---

## ACP vs Legacy Mode

| Aspect | Legacy Mode | ACP Mode (default) |
|--------|-------------|-------------------|
| Agent execution | In-process, synchronous | Isolated context, async dispatch |
| Multi-agent | No native coordination | Full SubAgent + A2A support |
| Hook interception | Limited | All 13 hook event types supported |
| Tool call audit | Basic logging | Full ACP trace per dispatch |
| Plugin HTTP handlers | `registerHttpHandler()` | `registerHttpRoute()` |
| `tools.profile` init | Preserved | Reset to "messaging" on upgrade |

Legacy mode (`runtime.type: "legacy"`) is still available for compatibility but is not recommended and may be removed in a future version.

---

## Troubleshooting ACP

### Agent not receiving messages after upgrade to v2026.3.2+

```bash
# Check if ACP dispatch is functioning
openclaw logs --follow | grep "acp:"

# Common fix: tools.profile was reset
openclaw config get tools.profile
openclaw config set tools.profile coding
```

### Dispatch timeout errors

```
[ERROR] acp: dispatch timeout for agent:main after 30000ms
```

Increase timeout or reduce context size:
```json5
{
  runtime: {
    dispatch: {
      timeout: 60000,  // Increase to 60 seconds
    },
  },
}
```

### "registerHttpHandler is not a function" after upgrade

Your plugin uses the removed pre-ACP API. Migrate to `registerHttpRoute()`. See the plugin migration guide in [tool-development.md](../07-skills/tool-development.md).

---

## Related Topics

- [advanced-agent-architectures.md](../06-models/advanced-agent-architectures.md) — SubAgent depth, A2A patterns
- [hooks-system.md](../03-optimal-setups/hooks-system.md) — Hook events that fire at ACP dispatch boundaries
- [task-flow.md](../03-optimal-setups/task-flow.md) — Task Flow uses ACP for durable orchestration
- [tool-development.md](../07-skills/tool-development.md) — Plugin SDK `registerHttpRoute()` migration
