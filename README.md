# SDK (Placeholder)

This folder is reserved for the TypeScript SDK.

Goals:
- handle HTTP 402 responses
- guide the user through payment
- retry with proof
- return the final action result

Minimal API idea:

```ts
const client = new Agent402Client({ endpoint, wallet, network });
const result = await client.runAgent({ agentId, input });
```
