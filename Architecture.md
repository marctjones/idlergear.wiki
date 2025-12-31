# Architecture

IdlerGear's architecture separates concerns into layers: CLI, Core, and Backends.

## Design Philosophy

### Structured API vs File Conventions

IdlerGear takes a fundamentally different approach than AGENTS.md/instruction files:

| Aspect | AGENTS.md | IdlerGear |
|--------|-----------|-----------|
| **Data access** | Read entire markdown file | Query specific information |
| **Token cost** | ~2000 tokens per read | ~50 tokens per query |
| **Data freshness** | Stale until manual edit | Always current |
| **Write capability** | Manual file edits only | AI stores via API |
| **Structure** | Natural language prose | Consistent schema |
| **Interpretation** | AI parses English | No parsing needed |

**Example efficiency gain:**
```
# AGENTS.md approach - every session:
Load AGENTS.md (2000 tokens)
Parse to find build info
Maybe load additional files
Total: 2000-5000 tokens

# IdlerGear approach:
idlergear config get build
Returns: {"tool": "npm", "command": "npm run build"}
Total: ~50 tokens
```

**40-100x more efficient per query.** Over a development session with 10-20 context refreshes, this compounds significantly.

See [[IdlerGear vs AGENTS.md]] for full comparison.

### AI-Assistant Agnostic

IdlerGear is designed to work identically across all AI coding assistants:

| Assistant | Integration Method | Status |
|-----------|-------------------|--------|
| Claude Code | MCP + CLAUDE.md | ✅ Full |
| Gemini CLI | MCP + GEMINI.md | ✅ Full |
| Copilot CLI | MCP + agents | ✅ Full |
| Codex CLI | MCP + AGENTS.md | ✅ Full |
| Aider | CLI + config | ✅ CLI |
| Goose | MCP + .goosehints | ✅ Full |

**Key principles:**
1. **MCP-first** - Universal tool protocol for AI assistants
2. **CLI fallback** - Same commands work via shell
3. **Knowledge focus** - Provide what assistants lack, not what they have

### What IdlerGear Provides vs. Built-in Tools

All AI assistants have similar capabilities (file ops, shell, web). IdlerGear focuses on gaps:

| Category | Assistant Support | IdlerGear |
|----------|------------------|-----------|
| File operations | All have it | Out of scope |
| Shell execution | All have it | Out of scope |
| Web search/fetch | Most have it | Out of scope |
| **Task tracking** | Limited/varies | ✅ `task` |
| **Notes/capture** | None | ✅ `note` |
| **Project vision** | None | ✅ `vision` |
| **Plans/roadmaps** | None | ✅ `plan` |
| **Explorations** | None | ✅ `explore` |
| **References** | None | ✅ `reference` |
| **Memory/prefs** | Varies | 🔜 `memory` |
| **Session state** | Varies | 🔜 `session` |
| **Usage tracking** | Some have it | 🔜 `usage` |

See [[Built-in Tools Comparison]] for detailed analysis.

## Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Interfaces                           │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────────────┐ │
│  │   CLI   │  │   MCP   │  │  Python │  │  Future: HTTP   │ │
│  │ (typer) │  │ Server  │  │   API   │  │  REST/GraphQL   │ │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────────┬────────┘ │
└───────┼────────────┼────────────┼────────────────┼──────────┘
        │            │            │                │
        └────────────┴─────┬──────┴────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────────┐
│                          ▼                                  │
│                    Core Library                             │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                  Knowledge Types                      │   │
│  │  Task │ Note │ Explore │ Vision │ Plan │ Reference   │   │
│  └──────────────────────────────────────────────────────┘   │
│                          │                                  │
│  ┌──────────────────────────────────────────────────────┐   │
│  │                  Backend Registry                     │   │
│  │              Dispatch to configured backend           │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────┼──────────────────────────────────┘
                           │
┌──────────────────────────┼──────────────────────────────────┐
│                          ▼                                  │
│                      Backends                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │    Local    │  │   GitHub    │  │   Future: Jira,     │  │
│  │ (JSON files)│  │ (gh CLI)    │  │   Linear, Notion    │  │
│  └─────────────┘  └─────────────┘  └─────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

## Directory Structure

