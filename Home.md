# IdlerGear Wiki

**IdlerGear is a knowledge management API that synchronizes AI context management with human project management.**

> **Latest Release: v0.6.0** - File Registry with MCP file access interception and file annotations (93% token savings)

## Quick Navigation

### Core Documentation
- [[Getting Started]]
- [[Knowledge Types]]
- [[Commands Reference]]
- [[MCP Server]]
- [[Architecture]]

### Features (NEW in v0.6.0)
- **[[File Registry]]** - Track file status, prevent AI from using deprecated files ⭐ NEW
- **[[Features Status]]** - What works automatically vs requires setup ⭐ NEW
- [[Knowledge Graph]] - 95-98% token savings for context retrieval
- [[Mem0 Local Setup]] - Run Mem0 locally without cloud API
- [[GitHub Integration]] - GitHub Issues/Projects backend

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

## What is IdlerGear?

AI coding assistants are stateless. Every session starts fresh. IdlerGear provides a **command-based API** that manages knowledge across sessions, machines, and teams.

### Key Features (v0.6.0)

| Feature | Description |
|---------|-------------|
| **File Registry** ⭐ | Track file status (current/deprecated/archived/problematic) - **NEW in v0.6.0** |
| **MCP File Protection** ⭐ | Automatic interception blocks AI from reading deprecated files - **NEW in v0.6.0** |
| **File Annotations** ⭐ | 93% token savings on file discovery - **NEW in v0.6.0** |
| **11 Knowledge Types** | Tasks, Notes, Vision, Plans, References, Session State, Runs, Secrets, Projects, Data Files, File Registry |
| **136 MCP Tools** | 17 categories including Knowledge Graph, File Registry, Project Boards, Git, Filesystem, Process Management |
| **Python-Native** | 100% Python, zero Node.js dependencies |
| **Multi-Backend** | Local (JSON files) and GitHub (Issues/Projects/Wiki) |
| **Token Efficiency** | 95-98% token savings with Knowledge Graph |
| **Multi-Agent Coordination** | Real-time daemon broadcasts file registry changes |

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

## What's New in v0.6.0 🎉

### File Registry with MCP Protection

Track which files are current, deprecated, archived, or problematic:

```bash
# Deprecate old version
idlergear file deprecate old_api.py \
  --successor new_api.py \
  --reason "Refactored to async/await"

# AI assistants automatically blocked from reading old_api.py
# Error: ⚠️ old_api.py is deprecated. Use new_api.py instead.
```

**Benefits:**
- ✅ Prevent AI from using outdated code
- ✅ Automatic MCP file access interception
- ✅ Access logging for audit trails
- ✅ Multi-agent coordination via daemon broadcasts

[**Learn more: File Registry →**](File-Registry)

### File Annotations (93% Token Savings)

Annotate files once, search efficiently forever:

```python
# Annotate file (once)
idlergear_file_annotate(
    path="src/api/auth.py",
    description="REST API authentication endpoints",
    tags=["api", "auth", "jwt"],
    components=["login", "logout"]
)

# Search by annotations (200 tokens)
result = idlergear_file_search(query="authentication")

# vs grep + read 10 files (15,000 tokens)
```

**Token savings: 93%** (200 tokens vs 15,000)

[**Learn more: File Registry →**](File-Registry)

### Multi-Agent Coordination

File registry changes broadcast to all AI agents in real-time:

```bash
# Terminal 1: Start daemon
idlergear daemon start

# Terminal 2: Deprecate file
idlergear file deprecate old.py --successor new.py

# All connected agents receive notification within 1 second
```

## Recent Updates (v0.5.x)

### Knowledge Graph (v0.5.11)
95-98% token savings for context retrieval:
- Traditional: 15,000 tokens (grep + file reads)
- Graph: 200 tokens (structured query)

### Data File Version Detection (v0.5.4)
Automatically detect when code references old data files (CSV, JSON, etc.):

```bash
idlergear watch versions
```

## Links

- [GitHub Repository](https://github.com/marctjones/idlergear)
- [Latest Release (v0.6.0)](https://github.com/marctjones/idlergear/releases/tag/v0.6.0)
- [CHANGELOG](https://github.com/marctjones/idlergear/blob/main/CHANGELOG.md)
- [Roadmap](https://github.com/marctjones/idlergear/blob/main/ROADMAP.md)
- [Issues](https://github.com/marctjones/idlergear/issues)
- [Project Board](https://github.com/users/marctjones/projects/18)
