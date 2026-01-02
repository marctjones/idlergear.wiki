# IdlerGear Wiki

**IdlerGear is a knowledge management API that synchronizes AI context management with human project management.**

## Quick Navigation

### Getting Started
- [[Getting Started]] - Installation and quick start
- [[Tutorial]] - **Step-by-step guide** building a real project
- [[Knowledge Types]] - The 6 types of knowledge IdlerGear manages

### Reference
- [[Commands Reference]] - Full CLI command documentation
- [[MCP Server]] - MCP tools for AI integration
- [[GitHub Integration]] - Team collaboration with GitHub

### Architecture & Design
- [[Architecture]] - System design and internals
- [[IdlerGear vs AGENTS.md]] - Why structured API beats file conventions
- [[Roadmap]] - Planned features and design gap analysis
- [[Issue Priority Matrix]] - Ranked issues by priority, dependency, difficulty

### AI Assistant Integrations
- [[AI Assistant Comparison]] - Feature comparison across all assistants
- [[Built-in Tools Comparison]] - What tools each assistant provides
- [[Claude Code Integration]] - Full integration guide
- [[Slash Commands]] - `/ig-*` command reference for Claude Code
- [[Gemini CLI Integration]] - Google Gemini CLI setup
- [[Copilot CLI Integration]] - GitHub Copilot CLI setup
- [[Codex CLI Integration]] - OpenAI Codex CLI setup
- [[Aider Integration]] - Aider pair programming setup
- [[Goose Integration]] - Block's Goose setup

### Backend Integrations
- [[GitHub Integration]]

## What is IdlerGear?

AI coding assistants are stateless. Every session starts fresh. IdlerGear provides a **command-based API** that manages knowledge across sessions, machines, and teams.

### Key Features (v0.2.0)

| Feature | Description |
|---------|-------------|
| **6 Knowledge Types** | Tasks, Notes, Vision, Plans, References, Runs |
| **2 Backends** | Local (JSON files) and GitHub (Issues/Projects/Wiki) |
| **MCP Server** | 30+ tools for AI assistant integration |
| **CLI** | Full command-line interface |

### Why Not Just AGENTS.md?

AGENTS.md defines **file conventions**: "look for vision in docs/VISION.md"

IdlerGear provides a **command-based API**:
```bash
idlergear vision show    # Returns vision, wherever it's stored
```

The difference:
- **Backend-agnostic** - Same command whether data is local, GitHub, or Jira
- **Configurable** - Project decides where data lives, command stays the same
- **Deterministic** - No AI interpretation needed, just run the command

## Installation

```bash
git clone https://github.com/marctjones/idlergear.git
cd idlergear
pip install -e .
```

## Quick Start

### New Project

```bash
idlergear new my-project --template python --vision "Build a data processing tool"
cd my-project
# Open in Claude Code, type /context to start
```

### Existing Project

```bash
cd my-project
idlergear init
idlergear install  # Adds CLAUDE.md, AGENTS.md, .mcp.json, .claude/commands/
```

### Daily Usage

```bash
# In Claude Code: type /context to start any session

# CLI commands
idlergear context              # Full project context
idlergear task create "..."    # Create tasks
idlergear note create "..."    # Capture discoveries
idlergear search "query"       # Search all knowledge
```

## Links

- [GitHub Repository](https://github.com/marctjones/idlergear)
- [Releases](https://github.com/marctjones/idlergear/releases)
- [Issues](https://github.com/marctjones/idlergear/issues)
