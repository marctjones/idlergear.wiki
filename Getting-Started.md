# Getting Started

## Installation

### Recommended: pipx (Isolated Environment)
```bash
pipx install idlergear
```

### Alternative: pip
```bash
pip install idlergear
```

### From Source (Development)
```bash
git clone https://github.com/marctjones/idlergear.git
cd idlergear
pip install -e .
```

## Initialize a Project

```bash
cd my-project
idlergear init
```

This creates the `.idlergear/` directory with:
- `config.toml` - Project configuration
- `vision.md` - Project vision statement
- `tasks/`, `notes/`, `plans/`, `reference/` - Knowledge storage directories

## Install AI Integration

```bash
idlergear install
```

This adds:
- `CLAUDE.md` - Rules and context for Claude Code
- `AGENTS.md` - Universal AI agent instructions
- `.mcp.json` - MCP server configuration (136 tools!)
- `.claude/rules/idlergear.md` - Session rules
- `.claude/hooks/` - Lifecycle hooks

## Basic Usage

### Start AI session with full context
```bash
idlergear session-start
```

Returns project vision, current plan, open tasks, recent notes, and previous session state in ~570 tokens (vs 17K)!

### Check project context
```bash
idlergear context --mode minimal  # ~570 tokens (default)
idlergear context --mode standard  # ~2.5K tokens
idlergear context --mode detailed  # ~7K tokens
```

### Manage tasks
```bash
idlergear task create "Implement feature X"
idlergear task list
idlergear task show 1
idlergear task close 1
```

### Capture notes
```bash
idlergear note create "Found that API requires auth header"
idlergear note list
idlergear note promote 1 --to task
```

### Track file status
```bash
# Mark old file as deprecated (via MCP)
idlergear_file_deprecate(path="api_old.py", successor="api.py")

# Check file status before using
idlergear_file_status(path="api_old.py")
```

### View vision
```bash
idlergear vision show
idlergear vision edit
```

### Create project boards
```bash
idlergear project create "Sprint Backlog"
idlergear project add-task 42 sprint-backlog
idlergear project move-task 42 sprint-backlog in-progress
```

## Configuration

Configure backends in `.idlergear/config.toml`:

```toml
[backends]
task = "github"      # Use GitHub Issues for tasks
note = "local"       # Keep notes local
vision = "github"    # Sync vision to repo

[projects]
auto_add = true      # Auto-add new tasks to default project
default_project = "sprint-backlog"
```

## MCP Server

The IdlerGear MCP server provides **136 tools** across 17 categories for AI assistants:

- **Session Management** (4 tools) - Perfect continuity
- **Knowledge Graph** (6 tools) - 95-98% token savings
- **Project Boards** (9 tools) - Kanban + GitHub sync
- **File Registry** (4 tools) - Track file status
- **Git Integration** (18 tools) - Commit-task linking
- **And 12 more categories...**

See [[MCP Server]] for complete reference.

## Verify Installation

```bash
# Check health
idlergear doctor

# View version
idlergear --version

# Test MCP server
idlergear-mcp
```

## Next Steps

- [[Knowledge Types]] - Learn about all 11 knowledge types
- [[Commands Reference]] - Full command documentation
- [[MCP Server]] - 136 MCP tools for AI assistants
- [[GitHub Integration]] - Sync with GitHub Issues/Projects/Wiki
- [[Claude Code Integration]] - Full Claude Code setup
