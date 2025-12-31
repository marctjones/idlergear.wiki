# AI Assistant Comparison

This page compares how IdlerGear integrates with different AI coding assistants. The goal is consistent knowledge management across all tools.

## Quick Comparison

| Feature | Claude Code | Gemini CLI | Copilot CLI | Codex CLI | Aider | Goose |
|---------|-------------|------------|-------------|-----------|-------|-------|
| **MCP Support** | Yes | Yes | Yes | Yes | Via MCP servers | Yes |
| **Project Instructions** | CLAUDE.md | GEMINI.md | Custom Instructions | AGENTS.md/CODEX.md | .aider.conf.yml | .goosehints/AGENTS.md |
| **Custom Commands** | .claude/commands/ | - | ~/.copilot/agents/ | - | In-chat /commands | - |
| **Event Hooks** | .claude/hooks.json | - | - | - | --lint-cmd, --test-cmd | - |
| **Rules/Always-on** | .claude/rules/ | - | - | - | Config file | Global hints |
| **Config File** | - | ~/.gemini/settings.json | ~/.copilot/config.json | ~/.codex/config.toml | .aider.conf.yml | ~/.config/goose/config.yaml |
| **Shell Access** | Yes (Bash tool) | Yes | Yes | Yes (sandboxed) | Yes (/run, /test) | Yes |

## Feature Matrix: Integration Points

### MCP (Model Context Protocol) Support

All major AI assistants now support MCP, making it the **universal integration method** for IdlerGear.

| Assistant | MCP Config Location | Server Type | Notes |
|-----------|-------------------|-------------|-------|
| Claude Code | .mcp.json | stdio | Native support, 35 IdlerGear tools |
| Gemini CLI | ~/.gemini/settings.json | stdio, SSE, HTTP | Supports OAuth, tool filtering |
| Copilot CLI | Settings UI or config | stdio | Custom MCP servers via config |
| Codex CLI | ~/.codex/config.toml | stdio, HTTP | `mcp_servers` table |
| Aider | Via external MCP servers | stdio | Requires separate MCP wrapper |
| Goose | ~/.config/goose/config.yaml | stdio | Native MCP extension support |

### Project Instructions

Each assistant has its own way of loading project-specific context:

| Assistant | File Name | Location | Format |
|-----------|-----------|----------|--------|
| Claude Code | CLAUDE.md | Project root | Markdown |
| Gemini CLI | GEMINI.md | Project root (configurable) | Markdown |
| Copilot CLI | Custom Instructions | Per-repo markdown | Markdown |
| Codex CLI | AGENTS.md or CODEX.md | Project root | Markdown |
| Aider | .aider.conf.yml | Home, repo root, or cwd | YAML |
| Goose | .goosehints or AGENTS.md | Project root or ~/.config/goose/ | Plain text/Markdown |

### Custom Commands / Agents

