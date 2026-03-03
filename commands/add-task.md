---
name: add-task
description: Quickly add a task or story to the roadmap
args: "<title> [--type story|task|bug|todo] [--priority low|medium|high|critical]"
---

# Add Task to Roadmap

Quickly add a new item to ElseHub without breaking the flow of conversation.

Parse arguments from the command:
- First positional arg = title
- `--type` = item_type (default: `task`)
- `--priority` = priority (default: `medium`)
- `--epic` = epic name or ID to assign to

Examples:
- `/add-task "Fix login timeout bug" --type bug --priority high`
- `/add-task "Add dark mode toggle" --type story`
- `/add-task "Write unit tests for auth" --priority low`

## Implementation

1. Parse the title and optional flags from the args
2. If `--epic` is provided, call `epic action="list"` and find the matching epic
3. Call `item action="create"` with the parsed values
4. Confirm: "Added: [title] (type, priority) [link if available]"

Keep it fast — this command should complete in one step.
