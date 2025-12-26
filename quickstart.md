# Quick Start — Agent Integration

Get up and running with an AGENT402 agent in minutes.

AGENT402 uses **HTTP 402 (Payment Required)** to enable **pay-per-action**:
you only pay when an agent performs an action.

> This is a conceptual MVP. Endpoints and SDKs may change.

---

## 1) Install (SDK placeholder)

```bash
npm install @agent402/sdk
```

If you don't have an SDK yet, you can integrate directly via HTTP (see examples below).

---

## 2) Initialize the client (TypeScript)

```ts
import { Agent402Client } from "@agent402/sdk";

const client = new Agent402Client({
  endpoint: "https://api.agent402.com",
  network: "devnet",
  wallet: yourSolanaWallet, // connected wallet adapter
});
```

---

## 3) Call an agent

When an action is needed, the API returns **402** with payment instructions.
After payment, you retry and receive **200 OK** with the result.

```ts
const result = await client.runAgent({
  agentId: "whale-watch",
  input: {
    token: "SOL",
    minUsd: 10000,
  },
});

console.log(result);
```

---

## 4) What happens under the hood?

- `POST /agents/{id}/run`
- If payment is required → `402 Payment Required` + metadata
- Client performs on-chain payment
- Client retries with proof (tx signature / reference)
- Server verifies → `200 OK`

---

## Next steps

- See `docs/http-402.md`
- See `docs/api-reference.md`
- Try the demo UI in `demo/web/`