```
src/idlergear/
├── __init__.py          # Package init, exports
├── cli.py               # Typer CLI application
├── mcp_server.py        # MCP server (35 tools)
├── core/
│   ├── __init__.py
│   ├── config.py        # Configuration management
│   ├── project.py       # Project operations
│   └── types.py         # Data models (Task, Note, etc.)
├── backends/
│   ├── __init__.py
│   ├── base.py          # Abstract backend interface
│   ├── registry.py      # Backend dispatch
│   ├── local.py         # Local JSON storage
│   └── github.py        # GitHub backend (gh CLI)
└── templates/
    ├── CLAUDE.md        # Template for install
    ├── AGENTS.md        # Template for install
    └── ...
```

## Core Concepts

### Knowledge Types

Six types, each with its own lifecycle:

```python
class Task:
    id: str
    description: str
    status: Literal["open", "closed"]
    priority: Optional[str]
    labels: List[str]
    created_at: datetime
    closed_at: Optional[datetime]

class Note:
    id: str
    content: str
    created_at: datetime

class Exploration:
    id: str
    question: str
    context: str
    status: Literal["open", "closed"]
    findings: List[str]

class Vision:
    content: str
    updated_at: datetime

class Plan:
    id: str
    slug: str
    title: str
    tasks: List[str]  # Task IDs
    status: Literal["active", "completed", "archived"]

class Reference:
    id: str
    title: str
    body: str
    tags: List[str]
```

### Backend Interface

All backends implement the same interface:

```python
class Backend(ABC):
    @abstractmethod
    async def task_create(self, task: Task) -> Task: ...

    @abstractmethod
    async def task_list(self, filters: dict) -> List[Task]: ...

    @abstractmethod
    async def task_get(self, id: str) -> Task: ...

    @abstractmethod
    async def task_update(self, id: str, updates: dict) -> Task: ...

    # ... same pattern for all knowledge types
```

### Backend Registry

Routes operations to configured backends:

```python
class BackendRegistry:
    def __init__(self, config: Config):
        self.backends = {
            "task": self._create_backend(config.backends.task),
            "note": self._create_backend(config.backends.note),
            # ...
        }

    def get_backend(self, knowledge_type: str) -> Backend:
        return self.backends[knowledge_type]
```

## Local Backend

Stores data in `.idlergear/`:

```
.idlergear/
├── config.toml          # Project configuration
├── vision.md            # Vision document
├── tasks/
│   ├── 1.json
│   └── 2.json
├── notes/
│   └── 1.json
├── explorations/
│   └── 1.json
├── plans/
│   └── auth-system.json
└── reference/
    └── api-design.json
```

## GitHub Backend

Uses `gh` CLI for all GitHub operations:

```python
class GitHubBackend(Backend):
    async def task_create(self, task: Task) -> Task:
        result = subprocess.run([
            "gh", "issue", "create",
            "--title", task.description,
            "--label", "task"
        ], capture_output=True)
        # Parse issue number from result
        return task
```

Mapping:
- Tasks → Issues with "task" label
- Notes → Issues with "note" label
- Explorations → Issues with "explore" label
- Vision → VISION.md file
- Plans → GitHub Projects v2
- References → Wiki pages

## MCP Server

Exposes 35 tools via JSON-RPC:

```python
@server.tool()
async def task_create(description: str) -> dict:
    """Create a new task."""
    backend = registry.get_backend("task")
    task = await backend.task_create(Task(description=description))
    return {"id": task.id, "description": task.description}
```

## Configuration Flow

```
1. CLI/MCP receives command
2. Core loads .idlergear/config.toml
3. Registry looks up backend for knowledge type
4. Backend executes operation
5. Result returned through layers
```

## Future Architecture

### Planned Knowledge Types

Based on [[Built-in Tools Comparison]] analysis:

| Type | Purpose | Fills Gap In |
|------|---------|--------------|
| **Memory** | User preferences across sessions | Gemini, Goose have it; others don't |
| **Session** | Save/restore work context | Codex, Gemini have it; others don't |
| **Usage** | Track tokens/costs | Claude Code, Aider have it; others don't |

### Planned Infrastructure

- **Daemon**: Single process for MCP server, file watching, event bus
- **Event Bus**: Pub/sub for multi-agent coordination
- **HTTP API**: REST/GraphQL for non-CLI access
- **Additional Backends**: Jira, Linear, Notion, etc.

### Cross-Assistant Features

- **Slash Commands**: `/ig-*` commands for Claude Code
- **Agent Profiles**: Custom agents for Copilot CLI
- **Multi-assistant install**: `idlergear install --all`

See issues:
- #91: Slash commands design
- #92: Cross-assistant unified tools
