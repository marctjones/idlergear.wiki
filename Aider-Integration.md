# Aider Integration

This page describes how to integrate IdlerGear with Aider AI pair programming tool.

## Overview

[Aider](https://aider.chat/) is an AI pair programming tool that runs in your terminal. It excels at code editing with automatic git commits. While Aider doesn't have native MCP support, it can run shell commands and integrate with external MCP servers via wrappers.

## Quick Start

### 1. Configure Aider

Create `.aider.conf.yml` in your project:

```yaml
# Model selection
model: claude-3-sonnet

# Lint integration for IdlerGear checks
lint-cmd: "idlergear check --quiet"
auto-lint: true

# Optional: test command
test-cmd: "idlergear check && pytest"
auto-test: false
```

### 2. Add IdlerGear to Conventions File

Create `.aider.conventions.md`:

```markdown
# Project Conventions

## IdlerGear Integration

This project uses IdlerGear for knowledge management.

### Required Actions

1. Run `/run idlergear context` at session start
2. Create tasks for bugs: `/run idlergear task create "Bug: ..."`
3. Record decisions: `/run idlergear task create "Decision: ..."`
4. Capture ideas: `/run idlergear note create "..."`

### Forbidden

- Do NOT write TODO comments - use IdlerGear tasks instead
- Do NOT create TODO.md files - use IdlerGear tasks
```

### 3. Start Session

```bash
aider
> /run idlergear context
```

## Configuration

### Config File Locations

Aider loads config from multiple locations (later overrides earlier):

1. `~/.aider.conf.yml` (user)
2. `<git-root>/.aider.conf.yml` (project)
3. `<cwd>/.aider.conf.yml` (local)
4. Environment variables (`AIDER_*`)
5. `.env` file
6. Command-line arguments

### Lint Integration

Use IdlerGear's check command as a linter:

```yaml
# .aider.conf.yml
lint-cmd: "idlergear check --file \"$FILE\" --quiet"
auto-lint: true
```

This runs `idlergear check` after every edit, catching:
- TODO comments
- Forbidden file patterns
- Missing context reminders

### Test Integration

Combine IdlerGear checks with your test suite:

```yaml
# .aider.conf.yml
test-cmd: "idlergear check --quiet && pytest"
auto-test: false
```

Run manually with `/test` or enable auto-testing.

### Environment Variables

```bash
# In .env file
AIDER_MODEL=claude-3-sonnet
AIDER_AUTO_LINT=true
AIDER_LINT_CMD="idlergear check --quiet"
```

## In-Chat Commands

Aider provides several commands for IdlerGear integration:

| Command | Description |
|---------|-------------|
| `/run <cmd>` | Run shell command, optionally add output to chat |
| `/test` | Run test command, add output on failure |
| `/add <file>` | Add file to chat context |
| `/undo` | Undo last AI change |
| `/model <name>` | Switch to different model |
| `/help` | Get help |

### Using IdlerGear Commands

```
> /run idlergear context
[Shows project context]

> /run idlergear task create "Bug: null pointer in parser" --label bug
[Creates task]

> /run idlergear task list
[Lists all tasks]
```

## MCP Integration

Aider doesn't have native MCP support, but you can use MCP wrapper tools:

### Option 1: AiderMCP

Use [AiderMCP](https://github.com/fuzemobi/AiderMCP) to expose Aider to MCP-enabled tools:

```bash
pip install aider-mcp-server
aider-mcp-server --setup
```

This creates an MCP server that wraps Aider, allowing other tools to use it.

### Option 2: CLI-First

Use IdlerGear's CLI directly via Aider's `/run` command:

```
> /run idlergear context
> /run idlergear task create "..."
```

This is the recommended approach for most use cases.

## Features

### Automatic Git Commits

Aider automatically commits all changes with descriptive messages. This works well with IdlerGear's philosophy of tracking everything.

### Undo Support

Use `/undo` to revert AI changes:

```
> Fix the bug in parser.py
[Aider makes changes and commits]

> /undo
[Reverts to previous state]
```

### Multi-File Editing

Aider can edit multiple files in a single session:

```
> /add src/parser.py src/lexer.py
> Fix the token handling in both files
```

## Example Workflow

```bash
$ aider

# Start session with context
> /run idlergear context

# Get project state
Vision: Knowledge management for AI assistants
Open tasks: 10
Current plan: v0.3.0

# Work on code
> Fix the authentication bug in auth.py

# Aider edits auth.py and commits

# Track the fix
> /run idlergear task create "Fixed: authentication bug in auth.py" --label bug

# Continue working...
```

## Integration Patterns

### Pattern 1: Lint-Based Enforcement

Use IdlerGear check as linter to enforce rules:

```yaml
# .aider.conf.yml
lint-cmd: |
  idlergear check --file "$FILE" --quiet || exit 1
auto-lint: true
```

### Pattern 2: Manual Commands

Run IdlerGear commands manually as needed:

```
> /run idlergear context
> /run idlergear task create "..."
```

### Pattern 3: Pre-Session Script

Create a wrapper script:

```bash
#!/bin/bash
# aider-start.sh
idlergear context
aider "$@"
```

## Limitations

### No Native MCP

Aider doesn't have built-in MCP support. Use:
- CLI commands via `/run`
- External MCP wrappers
- Lint/test integration

### No Custom Slash Commands

Aider's slash commands are fixed. Alternatives:
- Shell aliases
- Wrapper scripts
- Conventions file

### No Event Hooks

Only lint and test hooks available. Use:
- `--lint-cmd` for post-edit validation
- `--test-cmd` for validation on demand
- Git hooks for commit validation

## Troubleshooting

### Lint Command Failing

1. Test command manually:
   ```bash
   idlergear check --quiet
   echo $?
   ```

2. Check config syntax:
   ```bash
   cat .aider.conf.yml
   ```

3. Disable auto-lint temporarily:
   ```bash
   aider --no-auto-lint
   ```

### IdlerGear Not Initialized

If `/run idlergear context` fails:

```bash
idlergear init
aider
```

### Model Issues

Switch models if one isn't working:

```
> /model gpt-4
```

Or configure in `.aider.conf.yml`:

```yaml
model: gpt-4
```

## See Also

- [[AI Assistant Comparison]] - Compare all assistants
- [[MCP Server]] - Full MCP documentation
- [[Getting Started]] - Initial setup

## External Resources

- [Aider Documentation](https://aider.chat/docs/)
- [Aider Configuration](https://aider.chat/docs/config.html)
- [YAML Config File](https://aider.chat/docs/config/aider_conf.html)
- [Linting and Testing](https://aider.chat/docs/usage/lint-test.html)
- [AiderMCP](https://github.com/fuzemobi/AiderMCP)
