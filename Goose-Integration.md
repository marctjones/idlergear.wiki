# Goose Integration

This page describes how to integrate IdlerGear with Block's Goose AI agent.

## Overview

[Goose](https://github.com/block/goose) is Block's open-source AI agent that runs locally. It features native MCP support, extensible architecture, and works with any LLM. Goose reads project hints from `.goosehints` or `AGENTS.md` files.

## Quick Start

### 1. Configure MCP Extension

Add IdlerGear to `~/.config/goose/config.yaml`:

```yaml
extensions:
  idlergear:
    type: mcp
    command: idlergear-mcp
    args: []
```

Or use the CLI:

```bash
goose configure
# Select: Add Extension → Command-line Extension
# Command: idlergear-mcp
```

### 2. Create Project Hints

Create `.goosehints` in your project root:

```
# IdlerGear Knowledge Management

This project uses IdlerGear for knowledge management.

## Session Start
Run `idlergear context` at the start of each session.

## When You Find Bugs
Create a task: `idlergear task create "Bug: description" --label bug`

## When Making Decisions
Record it: `idlergear task create "Decision: what you decided" --label decision`

## Capturing Ideas
Create notes: `idlergear note create "Your idea here"`

## Forbidden
- Do NOT write TODO comments - use IdlerGear tasks
- Do NOT create TODO.md files - use IdlerGear tasks
```

### 3. Start Session

```bash
goose session
> Show me the IdlerGear tools
```

## Configuration

### Config File Location

`~/.config/goose/config.yaml`

### MCP Extension Configuration

```yaml
extensions:
  idlergear:
    type: mcp
    command: idlergear-mcp
    args: []
    env:
      IDLERGEAR_BACKEND: github
```

### Context Files

Goose looks for context files in this order:

1. `AGENTS.md` (OpenAI standard)
2. `.goosehints` (Goose-specific)

Configure custom context files:

```bash
export CONTEXT_FILE_NAMES='["AGENTS.md", ".goosehints", "GEMINI.md"]'
```

### Goosehints Locations

**Global hints** (all sessions):
```
~/.config/goose/.goosehints
```

**Local hints** (project-specific):
```
<project-root>/.goosehints
```

When both exist, local hints take priority for conflicts.

## Features

### Built-in Extensions

Goose includes several extensions that complement IdlerGear:

| Extension | Description | IdlerGear Synergy |
|-----------|-------------|-------------------|
| **Developer** | General development tools | Use with IdlerGear tasks |
| **Memory** | Stores user preferences | Remember IdlerGear patterns |
| **Todo** | Platform-level todos | Parallels IdlerGear tasks |
| **Skills** | Specialized capabilities | Create IdlerGear skills |

### Smart Extension Discovery

Goose auto-suggests extensions based on tasks:

```
You: I need to track this bug in IdlerGear
Goose: [Suggests enabling IdlerGear extension if not already active]
```

### Session Extensions

Enable extensions for specific sessions:

```bash
goose session --with-extension "idlergear-mcp"
```

Or with built-in extensions:

```bash
goose session --with-builtin "developer,memory"
```

### Security Scanning

Goose scans external extensions for malware before activation. IdlerGear's MCP server is safe but may prompt for confirmation on first use.

## Goosehints Best Practices

### Token Efficiency

Goosehints are loaded with every request. Keep them concise:

```
# Good - Concise
Use IdlerGear for knowledge. Run `idlergear context` at start.

# Avoid - Verbose
IdlerGear is a comprehensive knowledge management system that...
```

### Reference External Files

Instead of duplicating content, reference files:

```
# .goosehints
See /docs/CONVENTIONS.md for coding standards.
Use IdlerGear commands as documented in /docs/IDLERGEAR.md.
```

### Priority Order

Put most important instructions first:

```
# .goosehints

## CRITICAL: Always Do This
1. Run idlergear context at session start
2. Create tasks for ALL bugs

## Nice to Have
- Use descriptive task names
```

## Example Workflow

```bash
$ goose session

You: Start my session
Goose: [Reads .goosehints, calls context_show via MCP]
       Project: IdlerGear
       Vision: Knowledge management for AI
       Open tasks: 10

You: I found a memory leak in the cache module
Goose: [Calls task_create via MCP]
       Created task #89: "Bug: memory leak in cache module"
       I've tracked this bug. Want me to investigate?

You: Yes, and add an exploration for it
Goose: [Calls explore_create via MCP]
       Created exploration: "Investigate cache memory leak"
```

## Integration Patterns

### Pattern 1: MCP-First

Use MCP for all operations:

```yaml
# config.yaml
extensions:
  idlergear:
    type: mcp
    command: idlergear-mcp
```

```
# .goosehints
Use IdlerGear MCP tools for all knowledge management.
```

### Pattern 2: CLI Fallback

When MCP isn't configured:

```
# .goosehints
Run IdlerGear CLI commands for knowledge management:
- `idlergear context` - get project state
- `idlergear task create "..."` - create tasks
- `idlergear note create "..."` - create notes
```

### Pattern 3: Hybrid with Memory

Combine IdlerGear with Goose's Memory extension:

```
# .goosehints
Use IdlerGear for project knowledge (tasks, plans, vision).
Use Goose Memory for personal preferences and patterns.
```

## Limitations

### No Custom Commands

Goose doesn't have slash commands. Use:
- Goosehints for session-start instructions
- Natural language requests
- CLI commands via shell

### No Event Hooks

No pre/post execution hooks. Use:
- Goosehints for behavioral guidance
- Git hooks for validation
- IdlerGear check command manually

### Single Context File Priority

Only one context file format is loaded. Configure via `CONTEXT_FILE_NAMES` if needed.

## Troubleshooting

### Extension Not Loading

1. Check config:
   ```bash
   cat ~/.config/goose/config.yaml
   ```

2. Verify IdlerGear:
   ```bash
   which idlergear-mcp
   ```

3. Reconfigure:
   ```bash
   goose configure
   ```

### Hints Not Applied

1. Check file location:
   ```bash
   ls -la .goosehints
   ```

2. Check for syntax errors (plain text only)

3. Verify Developer extension is enabled

### MCP Timeout

If IdlerGear operations time out:

```yaml
extensions:
  idlergear:
    type: mcp
    command: idlergear-mcp
    timeout: 60000  # 60 seconds
```

## See Also

- [[AI Assistant Comparison]] - Compare all assistants
- [[MCP Server]] - Full MCP documentation
- [[Getting Started]] - Initial setup

## External Resources

- [Goose GitHub](https://github.com/block/goose)
- [Goose Documentation](https://block.github.io/goose/)
- [Using Goosehints](https://block.github.io/goose/docs/guides/using-goosehints/)
- [Using Extensions](https://block.github.io/goose/docs/getting-started/using-extensions/)
- [Block Announcement](https://block.xyz/inside/block-open-source-introduces-codename-goose)
