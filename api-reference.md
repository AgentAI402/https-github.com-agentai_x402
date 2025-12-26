# API Reference (Example)

> This is an example reference for the MVP. Names and shapes may evolve.

## Run an agent

`POST /v1/agents/{agentId}/run`

**Request**
```json
{
  "input": {
    "token": "SOL",
    "minUsd": 10000
  }
}
```

### 402 Payment Required (example)

```json
{
  "status": 402,
  "message": "Payment required to execute agent action",
  "payment": {
    "amount": "0.01",
    "currency": "SOL",
    "recipient": "<merchant_pubkey>",
    "reference": "<unique_reference>",
    "network": "devnet",
    "ttlSeconds": 600
  }
}
```

### Retry with proof

`POST /v1/agents/{agentId}/run` with:

```json
{
  "input": { "token": "SOL", "minUsd": 10000 },
  "proof": {
    "txSignature": "<tx_sig>",
    "reference": "<unique_reference>"
  }
}
```

### 200 OK (example)

```json
{
  "status": 200,
  "result": {
    "type": "alert",
    "title": "Whale movement detected",
    "details": {
      "wallet": "<address>",
      "amountUsd": 15420,
      "token": "SOL"
    }
  }
}
```
