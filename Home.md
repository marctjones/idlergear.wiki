# IdlerGear Wiki

**IdlerGear is a knowledge management API that synchronizes AI context management with human project management.**

> **Latest Release: v0.8.0** - Session Management Advanced with branching, knowledge harvesting, and container support

## Quick Navigation

### Core Documentation
- [[Getting Started]]
- [[Knowledge Types]]
- [[Commands Reference]]
- [[MCP Server]]
- [[Architecture]]

### Features (NEW in v0.8.0)
- **[[Session Branching]]** - Git-like branching for experimental work ⭐ NEW
- **[[Knowledge Harvesting]]** - Extract insights from completed sessions ⭐ NEW
- **[[Container Support]]** - Isolated execution with Podman/Docker ⭐ NEW
- **[[File Registry]]** - Track file status, prevent AI from using deprecated files
- **[[Features Status]]** - What works automatically vs requires setup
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

### Key Features (v0.8.0)

| Feature | Description |
|---------|-------------|
| **Session Branching** ⭐ | Git-like branching for experimental work - **NEW in v0.8.0** |
| **Knowledge Harvesting** ⭐ | Extract insights and patterns from completed sessions - **NEW in v0.8.0** |
| **Container Support** ⭐ | Run processes in isolated Podman/Docker containers - **NEW in v0.8.0** |
| **File Registry** | Track file status (current/deprecated/archived/problematic) |
| **MCP File Protection** | Automatic interception blocks AI from reading deprecated files |
| **File Annotations** | 93% token savings on file discovery |
| **11 Knowledge Types** | Tasks, Notes, Vision, Plans, References, Session State, Runs, Secrets, Projects, Data Files, File Registry |
| **146 MCP Tools** | 18 categories including Session Management, Knowledge Graph, File Registry, Project Boards, Container Management |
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

## What's New in v0.8.0 🎉

### Session Branching

Try different approaches without losing your main work:

```bash
# Create experimental branch
idlergear session branch experiment-oauth --purpose "Try OAuth2"

# Work on experiment
# ...

# Merge if successful
idlergear session merge experiment-oauth main

# Or abandon if failed
idlergear session abandon experiment-oauth --reason "Too complex"
```

**Use cases:**
- ✅ Try multiple implementation approaches
- ✅ Risky refactoring without losing stable code
- ✅ Learning experiments with documentation
- ✅ Compare solutions before committing

[**Learn more: Session Branching →**](Session-Branching)

### Knowledge Harvesting

Extract insights from completed sessions:

```bash
# Harvest single session
idlergear session harvest s042

# Identify patterns over time
idlergear session harvest --days 30 --patterns

# Save insights as notes
idlergear session harvest s042 --save-note
```

**What gets harvested:**
- ✅ Tasks completed
- ✅ Focus areas (directories with most activity)
- ✅ Tool usage patterns
- ✅ Success/failure indicators
- ✅ Session duration and efficiency

[**Learn more: Knowledge Harvesting →**](Knowledge-Harvesting)

### Container Support

Run processes in isolated containers:

```bash
# Run tests in clean environment
idlergear run start "pytest" \
  --container \
  --image python:3.11 \
  --memory 1G

# Multi-version testing
idlergear run start "pytest" --container --image python:3.12
```

**Benefits:**
- ✅ Reproducible environments
- ✅ Resource limits (memory, CPU)
- ✅ Environment isolation
- ✅ Podman (rootless) or Docker support

[**Learn more: Container Support →**](Container-Support)

## Previous Releases

### v0.7.0 - GitHub Integration ✅
- GitHub Projects v2 sync with custom fields
- Bidirectional updates (GitHub ↔ IdlerGear)
- Automatic task movement between columns

### v0.6.0 - File Registry Complete ✅
- File status tracking (current/deprecated/archived)
- Automatic MCP file access interception
- File annotations (93% token savings)

### v0.5.11 - Knowledge Graph ✅
- 95-98% token savings for context retrieval
- Traditional: 15,000 tokens → Graph: 200 tokens

## Links

- [GitHub Repository](https://github.com/marctjones/idlergear)
- [Latest Release (v0.8.0)](https://github.com/marctjones/idlergear/releases)
- [CHANGELOG](https://github.com/marctjones/idlergear/blob/main/CHANGELOG.md)
- [Roadmap](https://github.com/marctjones/idlergear/blob/main/ROADMAP.md)
- [Issues](https://github.com/marctjones/idlergear/issues)
- [Project Board](https://github.com/users/marctjones/projects/18)
