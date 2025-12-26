# HTTP 402 in AGENT402

AGENT402 uses HTTP 402 as a **native pay-per-action** mechanism.

## Why 402?

- Clear signal: payment is required to proceed
- Fits agent execution: action = request = payment
- Replaces subscriptions with usage-based access

## Meaning in AGENT402

- `402 Payment Required` → the agent is ready to perform an action, but it must be paid
- `200 OK` → payment verified, action executed, result returned

## Key idea

**No payment → no execution.**
