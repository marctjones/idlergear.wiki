# MCP Server

IdlerGear provides an MCP (Model Context Protocol) server for direct integration with Claude Code and other MCP-compatible AI assistants.

## Overview

The MCP server exposes IdlerGear's functionality as **136 tools** across **17 categories** that AI assistants can call directly, without going through the CLI.

**All tools are 100% Python with zero Node.js dependencies.**

## Installation

The MCP server is included with IdlerGear. To configure it for Claude Code:

```bash
idlergear install
```

This creates `.mcp.json`:

```json
{
  "mcpServers": {
    "idlergear": {
      "command": "idlergear-mcp"
    }
  }
}
```

## Tool Categories (136 total)

### Session Management (4 tools) ⚡ **Start here!**

| Tool | Description |
|------|-------------|
| `idlergear_session_start` | Load context + previous state + recommendations |
| `idlergear_session_save` | Save current work state |
| `idlergear_session_end` | End session with smart suggestions |
| `idlergear_session_status` | View current session state |

**Benefits**: Perfect continuity, ~570 tokens (vs 17K!), eliminates "where did we leave off?" questions

### Knowledge Graph (6 tools) ⭐ NEW!

| Tool | Description |
|------|-------------|
| `idlergear_graph_query_task` | Get task context: related files, commits, symbols |
| `idlergear_graph_query_file` | Get file context: tasks, imports, symbols, changes |
| `idlergear_graph_query_symbols` | Search code symbols by name pattern |
| `idlergear_graph_populate_git` | Index git history into graph |
| `idlergear_graph_populate_code` | Index code symbols (Python AST) |
| `idlergear_graph_schema_info` | Get schema and statistics |

**Token Savings**: 95-98% reduction for context queries!

### Project Boards (9 tools) ⭐ NEW!

| Tool | Description |
|------|-------------|
| `idlergear_project_create` | Create Kanban board |
| `idlergear_project_list` | List all project boards |
| `idlergear_project_show` | Show project with columns and tasks |
| `idlergear_project_delete` | Delete project board |
| `idlergear_project_add_task` | Add task to board |
| `idlergear_project_remove_task` | Remove task from board |
| `idlergear_project_move_task` | Move task to different column |
| `idlergear_project_sync` | Sync to GitHub Projects v2 |
| `idlergear_project_link` | Link to existing GitHub Project |

### File Registry (4 tools) ⭐ NEW!

| Tool | Description |
|------|-------------|
| `idlergear_file_register` | Register file with explicit status |
| `idlergear_file_deprecate` | Mark file as deprecated with successor |
| `idlergear_file_status` | Get status and metadata for a file |
| `idlergear_file_list` | List all registered files by status |

**File Statuses**: current, deprecated, archived, problematic

### Filesystem Operations (11 tools)

| Tool | Description |
|------|-------------|
| `idlergear_fs_read_file` | Read file contents |
| `idlergear_fs_read_multiple` | Batch read multiple files |
| `idlergear_fs_write_file` | Write file contents |
| `idlergear_fs_create_directory` | Create directories |
| `idlergear_fs_list_directory` | List directory contents |
| `idlergear_fs_directory_tree` | Recursive tree structure (gitignore-aware) |
| `idlergear_fs_move_file` | Move/rename files |
| `idlergear_fs_search_files` | Pattern search (respects .gitignore) |
| `idlergear_fs_file_info` | File metadata (size, modified, permissions) |
| `idlergear_fs_file_checksum` | Calculate checksums (MD5, SHA1, SHA256) |
| `idlergear_fs_allowed_directories` | View security boundaries |

### Git + Task Integration (18 tools)

| Tool | Description |
|------|-------------|
| `idlergear_git_status` | Structured status (branch, staged, modified, untracked) |
| `idlergear_git_diff` | Configurable diffs (staged/unstaged, context lines) |
| `idlergear_git_log` | Commit history with filtering |
| `idlergear_git_add` | Stage files or all changes |
| `idlergear_git_commit` | Create commits |
| `idlergear_git_commit_task` | **Auto-link commits to tasks** |
| `idlergear_git_status_for_task` | Filter status by task files |
| `idlergear_git_task_commits` | Find all commits mentioning a task |
| `idlergear_git_sync_tasks` | Update task status from commit messages |
| `idlergear_git_reset` | Unstage files or hard reset |
| `idlergear_git_show` | Show commit details with diff |
| `idlergear_git_branch_list` | List branches |
| `idlergear_git_branch_create` | Create branches |
| `idlergear_git_branch_checkout` | Switch branches |
| `idlergear_git_branch_delete` | Delete branches |
| Plus 3 more git tools |

### Process Management (11 tools)

| Tool | Description |
|------|-------------|
| `idlergear_pm_list` | List running processes |
| `idlergear_pm_get` | Get specific process info |
| `idlergear_pm_kill` | Kill a process |
| `idlergear_pm_run_start` | Start IdlerGear run |
| `idlergear_pm_run_list` | List IdlerGear runs |
| `idlergear_pm_run_status` | Get run status |
| `idlergear_pm_run_logs` | Get run logs |
| `idlergear_pm_run_stop` | Stop a run |
| `idlergear_pm_system_info` | CPU, memory, disk usage |
| `idlergear_pm_cpu_percent` | Current CPU usage |
| `idlergear_pm_memory_info` | Memory usage breakdown |

