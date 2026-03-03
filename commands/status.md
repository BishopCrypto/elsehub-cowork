---
name: status
description: Project health summary — progress, blocked items, recent activity
---

# Project Status

Show a concise health summary of the current ElseHub project.

## Implementation

1. Call `stats` for the overview
2. Call `item action="list" status="blocked"` for blocked items
3. Call `item action="list" status="in_progress"` for active work

Format as a brief health report:

```
## Project Status

**Health**: 63% complete | 3 in progress | 2 blocked

### Active Work
- Dashboard redesign (high)
- API rate limiting (medium)
- Auth flow refactor (high)

### Blocked (2)
- Payment integration — waiting on Stripe approval
- Email notifications — blocked by SMTP setup

### Recent Completions
- User profile page
- Search functionality
- Mobile responsive layout

**Next up**: 5 items planned for this sprint
```

Keep it scannable. Use checkboxes and status icons. Omit sections that are empty.

If the user asks about a specific area (e.g. `/status auth`), filter items to those matching the keyword.
