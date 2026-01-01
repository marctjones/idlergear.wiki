# Projects (Kanban Boards)

Projects in IdlerGear are Kanban-style boards that organize tasks into columns. They integrate with GitHub Projects v2 for team collaboration.

## Quick Start

```bash
# Create a project
idlergear project create "Sprint 1"

# Add tasks to columns
idlergear project add-task "sprint-1" 42
idlergear project add-task "sprint-1" 43 --column "In Progress"

# Move tasks through the workflow
idlergear project move "sprint-1" 42 "In Progress"
idlergear project move "sprint-1" 42 "Review"
idlergear project move "sprint-1" 42 "Done"

# View the board
idlergear project show "sprint-1"
```

## CLI Commands

| Command | Description |
|---------|-------------|
| `project create <title>` | Create a new project board |
| `project list` | List all projects |
| `project show <name>` | Show project with all columns and tasks |
| `project delete <name>` | Delete a project |
| `project add-task <project> <task_id>` | Add task to a project |
| `project remove-task <project> <task_id>` | Remove task from project |
| `project move <project> <task_id> <column>` | Move task to column |
| `project sync <name>` | Sync project to GitHub Projects v2 |
| `project link <name> <github_num>` | Link to existing GitHub Project |

## Default Columns

New projects have these columns by default:
1. **Backlog** - Work not yet started
2. **In Progress** - Active work
3. **Review** - Under review/testing
4. **Done** - Completed work

## Custom Columns

Create projects with custom columns:

```bash
idlergear project create "My Kanban" \
  --column "Todo" \
  --column "Doing" \
  --column "Testing" \
  --column "Done"
```

## GitHub Projects v2 Integration

### Create with GitHub Sync

```bash
# Create locally AND on GitHub
idlergear project create "Sprint 1" --github
```

### Sync Existing Project

```bash
# Sync local project to GitHub
idlergear project sync "sprint-1"
```

### Link to Existing GitHub Project

```bash
# List GitHub projects
idlergear project list --github

# Link local project to GitHub project #5
idlergear project link "sprint-1" 5
```

## MCP Tools

For AI assistants using MCP:

| Tool | Description |
|------|-------------|
| `idlergear_project_create` | Create a project board |
| `idlergear_project_list` | List projects |
| `idlergear_project_show` | Show project details |
| `idlergear_project_add_task` | Add task to project |
| `idlergear_project_remove_task` | Remove task from project |
| `idlergear_project_move_task` | Move task between columns |
| `idlergear_project_sync` | Sync to GitHub Projects |
| `idlergear_project_link` | Link to GitHub Project |

## Storage

Projects are stored in `.idlergear/projects/` as JSON files:

```json
{
  "id": "sprint-1",
  "title": "Sprint 1",
  "columns": ["Backlog", "In Progress", "Review", "Done"],
  "tasks": {
    "Backlog": ["44", "45"],
    "In Progress": ["42", "43"],
    "Review": [],
    "Done": ["41"]
  },
  "github_project_number": 5,
  "github_project_id": "PVT_kwDOA...",
  "created_at": "2026-01-01T10:00:00Z"
}
```

## Workflow Example

```bash
# 1. Create project for a sprint
idlergear project create "Sprint 2026-01" --github

# 2. Create tasks and add to backlog
idlergear task create "Implement login" --priority high
idlergear project add-task "sprint-2026-01" 108

idlergear task create "Add password reset" --priority medium
idlergear project add-task "sprint-2026-01" 109

# 3. Start working on a task
idlergear project move "sprint-2026-01" 108 "In Progress"

# 4. Send for review
idlergear project move "sprint-2026-01" 108 "Review"

# 5. Complete the task
idlergear project move "sprint-2026-01" 108 "Done"
idlergear task close 108

# 6. View progress
idlergear project show "sprint-2026-01"
```