### Environment Detection (5 tools)

| Tool | Description |
|------|-------------|
| `idlergear_env_info` | Consolidated environment snapshot |
| `idlergear_env_which` | Enhanced `which` showing ALL PATH matches |
| `idlergear_env_detect` | Project type detection |
| `idlergear_env_find_venv` | Find virtual environments |
| `idlergear_env_active` | Show currently active environments |

**Auto-Activates**: Python venv/poetry, Rust toolchains, .NET SDKs!

### OpenTelemetry Logs (3 tools)

| Tool | Description |
|------|-------------|
| `idlergear_otel_query_logs` | Query logs with filters |
| `idlergear_otel_stats` | Statistics breakdown by severity/service |
| `idlergear_otel_recent_errors` | Quick error checking |

**Auto Error Capture**: ERROR logs → notes, FATAL logs → tasks!

### Test Framework (11 tools)

| Tool | Description |
|------|-------------|
| `idlergear_test_detect` | Detect test framework in project |
| `idlergear_test_run` | Run tests and parse results |
| `idlergear_test_status` | Show last test run results |
| `idlergear_test_coverage` | Check if file has tests |
| `idlergear_test_uncovered` | Find files without tests |
| `idlergear_test_changed` | Tests for changed files |
| Plus 5 more test tools |

### Knowledge Management Tools (40+ tools)

**Task Management (12 tools)**:
- Create, list, show, update, complete, reopen, delete tasks
- Link tasks to commits, projects, and files
- Priority and label management

**Note Management (7 tools)**:
- Create, list, show, update, delete notes
- Promote notes to tasks
- Tag and search notes

**Vision & Plans (9 tools)**:
- Show, update, and track project vision
- Create, manage, and switch between plans
- Plan completion tracking

**References (6 tools)**:
- Add, list, show, search, and delete references
- Link documentation to tasks and code

**Context & Search (6 tools)**:
- Get project context (multiple verbosity modes)
- Search across all knowledge types
- Configuration management

### Health & Configuration (3 tools)

| Tool | Description |
|------|-------------|
| `idlergear_doctor` | Health check and auto-fix |
| `idlergear_config_get` | Get configuration value |
| `idlergear_config_set` | Set configuration value |

## Example Usage

When Claude Code has the MCP server configured, it can use tools directly:

```
Claude: I'll create a task to track this bug.
[Calls idlergear_task_create with title="Fix null pointer in parser"]

Claude: Let me check the project vision before making changes.
[Calls idlergear_vision_show]

Claude: I'll deprecate this old file.
[Calls idlergear_file_deprecate with path="api_old.py", successor="api.py"]

Claude: What files are related to this task?
[Calls idlergear_graph_query_task with task_id=42]
```

## Running the Server

The MCP server runs automatically when Claude Code starts a session. You can also run it manually for testing:

```bash
idlergear-mcp
```

The server communicates via JSON-RPC 2.0 over stdin/stdout.

## Protocol

The server implements MCP (Model Context Protocol):

- **Transport**: stdin/stdout
- **Encoding**: JSON-RPC 2.0
- **Capabilities**: tools

### Initialization

```json
{"jsonrpc": "2.0", "method": "initialize", "params": {...}, "id": 1}
```

### Tool Listing

```json
{"jsonrpc": "2.0", "method": "tools/list", "id": 2}
```

### Tool Invocation

```json
{
  "jsonrpc": "2.0",
  "method": "tools/call",
  "params": {
    "name": "idlergear_task_create",
    "arguments": {"title": "Fix bug"}
  },
  "id": 3
}
```

## Key Features

### Token Efficiency
- **Knowledge Graph**: 95-98% token savings (15K → 200 tokens)
- **Session Management**: ~570 tokens vs 17K for full context
- **Batch Operations**: Read multiple files in one call

### Auto-Activation
The MCP server automatically detects and activates project environments:
- **Python**: venv, poetry, pipenv
- **Rust**: rust-toolchain.toml
- **.NET**: global.json

No more AI assistants installing packages globally!

### Unique Capabilities
- **First MCP server** with automatic commit-task linking
- **100% Python** - No Node.js dependencies
- **File Registry** - Prevents using deprecated code
- **Knowledge Graph** - Token-efficient context retrieval

## Troubleshooting

### Server not starting

Check that IdlerGear is installed:
```bash
which idlergear-mcp
idlergear --version
```

### Tools not appearing

Verify `.mcp.json` exists and Claude Code has restarted:
```bash
cat .mcp.json
```

### Permission errors

The MCP server needs access to the project's `.idlergear/` directory. Ensure it exists:
```bash
idlergear init
```

## Documentation

For detailed documentation on all 136 tools, see:
- [Complete MCP Tools Reference](https://github.com/marctjones/idlergear/blob/main/src/idlergear/skills/idlergear/references/mcp-tools.md)
- [File Registry Guide](https://github.com/marctjones/idlergear/blob/main/docs/guides/file-registry.md)
- [Knowledge Graph Guide](https://github.com/marctjones/idlergear/blob/main/docs/guides/knowledge-graph.md)
