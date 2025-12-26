# Security & Safety Notes

AGENT402 is designed to be **non-custodial**.

- Never request or store user private keys
- Wallet signatures are user-controlled
- Agents should not move funds without explicit user consent

## Execution modes

Recommended MVP modes:
- Alerts / notifications
- Read-only analysis

Higher risk (add later with strong safeguards):
- Automated trade execution

## Best practices

- Use unique payment references to prevent replay
- Validate amount + token mint on-chain
- Rate-limit endpoints that return 402
- Log and expose action history for transparency
