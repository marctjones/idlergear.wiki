# Getting Started

This guide covers two scenarios: starting a **new project** or adding IdlerGear to an **existing project**.

## Installation

### Quick Install (pipx - Recommended)

```bash
pipx install git+https://github.com/marctjones/idlergear.git
```

This installs `idlergear` and `idlergear-mcp` globally, isolated from your other Python packages.

### Quick Install (pip)

```bash
# User install (no sudo needed)
pip install --user git+https://github.com/marctjones/idlergear.git

# Or system-wide
pip install git+https://github.com/marctjones/idlergear.git
```

### Install Specific Version

```bash
pipx install git+https://github.com/marctjones/idlergear.git@v0.3.0
# or
pip install git+https://github.com/marctjones/idlergear.git@v0.3.0
```

### Development Install

For contributing or modifying IdlerGear:

```bash
git clone https://github.com/marctjones/idlergear.git
cd idlergear
pip install -e ".[dev]"
```

### Verify Installation

```bash
idlergear --version
# Should output: idlergear 0.3.0
```

---

## Option 1: Create a New Project (Recommended)

Use `idlergear new` to create a project with everything pre-configured:

```bash
idlergear new my-project --template python --vision "Build a CLI tool for data processing"
cd my-project
```

This creates:
- `.idlergear/` - Knowledge management directory (tasks, notes, vision, etc.)
- `.claude/` - Claude Code configuration with `/context` slash command
- `CLAUDE.md` - Project instructions for Claude
- `AGENTS.md` - Instructions for other AI assistants
- `.mcp.json` - MCP server configuration
- Python project structure (if using `--template python`)
- Git repository with initial commit

### Start Working with Claude Code

1. Open the project in Claude Code
2. Type `/context` to get project context and start working

The `/context` command shows your project vision, open tasks, and recent notes.

---

## Option 2: Add to Existing Project

For existing projects, use `init` then `install`:

```bash
cd my-existing-project
idlergear init                    # Creates .idlergear/
idlergear install                 # Adds CLAUDE.md, AGENTS.md, .mcp.json
```

### Set Your Vision

```bash
idlergear vision edit
```

This opens your editor to write the project vision.

---

## Basic Usage

### Start a Session (Claude Code)

Type `/context` at the start of any Claude Code session. This runs `idlergear context` and summarizes:
- Project vision
- Open tasks by priority
- Recent notes

### Manage Tasks

```bash
idlergear task create "Implement feature X"
idlergear task create "Fix login bug" --label bug
idlergear task list
idlergear task close 1
```

### Capture Notes

```bash
idlergear note create "Found that API requires auth header"
idlergear note create "Should we use Redis for caching?" --tag idea
idlergear note create "Investigating slow queries" --tag explore
idlergear note list
idlergear note promote 1 --to task
```

### View Context

```bash
idlergear context              # Full context for AI
idlergear vision show          # Project vision only
idlergear search "auth"        # Search across all knowledge
```

---

## Configuration

Configure backends in `.idlergear/config.toml`:

```toml
[project]
name = "my-project"

[github]
repo = "owner/repo"     # Enable GitHub backend
# token = ""            # Or use GITHUB_TOKEN env var
```

---

## Example Workflow

```bash
# Morning: Start work
/context                                        # In Claude Code

# Working: Capture discoveries
idlergear note create "Parser doesn't handle empty arrays"
idlergear task create "Add empty array handling" --label bug

# Research: Track explorations
idlergear note create "Comparing JSON vs YAML parsers" --tag explore

# Done: Close completed work
idlergear task close 42
```

---

## Next Steps

- [[Knowledge Types]] - Learn about all 6 knowledge types
- [[Commands Reference]] - Full command documentation
- [[Slash Commands]] - Claude Code slash commands (`/context`)
- [[MCP Server]] - MCP tools for AI integration
- [[GitHub Integration]] - Sync with GitHub Issues
