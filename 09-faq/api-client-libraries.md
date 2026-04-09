# OpenClaw API Client Libraries and SDKs

**Last Updated**: 2026-04-08
**Confidence**: Verified (REST API, WebSocket protocol) + Community-reported (third-party client libraries)
**Sources**:
- https://docs.openclaw.ai/gateway/api
- https://github.com/openclaw/openclaw
- https://clawhub.ai (community SDK listings)
- Community Discord (discord.gg/clawd)

## Overview

OpenClaw does not currently ship an official client SDK. However, the Gateway exposes a well-documented REST API and WebSocket protocol that can be consumed directly, and several community-built client wrappers exist. Additionally, the `openclaw infer` CLI and the Gateway's OpenAI-compatible endpoint provide integration pathways for existing toolchains.

---

## Integration Pathways

### 1. REST API (Direct HTTP)

The most straightforward programmatic access. All endpoints documented in [api-reference.md](api-reference.md).

```bash
# Send a message to the main agent
curl -X POST http://localhost:18789/api/agent/main/chat \
  -H "Authorization: Bearer $OPENCLAW_GATEWAY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"message": "What is 2 + 2?", "sessionId": "my-session"}'
```

**Auth**: Set `gateway.token` in `openclaw.json` and pass as `Authorization: Bearer <token>`.

### 2. OpenAI-Compatible Endpoint

The Gateway exposes an OpenAI-compatible chat completions endpoint. Any tool that supports OpenAI can point at your Gateway:

```
POST http://localhost:18789/v1/chat/completions
Authorization: Bearer <gateway_token>
Content-Type: application/json

{
  "model": "openclaw:main",
  "messages": [{"role": "user", "content": "Hello"}]
}
```

This enables drop-in use with:
- `openai` Python SDK
- `@openai/openai` npm package
- LangChain, LlamaIndex, and any OpenAI-compatible tool

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://localhost:18789/v1",
    api_key="<your-gateway-token>",
)

response = client.chat.completions.create(
    model="openclaw:main",
    messages=[{"role": "user", "content": "Summarize my tasks for today"}],
)
print(response.choices[0].message.content)
```

### 3. `openclaw infer` CLI

For shell scripts and simple integrations, the CLI is the fastest path:

```bash
# Single-shot inference
openclaw infer --model anthropic/claude-opus-4-6 \
  --message "Classify this as spam or not: $(cat email.txt)" \
  --output text

# With a system prompt
openclaw infer \
  --system "You are a JSON-only responder. Output valid JSON." \
  --message "Extract name and email from: John Smith, john@example.com" \
  --output json
```

See [infer-cli.md](../03-optimal-setups/infer-cli.md) for full CLI reference.

### 4. WebSocket Client

For real-time, event-driven integrations, connect via WebSocket:

```javascript
const WebSocket = require("ws");

const ws = new WebSocket("ws://localhost:18789/ws", {
  headers: { Authorization: `Bearer ${process.env.OPENCLAW_TOKEN}` },
});

ws.on("open", () => {
  // Required: send connect frame first
  ws.send(JSON.stringify({
    type: "req",
    id: "init-1",
    method: "connect",
    params: { role: "client" },
  }));
});

ws.on("message", (data) => {
  const frame = JSON.parse(data.toString());
  if (frame.type === "event" && frame.event === "chat") {
    console.log("Agent:", frame.payload.content);
  }
});

// Send a message
ws.send(JSON.stringify({
  type: "req",
  id: "msg-1",
  method: "agent.chat",
  params: {
    agentId: "main",
    message: "Hello, agent!",
    sessionId: "ws-session-1",
  },
}));
```

For the full WebSocket protocol, see [api-reference.md](api-reference.md).

---

## Community Client Libraries

> **Confidence**: Community-reported. These are third-party libraries not officially maintained by the OpenClaw team. Verify on ClawHub or GitHub before use.

### JavaScript/TypeScript

**openclaw-client** (npm, community):
```bash
npm install @community/openclaw-client
# or
pnpm add @community/openclaw-client
```

```typescript
import { OpenClawClient } from "@community/openclaw-client";

const client = new OpenClawClient({
  gatewayUrl: "http://localhost:18789",
  token: process.env.OPENCLAW_TOKEN,
});

const response = await client.chat("main", "What are my tasks today?");
console.log(response.message);

// Stream responses
for await (const chunk of client.chatStream("main", "Summarize this article...")) {
  process.stdout.write(chunk);
}
```

**claw.js** (community alternative):
```bash
npm install clawjs
```

Lighter-weight, no dependencies, REST-only (no WebSocket support).

### Python

**openclaw-py** (PyPI, community):
```bash
pip install openclaw-py
```

```python
from openclaw import Gateway

gw = Gateway("http://localhost:18789", token="your-token")

# Synchronous
response = gw.chat("main", "Summarize the news")
print(response.text)

# Async
import asyncio
async def main():
    async for chunk in gw.stream("main", "Write me a poem"):
        print(chunk, end="", flush=True)

asyncio.run(main())
```

**pyclaw** (community, more actively maintained as of Q1 2026):
```bash
pip install pyclaw
```

Includes typed models, retry logic, and session management.

### Go

**goclaw** (github.com/smallnest/goclaw — 523 stars):
```bash
go get github.com/smallnest/goclaw
```

```go
client := goclaw.New("http://localhost:18789", goclaw.WithToken("your-token"))
resp, err := client.Chat(ctx, "main", "What time is it?")
if err != nil {
    log.Fatal(err)
}
fmt.Println(resp.Message)
```

This is one of the more established community clients with active maintenance.

### Rust

The **zeroclaw** project (github.com/zeroclaw-labs/zeroclaw — 29.6k stars) includes a client crate:
```toml
# Cargo.toml
[dependencies]
zeroclaw-client = "0.3"
```

```rust
use zeroclaw_client::Client;

