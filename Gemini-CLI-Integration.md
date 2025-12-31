# Gemini CLI Integration

This page describes how to integrate IdlerGear with Google's Gemini CLI.

## Overview

[Gemini CLI](https://github.com/google-gemini/gemini-cli) is an open-source AI agent that brings Gemini directly to your terminal. It supports MCP (Model Context Protocol) for extending capabilities with custom tools.

## Quick Start

### 1. Configure MCP Server

Add IdlerGear to `~/.gemini/settings.json`:

```json
{
  "mcpServers": {
    "idlergear": {
      "command": "idlergear-mcp",
      "args": [],
      "timeout": 30000
    }
  }
}
```

### 2. Create Project Instructions

Create `GEMINI.md` in your project root:

```markdown
# Project: My Project

## IdlerGear Integration

This project uses IdlerGear for knowledge management.

### Session Start
Run `idlergear context` at the start of each session.

### When You Find Bugs
Create a task: `idlergear task create "Bug: description" --label bug`

### When Making Decisions
Record it: `idlergear task create "Decision: what you decided" --label decision`

### Capturing Ideas
Create notes: `idlergear note create "Your idea here"`
```

### 3. Verify Installation

```bash
gemini
> Show me the available IdlerGear tools
```

## Configuration Options

### Settings File Locations

Gemini CLI uses hierarchical settings (later files override earlier):

1. Default values (hardcoded)
2. User settings: `~/.gemini/settings.json`
3. Project settings: `.gemini/settings.json`
4. System settings: `/etc/gemini-cli/settings.json`
5. Environment variables
6. Command-line arguments

### MCP Server Configuration

```json
{
  "mcpServers": {
    "idlergear": {
      "command": "idlergear-mcp",
      "args": [],
      "env": {
        "IDLERGEAR_BACKEND": "github"
      },
      "timeout": 30000,
      "trust": false,
      "includeTools": ["task_create", "task_list", "context_show"],
      "excludeTools": ["task_delete"]
    }
  }
}
```

**Options:**
- `command` - Path to MCP server executable
- `args` - Command-line arguments
- `env` - Environment variables for the server
- `timeout` - Request timeout in milliseconds
- `trust` - Skip confirmation dialogs (use cautiously)
- `includeTools` - Whitelist specific tools
- `excludeTools` - Blacklist specific tools

### Tool Filtering

Control which IdlerGear tools Gemini can access:

```json
{
  "mcpServers": {
    "idlergear": {
      "command": "idlergear-mcp",
      "includeTools": [
        "task_create",
        "task_list",
        "task_complete",
        "note_create",
        "context_show"
      ]
    }
  }
}
```

### Context File Configuration

Change the project instructions filename:

```json
{
  "contextFileName": "GEMINI.md"
}
```

Multiple context files can be loaded from included directories:

```json
{
  "includeDirectories": ["/path/to/shared/configs"],
  "loadMemoryFromIncludeDirectories": true
}
```

## Features

### Unique to Gemini CLI

| Feature | Description | IdlerGear Use |
|---------|-------------|---------------|
| **Auto Accept** | Auto-approve safe operations | Skip confirmations for read tools |
| **Sandbox Mode** | Docker/Podman isolation | Run MCP in sandboxed environment |
| **Session Checkpoints** | Save/restore session state | Recover context after restart |
| **OAuth for MCP** | Secure remote MCP access | Future: hosted IdlerGear service |
| **Telemetry** | OpenTelemetry support | See issue #86 |

### Auto Accept

Enable auto-acceptance for IdlerGear read operations:

```json
{
  "autoAccept": true,
  "mcpServers": {
    "idlergear": {
      "command": "idlergear-mcp",
      "trust": true
    }
  }
}
```

### Sandbox Mode

Run Gemini CLI in a sandbox:

```json
{
  "sandbox": "docker"
}
```

The MCP server must be accessible from within the container.

## Example Workflow

```
$ gemini

You: What's the current project status?
Gemini: [Calls context_show tool]

You: I found a bug in the authentication module
Gemini: [Calls task_create with "Bug: authentication module issue"]

You: Let me see all open tasks
Gemini: [Calls task_list]
```

## Limitations

### No Custom Commands

Gemini CLI doesn't support custom slash commands like Claude Code's `.claude/commands/`. Use the CLI directly:

```bash
# Before starting Gemini
idlergear context
```

### No Event Hooks

No equivalent to Claude Code's hooks. Use lint/test integration if needed:

```json
{
  "coreTools": ["shell_execute"]
}
```

Then ask Gemini to run `idlergear check` after edits.

## Troubleshooting

### Tools Not Appearing

1. Check MCP server configuration:
   ```bash
   cat ~/.gemini/settings.json | jq '.mcpServers'
   ```

2. Verify IdlerGear is installed:
   ```bash
   which idlergear-mcp
   ```

3. Test MCP server directly:
   ```bash
   echo '{"jsonrpc":"2.0","method":"tools/list","id":1}' | idlergear-mcp
   ```

### Timeout Errors

Increase timeout in settings:

```json
{
  "mcpServers": {
    "idlergear": {
      "command": "idlergear-mcp",
      "timeout": 60000
    }
  }
}
```

### Permission Errors

Ensure IdlerGear has access to project's `.idlergear/` directory:

```bash
idlergear init
ls -la .idlergear/
```

## See Also

- [[AI Assistant Comparison]] - Compare all assistants
- [[MCP Server]] - Full MCP documentation
- [[Getting Started]] - Initial setup

## External Resources

- [Gemini CLI GitHub](https://github.com/google-gemini/gemini-cli)
- [Gemini CLI Configuration](https://github.com/google-gemini/gemini-cli/blob/main/docs/cli/configuration.md)
- [MCP Servers with Gemini CLI](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md)
