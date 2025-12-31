# Codex CLI Integration

This page describes how to integrate IdlerGear with OpenAI's Codex CLI.

## Overview

[Codex CLI](https://github.com/openai/codex) is OpenAI's coding agent that runs locally in your terminal. Built in Rust for speed, it supports MCP servers, sandboxed execution, and configurable approval policies.

## Quick Start

### 1. Configure MCP Server

Add IdlerGear to `~/.codex/config.toml`:

```toml
[mcp_servers.idlergear]
command = "idlergear-mcp"
args = []
```

### 2. Create Project Instructions

Codex uses `AGENTS.md` (OpenAI standard) for project instructions:

```markdown
# AGENTS.md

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

### Before Committing
Ensure all bugs are tracked as tasks, not TODO comments.
```

### 3. Verify Installation

```bash
codex
> Show me the IdlerGear tools available
```

## Configuration

### Config File Location

`~/.codex/config.toml` (or `$CODEX_HOME/config.toml`)

### Full MCP Configuration

```toml
[mcp_servers.idlergear]
command = "idlergear-mcp"
args = []

[mcp_servers.idlergear.env]
IDLERGEAR_BACKEND = "github"

# Optional: Custom HTTP headers
[mcp_servers.idlergear.http_headers]
X-Custom-Header = "value"
```

### Approval Policies

Control how Codex handles tool execution:

```toml
# Prompt before untrusted commands
approval_policy = "untrusted"

# Or: escalate on failure
# approval_policy = "on-failure"

# Or: model-initiated escalation
# approval_policy = "on-request"

# Or: auto-retry without prompts (dangerous)
# approval_policy = "never"
```

### Sandbox Modes

Configure sandboxing for security:

```toml
# Read-only filesystem (default)
sandbox_mode = "read-only"

# Or: Writable cwd and temp
# sandbox_mode = "workspace-write"

# Or: Full access (dangerous)
# sandbox_mode = "danger-full-access"
```

For workspace-write mode:

```toml
[sandbox_workspace_write]
writable_roots = ["/path/to/project"]
network_access = false
exclude_tmpdir_env_var = false
exclude_slash_tmp = false
```

### Model Configuration

```toml
model = "gpt-5.1-codex-max"
model_provider = "openai"
model_context_window = 128000
model_reasoning_effort = "medium"  # minimal, low, medium, high, xhigh
model_reasoning_summary = "auto"   # auto, concise, detailed, none
```

### Feature Flags

Enable experimental features:

```toml
[features]
skills = true           # Enable skill discovery
web_search_request = true  # Allow web searches
view_image_tool = true  # Image viewing capability
```

## Features

### Unique to Codex CLI

| Feature | Description | IdlerGear Use |
|---------|-------------|---------------|
| **Sandbox Modes** | Filesystem access control | Protect .idlergear/ |
| **Approval Policies** | Granular execution control | Approve task deletions |
| **OpenTelemetry** | Built-in observability | See issue #86 |
| **Custom Providers** | Use any LLM backend | Works with any model |
| **Feature Flags** | Enable experimental features | Skills for IdlerGear |

### Sandbox with IdlerGear

In sandboxed mode, ensure IdlerGear can access its data:

```toml
sandbox_mode = "workspace-write"

[sandbox_workspace_write]
writable_roots = [
  "/home/user/myproject/.idlergear"
]
```

### Skills Integration

If skills are enabled, Codex can discover IdlerGear capabilities:

```toml
[features]
skills = true
```

### OpenTelemetry

Codex has built-in telemetry support that could integrate with IdlerGear's future telemetry (issue #86):

```toml
[otel]
# Configure OpenTelemetry exporters
```

## Example Workflow

```bash
$ codex

You: What's my project status?
Codex: [Calls context_show via MCP]
       Project: IdlerGear
       Open tasks: 10
       Current plan: v0.3.0

You: I found a race condition in the backend
Codex: [Calls task_create via MCP]
       Created task #88: "Bug: race condition in backend"

You: Mark task 85 as complete
Codex: [Calls task_complete via MCP]
       Task #85 marked as completed
```

## Integration Patterns

### Pattern 1: Sandboxed Mode

Run with restricted access for safety:

```toml
sandbox_mode = "workspace-write"
approval_policy = "untrusted"

[mcp_servers.idlergear]
command = "idlergear-mcp"
```

### Pattern 2: Full Trust

For development environments:

```toml
sandbox_mode = "danger-full-access"
approval_policy = "never"

[mcp_servers.idlergear]
command = "idlergear-mcp"
```

### Pattern 3: Read-Only

For code review and exploration:

```toml
sandbox_mode = "read-only"

[mcp_servers.idlergear]
command = "idlergear-mcp"
# Only read tools will work
```

## Limitations

### No Custom Commands

Codex doesn't support custom slash commands. Use:
1. CLI commands before starting Codex
2. Ask Codex to run IdlerGear commands via shell
3. Create AGENTS.md with workflow instructions

### No Event Hooks

No pre/post execution hooks. Alternatives:
1. Git hooks for validation
2. AGENTS.md instructions for behavior
3. Approval policy for sensitive operations

### Sandbox Restrictions

In sandboxed mode, MCP servers need explicit permissions:
1. Add .idlergear/ to writable_roots
2. Enable network_access if using GitHub backend

## Troubleshooting

### MCP Server Not Starting

1. Check config syntax:
   ```bash
   cat ~/.codex/config.toml
   ```

2. Verify IdlerGear installation:
   ```bash
   which idlergear-mcp
   ```

3. Test MCP server:
   ```bash
   echo '{"jsonrpc":"2.0","method":"tools/list","id":1}' | idlergear-mcp
   ```

### Sandbox Permission Errors

Add project to writable roots:

```toml
[sandbox_workspace_write]
writable_roots = ["/path/to/project"]
```

### Approval Prompts

Reduce prompts for trusted operations:

```toml
approval_policy = "on-failure"
```

Or trust specific MCP servers in their config.

## See Also

- [[AI Assistant Comparison]] - Compare all assistants
- [[MCP Server]] - Full MCP documentation
- [[Getting Started]] - Initial setup

## External Resources

- [Codex CLI GitHub](https://github.com/openai/codex)
- [Codex CLI Features](https://developers.openai.com/codex/cli/features/)
- [Codex Configuration](https://github.com/openai/codex/blob/main/docs/config.md)
- [Command Line Reference](https://developers.openai.com/codex/cli/reference/)
