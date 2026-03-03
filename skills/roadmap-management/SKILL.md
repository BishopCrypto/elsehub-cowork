# Roadmap Management with ElseHub

## When to Apply This Skill

Apply when the user:
- Discusses new features, milestones, or product direction
- Asks "what should we build next?" or "how do we prioritize X?"
- Mentions sprints, releases, or planning sessions
- Wants to break down a feature into trackable work

## Core Workflow

ElseHub organizes work in three layers:

```
Epic        — A feature or milestone (e.g. "User Authentication")
  Story     — A user-facing outcome (e.g. "Users can sign in with Google")
    Task    — A concrete piece of work (e.g. "Set up OAuth provider")
      Todo  — A small subtask or checklist item
```

### Planning a Feature

1. **Create an epic** for the feature container:
   ```
   epic action="create" title="Feature Name" description="..." priority="high"
   ```

2. **Break it into stories** (user-facing outcomes):
   ```
   item action="create" item_type="story" title="User can ..." epic_id="<epic_id>"
   ```

3. **Add tasks** under each story:
   ```
   item action="create" item_type="task" title="Implement ..." epic_id="<epic_id>" parent_id="<story_id>"
   ```

### Now / Next / Later Framing

A useful way to frame roadmap conversations with small teams:

- **Now** - What's being built this sprint/week (status: `in_progress`)
- **Next** - What's lined up after current work (status: `planned`, priority: `high`)
- **Later** - Ideas and future features (status: `planned`, priority: `low` or `medium`)

When users describe priorities, map them to this framing and set statuses accordingly.

### Viewing the Roadmap

```
item action="list" limit=50
epic action="list"
stats
```

Use `stats` to get a health overview: completion percentage, in-progress count, blocked items.

## What to Capture vs. Skip

**Capture as a story:**
- Takes 1+ hours of work
- Has a user-facing outcome
- Would appear on a product roadmap

**Capture as a task:**
- Concrete implementation work
- Technical step within a story

**Skip:**
- Trivial one-liners
- Standard practices everyone follows
- Work that's already captured

## Example

User says: "We need to add email notifications when someone comments on a doc."

Good response:
1. Create epic: "Document Notifications"
2. Create story: "User receives email when their doc is commented on"
3. Create tasks: "Set up Resend email template", "Add comment webhook", "Add user notification preferences"
