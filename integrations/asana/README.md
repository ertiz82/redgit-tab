# Asana Integration for RedGit

Project and task management integration for Asana.

## Features

- **Task Management**: Create, view, assign, complete tasks
- **Sections as Status**: Use project sections as workflow states
- **Subtasks**: Full subtask support
- **Tags**: Add tags to tasks
- **Team Collaboration**: View members, assign tasks
- **Search**: Find tasks by name

## Installation

```bash
rgt install asana
```

## Setup

1. Generate Personal Access Token at [Asana Developer Console](https://app.asana.com/0/developer-console)
2. Get your Project ID from the project URL

### Configuration

```yaml
integrations:
  asana:
    api_key: "1/xxx:yyy"  # Or ASANA_API_KEY env var
    workspace_id: "123456"  # Auto-detected if empty
    project_id: "789012"
    project_key: "PROJ"

active:
  task_management: asana
```

## Commands

### Workspace & Projects

```bash
# List workspaces
rgt asana workspaces

# List projects
rgt asana projects

# List sections (statuses)
rgt asana sections
```

### Tasks

```bash
# List my tasks
rgt asana issues

# List all project tasks
rgt asana issues --all

# Create task
rgt asana create "Fix login bug"
rgt asana create "Add feature" --notes "Details..." --section "In Progress"

# Move task to section
rgt asana move ASANA-123 "Done"

# Complete task
rgt asana complete ASANA-123

# Search
rgt asana search "login"
```

### Assignment

```bash
# List team members
rgt asana team

# List unassigned tasks
rgt asana unassigned

# Assign task
rgt asana assign ASANA-123 "John"
```

### Subtasks & Tags

```bash
# Show subtasks
rgt asana subtasks ASANA-123

# Add subtask
rgt asana add-subtask ASANA-123 "Sub-item"

# Add tag
rgt asana tag ASANA-123 "urgent"
```

### Status

```bash
rgt asana status
```

## How Sections Work

Asana uses sections within projects as status columns:

```
Project
├── Backlog
├── To Do
├── In Progress
├── Review
└── Done
```

Use `rgt asana move` to change task status by moving to a section.

## ID Format

Task IDs are formatted as `{project_key}-{asana_gid}`:
- `ASANA-1234567890`
- `PROJ-9876543210`

## Limitations

- No native sprint support (use sections or tags)
- Story points not native (use custom fields)
- Issue types not supported (all items are tasks)

## Troubleshooting

### "Project not found"
- Verify project_id is correct
- Check you have access to the project

### "Workspace not found"
- Run `rgt asana workspaces` to list available workspaces
- Set workspace_id in config