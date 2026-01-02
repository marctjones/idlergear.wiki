# Slash Commands

This page documents IdlerGear's slash command interface for Claude Code.

## Overview

IdlerGear provides slash commands for user-initiated workflows. These are different from MCP tools (which Claude calls automatically) and rules (which are always-on).

**Key principle**: Slash commands use the `/ig-` prefix to avoid collisions with Claude Code built-ins and other tools.

## Command Reference

### Built-in Command

This command is created automatically by `idlergear new`:

| Command | Description | Usage |
|---------|-------------|-------|
| `/context` | Get project context and ask what to work on | Type at session start |

The `/context` command runs `idlergear context` and summarizes the project vision, open tasks, and recent notes. It's the recommended way to start any Claude Code session.

### Core Commands (Planned)

These commands will be installed with `idlergear install`.

| Command | Description | Usage |
|---------|-------------|-------|
| `/ig-start` | Begin session with project context | Type at session start |
| `/ig-tasks` | List and summarize open tasks | Check status anytime |
| `/ig-bug` | Report a bug | `/ig-bug null pointer in parser` |
| `/ig-note` | Capture an idea or observation | `/ig-note could refactor this later` |

### Extended Commands

Available with `idlergear install --full`.

| Command | Description | Usage |
|---------|-------------|-------|
| `/ig-decision` | Record an architectural decision | `/ig-decision using JWT for auth` |
| `/ig-complete` | Mark a task as done | `/ig-complete 42` |
| `/ig-explore` | Start an investigation (creates note with explore tag) | `/ig-explore why tests are slow` |
| `/ig-vision` | Show project vision | Check project direction |
| `/ig-plan` | Show current plan | Review upcoming work |

## When to Use Slash Commands

### Use Slash Commands For:

- **Session transitions** - Starting or ending a work session
- **Explicit user actions** - When YOU want to trigger something
- **Multi-step workflows** - Commands that do several things
- **Status checks** - When you want formatted output

### Use MCP Tools Instead For:

- **Automated actions** - Let Claude decide when to act
- **Single operations** - Creating one task, reading one note
- **Programmatic access** - When context determines action

### Comparison

| Aspect | Slash Commands | MCP Tools |
|--------|---------------|-----------|
| **Trigger** | User types `/ig-*` | Claude decides |
| **Control** | User-driven | AI-driven |
| **Best for** | Workflows | Data ops |
| **Example** | `/ig-start` | `task_create` |

## Detailed Command Documentation

### `/ig-start`

Begin your coding session with full project context.

**What it does:**
1. Runs `idlergear context`
2. Summarizes project vision
3. Lists open tasks by priority
4. Shows any notes tagged with 'explore'
5. Notes the current plan if any

**Usage:**
```
/ig-start
```

**Example output:**
```
Project: IdlerGear
Vision: Knowledge management API for AI assistants

Open tasks: 12
- 3 bugs (high priority)
- 5 features
- 4 improvements

Open exploration: 1 note tagged 'explore'

Current plan: v0.3.0 release
```

### `/ig-bug`

Report a bug and create a tracked task.

**What it does:**
1. Takes description from command or asks for it
2. Creates task with `bug` label
3. Returns task ID
4. Offers to investigate

**Usage:**
```
/ig-bug null pointer exception in user parser
```

or just:
```
/ig-bug
```
(Claude will ask what the bug is)

**CLI equivalent:**
```bash
idlergear task create "Bug: null pointer exception in user parser" --label bug
```

### `/ig-tasks`

View and summarize all open tasks.

**What it does:**
1. Runs `idlergear task list`
2. Groups by label/priority
3. Highlights blockers
4. Offers to work on specific task

**Usage:**
```
/ig-tasks
```

**CLI equivalent:**
```bash
idlergear task list
```

### `/ig-note`

Quickly capture an idea, observation, or TODO.

**What it does:**
1. Takes content from command or asks
2. Creates note with timestamp
3. Confirms creation

**Usage:**
```
/ig-note this module could be split into smaller files
```

**CLI equivalent:**
```bash
idlergear note create "this module could be split into smaller files"
```

### `/ig-decision`

Record an architectural or design decision.

**What it does:**
1. Takes decision description
2. Creates task with `decision` label
3. Prompts for rationale if not provided

**Usage:**
```
/ig-decision using PostgreSQL instead of SQLite for better concurrency
```

**CLI equivalent:**
```bash
idlergear task create "Decision: using PostgreSQL instead of SQLite for better concurrency" --label decision
```

### `/ig-complete`

Mark a task as completed.

**What it does:**
1. Takes task ID as argument
2. Completes the task
3. Confirms completion

**Usage:**
```
/ig-complete 42
```

**CLI equivalent:**
```bash
idlergear task complete 42
```

### `/ig-explore`

Start an exploration for investigation or research.

**What it does:**
1. Takes exploration topic
2. Creates a note with the 'explore' tag
3. Returns the note ID

**Usage:**
```
/ig-explore why the build is 3x slower than last month
```

**CLI equivalent:**
```bash
idlergear note create "why the build is 3x slower than last month" --tag explore
```

### `/ig-vision`

Display the project vision.

**What it does:**
1. Shows project vision statement
2. Lists key goals if defined

**Usage:**
```
/ig-vision
```

**CLI equivalent:**
```bash
idlergear vision show
```

### `/ig-plan`

Show the current active plan.

**What it does:**
1. Shows current plan name and goals
2. Lists plan tasks if any

**Usage:**
```
/ig-plan
```

**CLI equivalent:**
```bash
idlergear plan show
```

## Why the `/ig-` Prefix?

The `/ig-` prefix ensures IdlerGear commands never conflict with:

1. **Claude Code built-ins**: `/help`, `/clear`, `/cost`, `/memory`, `/doctor`
2. **Future built-in additions**: New Claude Code features
3. **Other tools**: Other projects that might add slash commands

### Alternative Considered

| Option | Pros | Cons |
|--------|------|------|
| `/ig-*` | Short, unique, consistent | 3 extra chars |
| `/idlergear *` | Single command | 10 chars, arg parsing |
| `/bug`, `/task` | Shortest | High collision risk |
| No prefix | Minimal typing | Namespace conflicts |

The `/ig-` prefix is the best balance of brevity and safety.

## Cross-Assistant Portability

Slash commands are Claude Code specific. For other AI assistants:

| Assistant | Alternative |
|-----------|-------------|
| Gemini CLI | MCP tools or `idlergear` CLI |
| Copilot CLI | MCP tools, custom agents |
| Codex CLI | MCP tools or `idlergear` CLI |
| Aider | `/run idlergear ...` |
| Goose | MCP tools or `idlergear` CLI |

The same functionality is always available through MCP tools (universal) or CLI commands.

## Installation

Slash commands are installed with:

```bash
idlergear install
```

Core commands are installed by default. For extended commands:

```bash
idlergear install --full
```

## Customization

You can customize the installed commands by editing files in `.claude/commands/`.

Each command is a markdown file with:
- YAML frontmatter with `description`
- Instructions for Claude to follow

See [[Claude Code Integration]] for details on command file format.

## See Also

- [[Claude Code Integration]] - Full Claude Code setup
- [[MCP Server]] - MCP tool reference
- [[Commands Reference]] - CLI commands
- [[AI Assistant Comparison]] - Cross-assistant features
