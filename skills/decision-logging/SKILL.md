# Decision Logging with ElseHub

## When to Apply This Skill

Apply when the user:
- Debates two or more architectural approaches
- Picks a library, framework, or service over alternatives
- Makes a non-obvious technical trade-off
- Uses phrases like "we decided to...", "let's go with...", "the reason we're not doing X is..."

## What Makes a Decision Worth Logging

A decision worth logging has **rationale** — a "because" that explains the trade-off.

**Log this:**
- "We're using Resend instead of SendGrid because their API is simpler and free tier is generous enough for our scale."
- "Chose server-side rendering for the dashboard because our users are in slow-network regions — client-side hydration would be too slow."

**Skip this:**
- "We're using React." (no trade-off explained)
- "Added error handling to the form." (implementation detail)
- Standard practices every team follows

## How to Log

```
decision action="log"
  summary="Short description of what was decided"
  rationale="Why this choice was made, what alternatives were considered, what trade-offs exist"
  tags="architecture,auth,performance"  (optional, comma-separated)
```

## When to Log

Log **during** the conversation, not after. If you notice a meaningful decision being made:

1. Capture the decision immediately while context is fresh
2. Include both what was decided AND why
3. Mention that you've logged it ("I've captured this decision to ElseHub for future reference")

## Retrieval

Later, decisions can be retrieved:
```
decision action="list"
decision action="search" query="auth"
```

This lets future team members (or Claude in a new session) understand WHY the codebase is the way it is.

## Example

User says: "Let's just store sessions in the database instead of using Redis. Yeah it's slower but we don't want to manage another service."

Log:
```
decision action="log"
  summary="Use database for session storage instead of Redis"
  rationale="Simpler ops — avoids managing a separate Redis service. Performance trade-off acceptable at current scale. Can migrate to Redis if needed."
  tags="architecture,sessions,performance"
```
