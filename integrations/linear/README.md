# Linear Integration for RedGit

Modern issue tracking integration for Linear - the issue tracker built for modern software teams.

## Features

- **Issue Management**: Create, view, assign, and transition issues
- **Cycle Support**: Work with Linear's cycles (similar to sprints)
- **Team Collaboration**: View team members, assign issues
- **Project Support**: Access Linear projects
- **Sub-issues**: Parent-child issue relationships
- **Labels & Estimates**: Full support for labeling and estimation
- **Workflow States**: View and use custom workflow states
- **Issue Relations**: Link issues with blocks, related, duplicate

## Installation

```bash
rgt install linear
```

## Configuration

During installation, you'll be prompted for:

1. **API Key**: Generate at [Linear Settings > API](https://linear.app/settings/api)
2. **Team Key**: Your team identifier (e.g., `ENG`, `PROD`)

### Manual Configuration

Add to `.redgit/config.yaml`:

```yaml
integrations:
  linear:
    api_key: "lin_api_xxxxx"  # Or use LINEAR_API_KEY env var
    team_key: "ENG"
    branch_pattern: "feature/{issue_id}-{description}"

active:
  task_management: linear
```

## Commands

### Team & Issues

```bash
# List accessible teams
rgt linear teams

# List my active issues
rgt linear issues

# List all team issues
rgt linear issues --all

# Show team members
rgt linear team

# List unassigned issues
rgt linear unassigned

# Search issues
rgt linear search "login bug"
```

### Issue Operations

```bash
# Create an issue
rgt linear create "Fix login bug"
rgt linear create "Add dark mode" --desc "Implement dark theme" --points 3
rgt linear create "Sub-task" --parent ENG-100

# Assign/unassign
rgt linear assign ENG-123 "John"
rgt linear assign ENG-123 1  # By number from team list
rgt linear unassign ENG-123

# Set estimate
rgt linear estimate ENG-123 5
```

### Cycles (Sprints)

```bash
# Show active cycle
rgt linear cycle

# List all cycles
rgt linear cycles

# Show backlog
rgt linear backlog

# Move issues to cycle
rgt linear move-cycle ENG-1,ENG-2,ENG-3
rgt linear move-cycle ENG-123 --cycle <cycle-id>
```

### Issue Relations

```bash
# Link issues
rgt linear link ENG-123 ENG-456 --type blocks
rgt linear link ENG-123 ENG-456 --type related

# Show issue links
rgt linear links ENG-123

# Show child issues
rgt linear children ENG-100
```

### Workflow & Labels

```bash
# Show workflow states
rgt linear states

# Show available labels
rgt linear labels

# Show projects
rgt linear projects
```

### Status

```bash
# Check integration status
rgt linear status
```

## Branch Naming

Default pattern: `feature/{issue_id}-{description}`

Available variables:
- `{issue_id}`: Full issue ID (e.g., ENG-123)
- `{issue_number}`: Just the number (e.g., 123)
- `{description}`: Cleaned issue title
- `{team_key}`: Team key (e.g., ENG)

Example branches:
- `feature/ENG-123-fix-login-bug`
- `feature/ENG-456-add-dark-mode`

## Git Workflow Integration

When you select a Linear issue with `rgt work`:

1. Branch is created from issue ID
2. Commits can reference the issue
3. Issue comments are added on commit (optional)
4. Issue status can be auto-updated

## API Reference

Linear uses GraphQL API. Key endpoints:

- Issues, Comments, Projects
- Cycles (sprints), Teams, Users
- Workflow states, Labels
- Issue relations

See [Linear API Docs](https://developers.linear.app/docs/graphql/working-with-the-graphql-api) for details.

## Environment Variables

- `LINEAR_API_KEY`: API key (alternative to config file)

## Comparison with Jira

| Feature | Linear | Jira |
|---------|--------|------|
| Sprints | Cycles | Sprints |
| Issue Types | Single type | Multiple types |
| API | GraphQL | REST |
| Boards | Views | Boards |
| Story Points | Estimates | Story Points |

## Troubleshooting

### "Team not found"

Make sure the `team_key` matches exactly (case-sensitive). Run `rgt linear teams` to see available teams.

### "API key invalid"

1. Generate a new key at Linear Settings > API
2. Make sure it's a Personal API key, not an OAuth token
3. Check the key has access to your workspace

### Rate Limiting

Linear has API rate limits. If you hit them:
- Wait a few minutes
- Reduce batch operations
- Use pagination for large queries