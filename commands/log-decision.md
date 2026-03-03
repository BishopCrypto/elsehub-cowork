---
name: log-decision
description: Log an architectural decision with rationale
args: "<summary> [--rationale <why>] [--tags <tag1,tag2>]"
---

# Log a Decision

Capture an architectural or product decision to ElseHub for future reference.

A decision is worth logging when it has **rationale** — a "because" that explains the trade-off or context.

## Usage

```
/log-decision "Use Stripe for payments" --rationale "Better docs and React SDK than Paddle. Higher fees acceptable at our scale." --tags billing,payments
```

Or with just a summary (Claude will ask for rationale):
```
/log-decision "Chose PostgreSQL over MongoDB"
```

## Implementation

1. Parse summary from the first positional argument
2. If `--rationale` not provided, ask: "What's the rationale for this decision?"
3. Parse optional `--tags` (comma-separated)
4. Call `decision action="log" summary="..." rationale="..." tags="..."`
5. Confirm: "Decision logged: [summary]"

If the user doesn't provide a rationale, ask before logging — a decision without context isn't useful.
