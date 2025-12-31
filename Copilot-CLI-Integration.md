# Copilot CLI Integration

This page describes how to integrate IdlerGear with GitHub Copilot CLI.

## Overview

[GitHub Copilot CLI](https://github.com/github/copilot-cli) brings the power of Copilot coding agent directly to your terminal. It supports MCP servers, custom agents, and custom instructions for extending capabilities.

## Quick Start

### 1. Configure MCP Server

Configure IdlerGear MCP via the Copilot CLI settings or directly in `~/.copilot/config.json`:

```bash
copilot configure
# Select: Add MCP Server
# Command: idlergear-mcp
```

### 2. Create Custom Instructions

Add IdlerGear instructions to your repository's custom instructions file:

```markdown
# IdlerGear Integration

This project uses IdlerGear for knowledge management.

## Required Actions

1. Run `idlergear context` at the start of each session
2. Create tasks for bugs: `idlergear task create "Bug: ..." --label bug`
3. Record decisions: `idlergear task create "Decision: ..." --label decision`
4. Capture ideas: `idlergear note create "..."`
```

### 3. Create IdlerGear Agent (Optional)

Create `~/.copilot/agents/idlergear.md`:

```markdown
---
name: IdlerGear Knowledge Manager
description: Specialized agent for project knowledge management
tools:
  - idlergear
---

You are an IdlerGear knowledge management specialist.

## Your Role

- Track all bugs, decisions, and tech debt as tasks
- Capture ideas and insights as notes
- Maintain project vision and plans
- Provide context at session start

## Session Start Protocol

1. Run `idlergear context` to get current state
2. Summarize open tasks and their priorities
3. Note any active explorations

## Bug Discovery

When you identify a bug:
1. Create task immediately: `idlergear task create "Bug: <description>" --label bug`
2. Include reproduction steps in description
3. Note related files

## Decision Recording

When making architectural decisions:
1. Create task: `idlergear task create "Decision: <what>" --label decision`
2. Include rationale in description
3. Link to related tasks
```

### 4. Verify Installation

```bash
copilot
> /agent idlergear
> Show me the project context
```

## Configuration

### Config File Location

`~/.copilot/config.json` (or location set by `XDG_CONFIG_HOME`)

### MCP Server Configuration

```json
{
  "mcp_servers": {
    "idlergear": {
      "command": "idlergear-mcp",
      "args": []
    }
  },
  "trusted_folders": [
    "/path/to/your/project"
  ]
}
```

### Tool Permissions

Control IdlerGear tool access via command-line flags:

```bash
# Allow all IdlerGear tools
copilot --allow-tool 'idlergear(*)'

# Block specific tools
copilot --deny-tool 'idlergear(task_delete)'

# Allow only safe read operations
copilot --allow-tool 'idlergear(context_show)' \
        --allow-tool 'idlergear(task_list)' \
        --allow-tool 'idlergear(note_list)'
```

## Features

### Custom Agents

Copilot CLI supports custom agent profiles that specialize in different tasks:

```markdown
# ~/.copilot/agents/project-lead.md
---
name: Project Lead
description: Manages project planning and task tracking
tools:
  - idlergear
  - github
---

Focus on:
- Sprint planning using IdlerGear plans
- Task prioritization and assignment
- Vision alignment
```

Invoke with:
```
copilot
> /agent project-lead
```

### Slash Commands

Available commands in Copilot CLI:

| Command | Description |
|---------|-------------|
| `/agent <name>` | Switch to custom agent |
| `/model` | Change AI model |
| `?` | Show help |

### Model Selection

Switch models during session:
```
> /model
```

Available models include Claude Sonnet 4, GPT-5, and others.

## Example Workflow

```bash
$ copilot

You: Start my session with IdlerGear context
Copilot: [Calls idlergear context via MCP]
         Here's your project state:
         - Vision: Knowledge management for AI assistants
         - Open tasks: 10
         - Current plan: v0.3.0 release

You: I found a null pointer bug in the parser
Copilot: [Calls task_create via MCP]
         Created task #87: "Bug: null pointer in parser"

You: Switch to the IdlerGear agent
Copilot: [Switches to idlergear agent profile]
```

## Integration Patterns

### Pattern 1: MCP-Only

Use MCP tools without custom agents:

1. Configure MCP server
2. Add custom instructions
3. Copilot calls tools directly

### Pattern 2: Agent-Based

Create specialized agents for different workflows:

- `idlergear.md` - General knowledge management
- `bug-triage.md` - Bug investigation and tracking
- `planning.md` - Sprint and release planning

### Pattern 3: Hybrid with GitHub

Combine IdlerGear with GitHub's built-in MCP server:

```markdown
# Agent: Full Stack PM
---
tools:
  - idlergear
  - github
---

Use IdlerGear for knowledge management and GitHub for:
- Creating PRs
- Reviewing code
- Managing issues
```

## Limitations

### No Event Hooks

Copilot CLI doesn't support pre/post execution hooks like Claude Code. Alternatives:

1. Use custom instructions to remind about IdlerGear usage
2. Create agent profiles with enforcement rules
3. Use git hooks for validation

### No Slash Commands

Unlike Claude Code's `.claude/commands/`, Copilot uses agent profiles instead. Create an agent for each workflow.

## Troubleshooting

### MCP Server Not Found

1. Verify IdlerGear installation:
   ```bash
   which idlergear-mcp
   ```

2. Check config file:
   ```bash
   cat ~/.copilot/config.json
   ```

3. Reconfigure:
   ```bash
   copilot configure
   ```

### Permission Denied

Add project to trusted folders:
```bash
copilot configure
# Add trusted folder
```

Or use `--allow-tool` flags.

### Agent Not Loading

1. Check agent file syntax (YAML frontmatter + markdown)
2. Verify file location: `~/.copilot/agents/<name>.md`
3. Check for syntax errors in agent definition

## See Also

- [[AI Assistant Comparison]] - Compare all assistants
- [[MCP Server]] - Full MCP documentation
- [[Getting Started]] - Initial setup

## External Resources

- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [Using Copilot CLI](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-copilot-cli)
- [About Copilot CLI](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli)
- [Custom Agents](https://github.blog/changelog/2025-10-28-github-copilot-cli-use-custom-agents-and-delegate-to-copilot-coding-agent/)
