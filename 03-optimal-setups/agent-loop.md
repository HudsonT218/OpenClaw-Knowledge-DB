# Agent Loop Internals

**Last Updated**: 2026-04-07 (Session 14)
**Confidence**: Verified
**Sources**:
- https://docs.openclaw.ai/concepts/agent-loop.md

---

## Overview

The agent loop is a single, serialized run per session that processes a message end-to-end: intake → context assembly → model inference → tool execution → streaming replies → persistence. Understanding the loop helps you configure timeouts, hooks, tool interception, and concurrency.

---

## Entry Points

- **Gateway RPC**: `agent` and `agent.wait`
- **CLI**: `openclaw agent` command

---

## Loop Phases

### 1. Accept & Validate
`agent` RPC validates params, resolves session (sessionKey/sessionId), persists session metadata, returns `{ runId, acceptedAt }` immediately. The agent run begins asynchronously.

### 2. Run (agentCommand)
- Resolves model + thinking/verbose defaults
- Loads skills snapshot
- Calls `runEmbeddedPiAgent` (pi-agent-core runtime)
- Emits lifecycle end/error if the embedded loop doesn't

### 3. Embedded Pi Agent (runEmbeddedPiAgent)
- **Serializes** runs via per-session + global queues (prevents tool/session races)
- Resolves model + auth profile, builds the pi session
- Subscribes to pi events and streams assistant/tool deltas
- Enforces timeout → aborts run if exceeded
- Returns payloads + usage metadata

### 4. Event Bridging (subscribeEmbeddedPiSession)
Bridges pi-agent-core events to OpenClaw agent streams:
- Tool events → `stream: "tool"`
- Assistant deltas → `stream: "assistant"`
- Lifecycle events → `stream: "lifecycle"` (phase: `"start" | "end" | "error"`)

### 5. Wait (agent.wait)
- Waits for lifecycle end/error for `runId`
- Returns `{ status: ok|error|timeout, startedAt, endedAt, error? }`
- Default timeout: **30s** (override with `timeoutMs` param)
- Does **not** stop the agent; only stops waiting

---

## Queueing & Concurrency

Runs are serialized:
- **Per session key** (session lane) — prevents race conditions in session history
- Optionally through a **global lane**

Message channels can configure queue modes that feed this system. See [Command Queue](../01-getting-started/channel-configuration.md) for modes (`collect`, `steer`, `followup`, `interrupt`).

---

## Session & Workspace Preparation

1. Workspace resolved and created (sandboxed runs redirect to sandbox workspace root)
2. Skills loaded (or reused from snapshot) and injected into env and prompt
3. Bootstrap/context files resolved and injected into system prompt
4. Session write lock acquired
5. `SessionManager` opened and prepared before streaming

---

## Hook Points

### Internal Hooks (Gateway Hooks)

| Hook | When it fires | Use case |
|------|--------------|---------|
| `agent:bootstrap` | While building bootstrap files, before system prompt is finalized | Add/remove bootstrap context files |
| Command hooks | On `/new`, `/reset`, `/stop`, and other commands | Custom command behavior |

### Plugin Hooks (Agent & Gateway Lifecycle)

| Hook | Phase | What you can do |
|------|-------|----------------|
| `before_model_resolve` | Pre-session (no messages) | Override provider/model before resolution |
| `before_prompt_build` | After session load (with messages) | Inject `prependContext`, `systemPrompt`, `appendSystemContext` |
| `before_agent_reply` | After inline actions, before LLM call | Claim the turn, return synthetic reply, or silence the turn |
| `agent_end` | After completion | Inspect final message list + run metadata |
| `before_compaction` / `after_compaction` | Around compaction cycles | Observe or annotate |
| `before_tool_call` / `after_tool_call` | Around tool execution | Intercept tool params/results |
| `before_install` | Before skill/plugin install | Block installs |
| `tool_result_persist` | Before writing tool results to transcript | Transform tool results |
| `message_received` / `message_sending` / `message_sent` | Message lifecycle | Inbound + outbound message hooks |
| `session_start` / `session_end` | Session boundaries | Session lifecycle |
| `gateway_start` / `gateway_stop` | Gateway lifecycle | Gateway startup/shutdown |

**Hook decision rules:**
- `before_tool_call: { block: true }` is terminal (stops lower-priority handlers)
- `before_tool_call: { block: false }` is a no-op (does NOT clear a prior block)
- `message_sending: { cancel: true }` is terminal
- `before_install: { block: true }` is terminal

---

## Streaming & Partial Replies

- Assistant deltas stream from pi-agent-core and emit as `assistant` events
- Block streaming can emit partial replies on `text_end` or `message_end`
- Reasoning can stream separately or as block replies

See [Streaming and Chunking](streaming-guide.md).

---

## Reply Shaping & Suppression

Final payloads assembled from:
1. Assistant text (+ optional reasoning)
2. Inline tool summaries (when verbose + allowed)
3. Assistant error text when model errors

**Filtering:**
- The exact silent token `NO_REPLY` / `no_reply` is filtered from outgoing payloads
- Messaging tool duplicates are removed from the final payload list
- If no renderable payloads remain and a tool errored, a fallback tool error reply is emitted (unless a messaging tool already sent a user-visible reply)

---

## Compaction & Retries

- Auto-compaction emits `compaction` stream events and triggers a retry
- On retry, in-memory buffers and tool summaries reset to avoid duplicate output
- See [Context Window Optimization](../05-memory-optimization/context-window-optimization.md)

---

## Timeouts

| Timeout | Default | Config |
|---------|---------|--------|
| `agent.wait` timeout (wait only) | 30s | `timeoutMs` param on `agent.wait` RPC |
| Agent runtime timeout | 48 hours | `agents.defaults.timeoutSeconds` |

---

## Where Runs Can End Early

- Agent timeout (abort)
- AbortSignal (cancel)
- Gateway disconnect or RPC timeout
- `agent.wait` timeout (wait-only — does not stop the agent)

---

## Related

- [Tools Reference](tools-reference.md) — available agent tools
- [Hooks (Automation)](../03-optimal-setups/cron-and-automation.md) — event-driven automation
- [Context Window Optimization](../05-memory-optimization/context-window-optimization.md) — compaction
- [Exec Approvals](../04-security/exec-tool-and-approvals.md) — approval gates for exec
- [Thinking Levels](thinking-levels.md) — reasoning configuration
