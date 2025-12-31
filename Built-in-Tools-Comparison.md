# Built-in Tools Comparison

This page compares the built-in tools each AI assistant provides and analyzes opportunities for IdlerGear to provide a unified, assistant-independent tool layer.

## Tool Categories Overview

AI coding assistants provide tools in several categories:

| Category | Purpose | Example |
|----------|---------|---------|
| **File Operations** | Read, write, edit files | `read_file`, `write_file` |
| **Shell/Command** | Execute system commands | `run_shell_command` |
| **Web Access** | Fetch URLs, search web | `web_fetch`, `web_search` |
| **Memory/Persistence** | Save/recall across sessions | `save_memory` |
| **Task/Todo** | Track subtasks and todos | `write_todos` |
| **Git/VCS** | Version control operations | `git commit`, `undo` |
| **Code Context** | Repo maps, file context | `map`, `context` |
| **Model Control** | Switch models, modes | `/model`, `/architect` |

## Detailed Tool Comparison

### File System Tools

| Tool | Claude Code | Gemini CLI | Copilot CLI | Codex CLI | Aider | Goose |
|------|-------------|------------|-------------|-----------|-------|-------|
| Read file | Read | read_file | Yes | Yes | /add, /read-only | Yes |
| Write file | Write | write_file | Yes | Yes | Auto | Yes |
| Edit file | Edit | edit | Yes | Yes | Auto | Yes |
| List files | Glob | list_directory | Yes | Yes | /ls | Yes |
| Search files | Grep | search | Yes | Yes | Auto | Yes |
| Delete file | Bash | delete_file | Yes | Yes | Manual | Yes |

**Notes:**
- All assistants have basic file operations
- Claude Code has specialized tools (Read, Write, Edit, Glob, Grep)
- Aider edits files automatically based on conversation
- Goose uses Developer extension for file operations

### Shell/Command Execution

| Tool | Claude Code | Gemini CLI | Copilot CLI | Codex CLI | Aider | Goose |
|------|-------------|------------|-------------|-----------|-------|-------|
| Run command | Bash | run_shell_command | Yes | Yes | /run | Yes |
| Background tasks | Yes | Yes | No | Yes | No | No |
| Sandboxing | No | Yes (Docker) | Yes | Yes (3 modes) | No | No |

**Notes:**
- Codex CLI has the most granular sandbox control (read-only, workspace-write, full-access)
- Gemini CLI supports Docker/Podman sandboxing
- Claude Code runs in user's shell with full access

### Web Access

| Tool | Claude Code | Gemini CLI | Copilot CLI | Codex CLI | Aider | Goose |
|------|-------------|------------|-------------|-----------|-------|-------|
| Fetch URL | WebFetch | web_fetch | Via MCP | web_fetch | /web | Via extension |
| Web search | WebSearch | google_web_search | Via MCP | web_search | No | Via extension |

**Notes:**
- Codex CLI's web search is opt-in via config
- Claude Code has built-in WebFetch and WebSearch
- Aider's /web converts pages to markdown

### Memory/Persistence

| Tool | Claude Code | Gemini CLI | Copilot CLI | Codex CLI | Aider | Goose |
|------|-------------|------------|-------------|-----------|-------|-------|
| Cross-session memory | /memory | save_memory | No | resume | /save | Memory extension |
| Session resume | No | Yes (checkpoints) | No | Yes | No | Chat Recall |
| Preferences | CLAUDE.md | GEMINI.md | Config | AGENTS.md | .aider.conf.yml | .goosehints |

**Notes:**
- Gemini CLI has explicit save_memory tool
- Codex CLI has session resume for continuing work
- Goose has dedicated Memory extension
- Most rely on project instruction files for "memory"

### Task/Todo Management

| Tool | Claude Code | Gemini CLI | Copilot CLI | Codex CLI | Aider | Goose |
|------|-------------|------------|-------------|-----------|-------|-------|
| Todo tracking | No* | write_todos | No | No | No | Todo extension |
| Subtask management | TodoWrite* | write_todos | No | No | No | Yes |

**Notes:**
- Claude Code's TodoWrite is for internal task tracking, not persistent
- Gemini CLI's write_todos is for managing subtasks during complex requests
- Goose has a dedicated Todo extension that persists across sessions
- **This is a major gap that IdlerGear fills**

### Git/Version Control

| Tool | Claude Code | Gemini CLI | Copilot CLI | Codex CLI | Aider | Goose |
|------|-------------|------------|-------------|-----------|-------|-------|
| Git commands | Bash (gh) | run_shell_command | GitHub MCP | Yes | /git, /commit | Developer ext |
| Auto-commit | No | No | No | No | Yes | No |
| Undo changes | No | No | No | No | /undo | No |
| PR creation | Yes (gh) | Manual | GitHub MCP | Yes | No | Via extension |

**Notes:**
- Aider is unique in auto-committing all AI changes
- Claude Code and Copilot have strong GitHub integration
- Aider's /undo is particularly useful for reverting AI mistakes

### Code Context/Analysis

| Tool | Claude Code | Gemini CLI | Copilot CLI | Codex CLI | Aider | Goose |
|------|-------------|------------|-------------|-----------|-------|-------|
| Repo map | No | No | No | No | /map | No |
| Code context | Task tool | Via analysis | Yes | Yes | /context | Developer ext |
| Symbol search | Grep | search | Yes | Yes | Auto | Yes |

**Notes:**
- Aider has unique /map feature showing repo structure
- Claude Code uses Task tool with subagents for exploration
- Most rely on file search rather than semantic understanding