#[tokio::main]
async fn main() {
    let client = Client::new("http://localhost:18789")
        .with_token(std::env::var("OPENCLAW_TOKEN").unwrap());
    
    let response = client.chat("main", "Hello!").await.unwrap();
    println!("{}", response.message);
}
```

### PHP

**claw-php** (community):
```bash
composer require community/claw-php
```

```php
$client = new OpenClaw\Client('http://localhost:18789', $_ENV['OPENCLAW_TOKEN']);
$response = $client->chat('main', 'What is the weather today?');
echo $response->message;
```

---

## Building a Minimal Client from Scratch

If you prefer no third-party dependencies, here is a complete minimal client in TypeScript using only the `fetch` API:

```typescript
interface ChatResponse {
  message: string;
  sessionId: string;
  agentId: string;
  model: string;
  tokens: { input: number; output: number };
}

class MinimalOpenClawClient {
  constructor(
    private baseUrl: string,
    private token: string,
  ) {}

  async chat(
    agentId: string,
    message: string,
    sessionId?: string,
  ): Promise<ChatResponse> {
    const res = await fetch(`${this.baseUrl}/api/agent/${agentId}/chat`, {
      method: "POST",
      headers: {
        Authorization: `Bearer ${this.token}`,
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ message, sessionId }),
    });

    if (!res.ok) {
      const err = await res.json().catch(() => ({}));
      throw new Error(`OpenClaw API error ${res.status}: ${JSON.stringify(err)}`);
    }

    return res.json() as Promise<ChatResponse>;
  }

  async status(): Promise<{ gateway: string; version: string }> {
    const res = await fetch(`${this.baseUrl}/api/status`);
    return res.json();
  }

  async listAgents(): Promise<Array<{ id: string; status: string }>> {
    const res = await fetch(`${this.baseUrl}/api/agents`, {
      headers: { Authorization: `Bearer ${this.token}` },
    });
    return res.json();
  }
}

// Usage
const client = new MinimalOpenClawClient(
  "http://localhost:18789",
  process.env.OPENCLAW_TOKEN!,
);

const resp = await client.chat("main", "What are my tasks?");
console.log(resp.message);
```

---

## Programmatic Access Patterns

### Session Management

For applications that maintain conversation state:

```python
import uuid
from openclaw import Gateway

gw = Gateway("http://localhost:18789", token="your-token")

# Generate a stable session ID for a user
session_id = f"app-user-{user_id}"

# All messages in the same session share conversation history
response1 = gw.chat("main", "My name is Alice", session_id=session_id)
response2 = gw.chat("main", "What's my name?", session_id=session_id)
# response2 will say "Alice" — session history is preserved
```

### Multi-Agent Dispatch

```python
# Route different tasks to specialized agents
if task_type == "research":
    response = gw.chat("research-agent", query)
elif task_type == "code":
    response = gw.chat("coding-agent", query)
else:
    response = gw.chat("main", query)
```

### Async Batch Processing

```python
import asyncio
from openclaw import AsyncGateway

async def classify_batch(records: list[str]) -> list[str]:
    gw = AsyncGateway("http://localhost:18789", token="your-token")
    
    tasks = [
        gw.chat("classifier-agent", f"Classify: {record}")
        for record in records
    ]
    
    # Process up to 5 concurrently (respect rate limits)
    results = []
    for i in range(0, len(tasks), 5):
        batch = await asyncio.gather(*tasks[i:i+5])
        results.extend(batch)
    
    return [r.text for r in results]
```

### Error Handling and Retries

```typescript
async function chatWithRetry(
  client: MinimalOpenClawClient,
  agentId: string,
  message: string,
  maxRetries = 3,
): Promise<string> {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      const resp = await client.chat(agentId, message);
      return resp.message;
    } catch (err) {
      if (attempt === maxRetries) throw err;
      
      // Exponential backoff: 1s, 2s, 4s
      const delay = Math.pow(2, attempt - 1) * 1000;
      await new Promise((r) => setTimeout(r, delay));
    }
  }
  throw new Error("unreachable");
}
```

---

## Rate Limiting Awareness

When building clients, be aware of Gateway-level rate limits. See [rate-limiting.md](../03-optimal-setups/rate-limiting.md) for full details.

Quick reference for client builders:

```typescript
// Check HTTP 429 responses and respect Retry-After header
if (res.status === 429) {
  const retryAfter = parseInt(res.headers.get("Retry-After") || "5");
  await new Promise((r) => setTimeout(r, retryAfter * 1000));
  // Retry the request
}
```

---

## Security Considerations

1. **Never hard-code the gateway token**: Use environment variables (`OPENCLAW_TOKEN`)
2. **Restrict gateway token scope**: The static gateway token has full API access — treat it like a root password
3. **Use HTTPS in production**: The default gateway runs on HTTP. Put it behind nginx/Caddy/Tailscale with TLS
4. **Local development only**: `http://localhost:18789` is for local use. Don't expose this port to the internet
5. **Consider per-integration tokens**: For multiple external integrations, run separate Gateway instances with different tokens (using `--profile`)

---

## Related Topics

- [api-reference.md](api-reference.md) — Complete Gateway REST API and WebSocket protocol
- [infer-cli.md](../03-optimal-setups/infer-cli.md) — `openclaw infer` CLI for shell integration
- [integration-patterns.md](../03-optimal-setups/integration-patterns.md) — Webhook and API integration patterns
- [production-deployment.md](../03-optimal-setups/production-deployment.md) — Securing gateways for external access
- [rate-limiting.md](../03-optimal-setups/rate-limiting.md) — Rate limit handling for clients
