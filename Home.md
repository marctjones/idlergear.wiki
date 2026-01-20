# IdlerGear Wiki

**IdlerGear is a knowledge management API that synchronizes AI context management with human project management.**

## Quick Navigation

### Core Documentation
- [[Getting Started]]
- [[Knowledge Types]]
- [[Commands Reference]]
- [[MCP Server]]
- [[Architecture]]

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

### Key Features (v0.5.4)

| Feature | Description |
|---------|-------------|
| **11 Knowledge Types** | Tasks, Notes, Vision, Plans, References, Session State, Runs, Secrets, Projects, Data Files, File Registry |
| **136 MCP Tools** | 17 categories including Knowledge Graph, File Registry, Project Boards, Git, Filesystem, Process Management |
| **Python-Native** | 100% Python, zero Node.js dependencies |
| **Multi-Backend** | Local (JSON files) and GitHub (Issues/Projects/Wiki) |
| **Token Efficiency** | 95-98% token savings with Knowledge Graph |
| **File Tracking** | File Registry prevents using deprecated code |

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
# Recommended: pipx for isolated environment
pipx install idlergear

# Or use pip
pip install idlergear

# Or install from source
git clone https://github.com/marctjones/idlergear.git
cd idlergear
pip install -e .
```

## Quick Start

```bash
cd my-project
idlergear init
idlergear install  # Adds CLAUDE.md, AGENTS.md, .mcp.json

# Start using it
idlergear vision show
idlergear task create "Implement feature X"
idlergear context --mode minimal  # Project context for AI (97% token savings!)

# Session management
idlergear session-start  # Load context + previous state
```

## Recent Updates (v0.5.4)

### File Registry System
Track file status (current/deprecated/archived/problematic) to prevent AI from using outdated code:

```python
# Mark old version as deprecated
idlergear_file_deprecate(path="api.py", successor="api_v2.py")

# Check before using a file
status = idlergear_file_status(path="api.py")
```

### Data File Version Detection
Automatically detect when code references old data files (CSV, JSON, etc.):

```bash
idlergear watch versions
```

### Knowledge Graph
95-98% token savings for context retrieval:
- Traditional: 15,000 tokens (grep + file reads)
- Graph: 200 tokens (structured query)

## Links

- [GitHub Repository](https://github.com/marctjones/idlergear)
- [Latest Release (v0.5.4)](https://github.com/marctjones/idlergear/releases/tag/v0.5.4)
- [Roadmap](https://github.com/marctjones/idlergear/blob/main/ROADMAP.md)
- [Issues](https://github.com/marctjones/idlergear/issues)
- [Project Board](https://github.com/users/marctjones/projects/18)