### Model/Mode Control

| Tool | Claude Code | Gemini CLI | Copilot CLI | Codex CLI | Aider | Goose |
|------|-------------|------------|-------------|-----------|-------|-------|
| Switch model | No | Settings | /model | /model | /model | Settings |
| Chat modes | No | No | /agent | No | /architect, /ask | No |
| Cost tracking | /cost | No | No | No | /cost, /tokens | No |

**Notes:**
- Claude Code and Aider have explicit cost tracking
- Copilot CLI's /agent and Aider's /architect enable specialized modes
- Codex CLI supports mid-session model switching

## Unique Features by Assistant

### Claude Code
- Specialized file tools (Read, Write, Edit, Glob, Grep)
- Task tool with subagents for complex exploration
- Hooks for pre/post tool execution
- Slash commands for user-triggered workflows

### Gemini CLI
- Explicit memory tool (save_memory)
- Session checkpointing
- Docker/Podman sandboxing
- 1M token context window

### Copilot CLI
- Custom agent profiles
- Built-in GitHub MCP server
- Delegate to Copilot coding agent
- Skills system (compatible with Claude Code skills)

### Codex CLI
- Three sandbox modes with granular control
- Skills system with built-in creators/installers
- Session resume for continuing work
- OpenTelemetry instrumentation

### Aider
- Automatic git commits for all changes
- /undo to revert AI changes
- Repository map visualization
- Voice-to-code input
- Multi-file editing with auto-detection

### Goose
- Memory extension for preferences
- Todo extension for task tracking
- Computer Controller for automation
- Auto Visualiser for data visualization
- Chat Recall for searching history

## IdlerGear's Opportunity

### What IdlerGear Already Provides

IdlerGear fills the **knowledge management gap** that exists across all assistants:

| IdlerGear Feature | Vs. Built-in Tools |
|-------------------|-------------------|
| **Tasks** | Better than write_todos (persistent, labeled, cross-session) |
| **Notes** | No equivalent in any assistant |
| **Explorations** | No equivalent (tracks investigations) |
| **Vision** | No equivalent (project-level context) |
| **Plans** | No equivalent (roadmap tracking) |
| **References** | No equivalent (documentation links) |

### Potential Universal Tool Layer

Should IdlerGear implement common tools that work across all assistants?

#### Candidate Tools

| Tool Category | Current State | IdlerGear Opportunity |
|---------------|---------------|----------------------|
| **Memory** | Varies by assistant | `idlergear memory save/recall` |
| **Todo** | Limited/none | Already have `idlergear task` |
| **Session** | Varies | `idlergear session save/resume` |
| **Cost** | Some have it | `idlergear usage track` |
| **Web Search** | Varies | Out of scope (not knowledge) |
| **File Ops** | All have it | Out of scope (not knowledge) |

#### Recommended Strategy

**Focus on knowledge management, not general tools.**

1. **Do implement:**
   - Memory/preferences (`idlergear memory`) - cross-session state
   - Session context (`idlergear session`) - save/resume work
   - Usage tracking (`idlergear usage`) - cost and token tracking

2. **Don't implement:**
   - File operations - all assistants have these
   - Shell commands - all assistants have these
   - Web search/fetch - not knowledge management
   - Git operations - well-covered by assistants

3. **Enhance what we have:**
   - Tasks already beat write_todos
   - Notes already fill a gap
   - Vision/Plans/Explorations are unique

### Proposed New Features

Based on this analysis, IdlerGear could add:

| Feature | Purpose | CLI | MCP Tool |
|---------|---------|-----|----------|
| **Memory** | Save user preferences, patterns | `idlergear memory save "prefer TypeScript"` | `memory_save`, `memory_recall` |
| **Session** | Persist and restore context | `idlergear session save`, `idlergear session resume` | `session_save`, `session_list`, `session_resume` |
| **Usage** | Track costs across sessions | `idlergear usage show`, `idlergear usage export` | `usage_log`, `usage_summary` |

### Implementation Considerations

1. **Backend-agnostic**: Like all IdlerGear features, these would work with local or GitHub backends

2. **MCP-first**: All features exposed as MCP tools for universal access

3. **CLI fallback**: Full CLI support for assistants without MCP

4. **Cross-assistant**: Works the same regardless of which assistant calls it

## Summary

All AI assistants provide similar core capabilities (files, shell, web) but differ significantly in:
- Memory and persistence
- Task/todo tracking
- Session management
- Specialized features

IdlerGear's strength is providing a **unified knowledge layer** that works identically across all assistants. Rather than reimplementing common tools, IdlerGear should focus on:

1. **Knowledge persistence** - Tasks, notes, explorations (already done)
2. **Project context** - Vision, plans, references (already done)
3. **User memory** - Preferences and patterns (proposed)
4. **Session continuity** - Save and resume work state (proposed)

This creates a consistent experience regardless of which AI assistant the developer uses.

## See Also

- [[AI Assistant Comparison]] - Feature comparison
- [[MCP Server]] - IdlerGear's MCP tools
- [[Knowledge Types]] - The 6 knowledge types
- [[Architecture]] - How IdlerGear works

## External Resources

- [Gemini CLI Tools](https://geminicli.com/docs/tools/)
- [Aider Commands](https://aider.chat/docs/usage/commands.html)
- [Goose Extensions](https://block.github.io/goose/docs/getting-started/using-extensions/)
- [Codex CLI Features](https://developers.openai.com/codex/cli/features/)
- [Copilot CLI Docs](https://docs.github.com/en/copilot/concepts/agents/about-copilot-cli)
