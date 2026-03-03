---
name: capture
description: Capture session knowledge (decisions + items) to ElseHub before it's lost
args: "[decisions|items|all]"
---

# Capture Session to ElseHub

Scan the current conversation and save valuable knowledge to ElseHub.

## What Gets Captured

**Decisions** — Architectural choices made during this session:
- Technology selections with rationale
- Trade-off resolutions
- Non-obvious approaches chosen

**Items** — Significant work identified:
- User-facing features discussed
- Bugs identified
- Work that would appear on a roadmap

## What Gets Skipped

- Trivial implementation details
- Standard practices (using hooks, error handling, etc.)
- Session-specific context ("today we decided...")
- Items already captured

## Implementation

1. Review the conversation for decisions and significant work items
2. For each **decision**: check it has rationale, then call `decision action="log"`
3. For each **item**: check it's user-facing and substantial, then call `item action="create"`
4. Report a summary: "Captured 2 decisions, 3 items to ElseHub"

## Args

- `/capture` or `/capture all` — capture both decisions and items
- `/capture decisions` — decisions only
- `/capture items` — roadmap items only

Keep captures concise and focused on what would be useful to reference in a future session.
