---
name: roadmap
description: View the current project roadmap — epics, stories, and progress
---

# Show Roadmap

Fetch and display the current roadmap from ElseHub.

1. Call `stats` to get the overview (completion rate, status breakdown)
2. Call `epic action="list"` to get all epics
3. Call `item action="list" limit=50` to get items

Format as a clean summary:

```
## Project Roadmap

**Overall**: 45% complete (18/40 items done)

### In Progress (3)
- [ ] User authentication flow (high)
- [ ] Dashboard redesign (medium)
- [ ] API rate limiting (medium)

### Epics
- User Onboarding — 60% complete
- Billing Integration — 20% complete

### Planned (12 items)
...
```

If the user passes arguments:
- `/roadmap in_progress` — show only in-progress items
- `/roadmap high` — show only high priority
- `/roadmap 10` — limit to 10 items
- `/roadmap epics` — show only epic overview