| Assistant | Feature | Location | Description |
|-----------|---------|----------|-------------|
| Claude Code | Slash Commands | .claude/commands/*.md | User-triggered prompts |
| Copilot CLI | Custom Agents | ~/.copilot/agents/ | Specialized versions with tools |
| Aider | In-chat Commands | Built-in | /add, /run, /test, /model, etc. |
| Goose | - | - | No custom commands (uses extensions) |
| Gemini CLI | - | - | No custom commands |
| Codex CLI | - | - | No custom commands |

### Event Hooks / Callbacks

| Assistant | Hook Support | Example |
|-----------|-------------|---------|
| Claude Code | Yes - PostToolUse, UserPromptSubmit | Block TODO comments on Write |
| Aider | Partial - lint/test commands | Run linter after each edit |
| Others | No direct hook support | Use MCP tools instead |

## IdlerGear Integration Strategy

### Universal: MCP Server (All Assistants)

The MCP server provides consistent tool access across all assistants:

```json
{
  "mcpServers": {
    "idlergear": {
      "command": "idlergear-mcp",
      "args": []
    }
  }
}
```

**35 tools available:**
- Tasks: create, list, show, complete, reopen, update, delete
- Notes: create, list, show, promote, delete
- Explorations: create, list, show, update, close, delete
- Vision: show, update, history
- Plans: create, list, show, update, switch, delete
- References: add, list, show, search, delete
- Context: show, summary, config

### Universal: CLI Commands (All Assistants)

All assistants can run shell commands, so IdlerGear CLI works everywhere:

```bash
# Works in any AI assistant
idlergear context           # Get project context
idlergear task create "..." # Create a task
idlergear vision show       # Show project vision
```

### Per-Assistant: Project Instructions

IdlerGear can generate appropriate instruction files for each assistant:

| Assistant | Command | Generated File |
|-----------|---------|----------------|
| Claude Code | `idlergear install` | CLAUDE.md, .claude/rules/, .claude/commands/, .mcp.json |
| Gemini CLI | `idlergear install --gemini` | GEMINI.md, .gemini/settings.json |
| Copilot CLI | `idlergear install --copilot` | Custom instructions, MCP config |
| Codex CLI | `idlergear install --codex` | AGENTS.md, ~/.codex MCP config |
| Aider | `idlergear install --aider` | .aider.conf.yml additions |
| Goose | `idlergear install --goose` | .goosehints, config.yaml MCP |

*Note: Not all install targets are implemented yet. See [[Roadmap]].*

## Common Integration Patterns

### Pattern 1: MCP-First (Recommended)

Use MCP for all data operations, CLI for project instructions:

1. Configure MCP server in assistant's config
2. Add project instructions (CLAUDE.md, GEMINI.md, etc.)
3. Let the assistant call IdlerGear tools directly

**Works with:** All assistants

### Pattern 2: CLI-First

Use shell commands when MCP isn't available or configured:

1. Add project instructions with IdlerGear usage examples
2. Assistant runs `idlergear` commands via shell
3. Parse output to understand results

**Works with:** All assistants (fallback)

### Pattern 3: Hybrid (Claude Code)

Use all available integration methods:

1. MCP for data operations (tools)
2. Slash commands for workflows (/start)
3. Rules for enforcement (mandatory behaviors)
4. Hooks for validation (block TODO comments)

**Works with:** Claude Code only

## Detailed Integration Guides

### Claude Code

See [[Claude Code Integration]] for complete details.

**Key files:**
- `.mcp.json` - MCP server config
- `CLAUDE.md` - Project instructions
- `.claude/rules/idlergear.md` - Always-on rules
- `.claude/commands/start.md` - Session start command
- `.claude/hooks.json` - Event hooks

### Gemini CLI

**Configuration file:** `~/.gemini/settings.json`

```json
{
  "mcpServers": {
    "idlergear": {
      "command": "idlergear-mcp",
      "args": [],
      "timeout": 30000
    }
  },
  "contextFileName": "GEMINI.md"
}
```

**Project instructions:** Create `GEMINI.md` with same content as CLAUDE.md

**Key features:**
- Hierarchical settings (user, project, system)
- Tool filtering with `includeTools`/`excludeTools`
- Environment variable substitution in config
- OAuth support for remote MCP servers

**Unique to Gemini CLI:**
- `autoAccept` for safe operations
- Sandbox mode via Docker/Podman
- Telemetry configuration
- Session checkpointing

### GitHub Copilot CLI

**Configuration file:** `~/.copilot/config.json`

**MCP configuration:** Via UI or config file

**Custom Agents:** Create `~/.copilot/agents/<name>.md`

```markdown
---
name: IdlerGear Agent
description: Use IdlerGear for knowledge management
---

Always start by running `idlergear context` to get project state.
When you find bugs, create tasks with `idlergear task create`.
```

**Tool permissions:**
- `--allow-tool 'idlergear(*)'` - Allow all IdlerGear tools
- `--deny-tool 'idlergear(task_delete)'` - Block specific tools

**Unique to Copilot CLI:**
- Custom agent profiles
- Built-in GitHub MCP server
- Model switching (/model command)
- Skills for specialized tasks

### OpenAI Codex CLI

**Configuration file:** `~/.codex/config.toml`

```toml
[mcp_servers.idlergear]
command = "idlergear-mcp"
args = []

[features]
skills = true  # Enable skill discovery
```

**Project instructions:** Uses AGENTS.md (OpenAI standard) or CODEX.md

**Unique to Codex CLI:**
- Approval policies (untrusted, on-failure, on-request, never)
- Sandbox modes (read-only, workspace-write, danger-full-access)
- Custom model providers
- OpenTelemetry instrumentation
- Feature flags for experimental features

### Aider

**Configuration file:** `.aider.conf.yml`

```yaml
# In .aider.conf.yml
model: claude-3-sonnet

# Run IdlerGear context check after edits
test-cmd: idlergear check --file "$FILE"
auto-test: false

# Lint/test integration
lint-cmd: idlergear check --quiet
auto-lint: true
```

**MCP integration:** Via separate MCP server wrappers like AiderMCP

**Key commands:**
- `/run idlergear context` - Get project context
- `/run idlergear task create "..."` - Create task
- `/test` - Run configured test command

**Unique to Aider:**
- Automatic git commits for all changes
- Built-in /undo for reverting AI changes
- Multiple file editing in single session
- Model switching during session

### Block's Goose

**Configuration file:** `~/.config/goose/config.yaml`

```yaml
extensions:
  idlergear:
    type: mcp
    command: idlergear-mcp
    args: []
```

**Project instructions:** `.goosehints` or `AGENTS.md`

```text
# .goosehints
Use IdlerGear for knowledge management.
Run `idlergear context` at session start.
Create tasks for bugs: `idlergear task create "Bug: ..." --label bug`
```

**Unique to Goose:**
- Built-in extensions (Developer, Memory, Computer Controller)
- Extension auto-discovery
- Malware scanning for external extensions
- Session-specific dynamic extensions
- Context file configurable via `CONTEXT_FILE_NAMES`

## Gaps and Future Work

### Not Yet Supported by IdlerGear

| Feature | Assistants That Support It |
|---------|---------------------------|
| Multiple context files | Gemini CLI, Goose |
| Custom agents/profiles | Copilot CLI |
| Auto-lint/test hooks | Aider |
| Sandbox modes | Codex CLI, Gemini CLI |
| Session checkpointing | Gemini CLI |

### IdlerGear Roadmap

1. **`idlergear install --all`** - Generate configs for all assistants
2. **Multi-context support** - Work with GEMINI.md, AGENTS.md, etc.
3. **Agent profiles** - Pre-built profiles for Copilot CLI
4. **Sandbox compatibility** - Test MCP in sandboxed modes

## See Also

- [[Claude Code Integration]] - Detailed Claude Code setup
- [[MCP Server]] - MCP tool documentation
- [[Getting Started]] - Initial setup
- [[Commands Reference]] - CLI commands

## External Resources

- [Gemini CLI Documentation](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot CLI](https://github.com/github/copilot-cli)
- [OpenAI Codex CLI](https://github.com/openai/codex)
- [Aider Documentation](https://aider.chat/docs/)
- [Block's Goose](https://github.com/block/goose)
- [Model Context Protocol](https://modelcontextprotocol.io/)
