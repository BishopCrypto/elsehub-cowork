# Project Tracking with ElseHub

## When to Apply This Skill

Apply when the user:
- Asks "what's the status of the project?"
- Asks "what are we working on?" or "what's left?"
- Wants a summary of recent progress
- Is preparing for a standup or team check-in
- Says "catch me up" at the start of a session

## Building a Status Summary

Pull from three sources and synthesize into plain language:

### 1. Stats overview
```
stats
```
Returns: total items, completion rate, status breakdown, recent activity.

### 2. Current work
```
item action="list" status="in_progress"
```

### 3. Epic progress
```
epic action="list"
```

### Synthesizing the Summary

Don't just dump raw data. Translate it into a human-readable summary:

**Good summary:**
> "You're 63% through the current sprint. 3 items are in progress (auth flow, dashboard redesign, API rate limiting). 2 items are blocked. 8 items are completed this week. The 'User Onboarding' epic is your most active one."

**Not helpful:**
> "Here is the raw JSON from the stats endpoint..."

## Status Indicators

| Status | Meaning |
|--------|---------|
| `planned` | Not started yet |
| `in_progress` | Currently being worked on |
| `in_review` | Under review or testing |
| `completed` | Done |
| `blocked` | Waiting on something external |
| `cancelled` | Won't be done |

## Marking Progress

When the user completes work, update items:
```
item action="complete" id="<item_id>" completion_summary="Brief note on what was built"
```

Or update status:
```
item action="update" id="<item_id>" status="in_progress"
```

## Proactive Tracking

If the user mentions completing a task or fixing a bug during a conversation, proactively:
1. Find the corresponding ElseHub item
2. Mark it complete with a brief summary
3. Confirm to the user: "I've marked [item] as complete in ElseHub."

This keeps the roadmap accurate without requiring manual updates.
