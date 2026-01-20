# Knowledge Types

IdlerGear manages **11 knowledge types** that capture different aspects of project work.

## Core Knowledge (v0.5.4)

### 1. Tasks
Things that need to be done. Have a lifecycle (open → closed). Can be prioritized, labeled, and linked to commits.

```bash
idlergear task create "Fix parser bug"
idlergear task list
idlergear task show 1
idlergear task close 1
```

**Storage:** `.idlergear/tasks/`
**GitHub Backend:** Issues with "task" label
**MCP Tools:** 12 tools (create, list, show, update, complete, reopen, delete, link, etc.)

### 2. Notes
Quick capture - the post-it note. Unstructured, temporary. May become tasks or references later.

```bash
idlergear note create "Parser quirk with compound words"
idlergear note list
idlergear note promote 1 --to task
```

**Storage:** `.idlergear/notes/`
**GitHub Backend:** Issues with "note" label
**MCP Tools:** 7 tools (create, list, show, update, delete, promote, tag)

### 3. Vision
The "why" - purpose, mission, long-term direction. Protected, rarely changes. Guides decisions across the project.

```bash
idlergear vision show
idlergear vision edit
```

**Storage:** `.idlergear/vision.md`
**GitHub Backend:** VISION.md file in repository
**MCP Tools:** 3 tools (show, update, history)

### 4. Plans
How to achieve a specific goal. Groups related tasks, defines sequence. More tactical than vision, more structured than notes.

```bash
idlergear plan create "auth-system" --title "Authentication System"
idlergear plan list
idlergear plan show auth-system
idlergear plan switch auth-system
```

**Storage:** `.idlergear/plans/`
**GitHub Backend:** GitHub Projects v2
**MCP Tools:** 9 tools (create, list, show, update, switch, delete, complete, etc.)

### 5. References
Explanations of how things work - design decisions, technical docs, world knowledge. Persists long-term.

```bash
idlergear reference add "GGUF-Format" --body "..."
idlergear reference list
idlergear reference search "quantization"
```

**Storage:** `.idlergear/reference/`
**GitHub Backend:** GitHub Wiki pages
**MCP Tools:** 6 tools (add, list, show, search, update, delete)

### 6. Session State ⭐ NEW!
AI session state - perfect continuity across sessions. Tracks current task, working files, and previous state.

```bash
idlergear session-start  # Load context + previous state
idlergear session-save   # Save current work state
idlergear session-end    # End with suggestions
```

**Storage:** `.idlergear/sessions/`
**MCP Tools:** 4 tools (start, save, end, status)
**Benefits:** ~570 tokens vs 17K for full context!

### 7. Runs (Background Processes) ⭐ NEW!
Background process tracking with logs. Keep long-running commands managed and visible to AI assistants.

```bash
idlergear run start "pytest --cov" --name tests
idlergear run list
idlergear run logs tests
idlergear run stop tests
```

**Storage:** `.idlergear/runs/`
**MCP Tools:** 11 tools (start, list, status, logs, stop, system info, etc.)

### 8. Secrets ⭐ NEW!
Secure encrypted local storage for sensitive data (API keys, tokens, passwords). CLI-only for security.

```bash
idlergear secrets init
idlergear secrets set GITHUB_TOKEN
idlergear secrets get GITHUB_TOKEN
idlergear secrets env pytest  # Run with secrets as env vars
```

**Storage:** `.idlergear/secrets.enc` (encrypted)
**MCP Tools:** NONE (intentionally CLI-only for security)

### 9. Projects (Kanban Boards) ⭐ NEW!
Kanban boards with GitHub Projects v2 sync. Auto-add tasks to boards, move between columns.

```bash
idlergear project create "Sprint Backlog"
idlergear project add-task 42 sprint-backlog
idlergear project move-task 42 sprint-backlog in-progress
idlergear project sync sprint-backlog  # Sync to GitHub
```

**Storage:** `.idlergear/projects/`
**GitHub Backend:** GitHub Projects v2 (bidirectional sync)
**MCP Tools:** 9 tools (create, list, show, add-task, move-task, sync, link, etc.)

### 10. Data Files (Version Tracking) ⭐ NEW!
Track data file versions to detect when code references old CSV/JSON files after AI creates improved versions.

```bash
idlergear watch versions  # Detect stale data file references
```

**Detection:** Automatic via watch system
**Patterns:** `_old`, `_v2`, `_backup`, `.bak`, timestamp suffixes
**Integration:** Knowledge Graph tracks file relationships

### 11. File Registry ⭐ NEW!
Track file status (current/deprecated/archived/problematic) to prevent AI from using outdated code.

```bash
# Mark old version as deprecated
idlergear_file_deprecate(path="api.py", successor="api_v2.py")

# Check before using a file
status = idlergear_file_status(path="api.py")

# List all deprecated files
idlergear_file_list(status="deprecated")
```

**Storage:** `.idlergear/file_registry.json`
**MCP Tools:** 4 tools (register, deprecate, status, list)
**File Statuses:** current, deprecated, archived, problematic

## Knowledge Graph ⭐ NEW!

All knowledge types are indexed in a knowledge graph for token-efficient retrieval:

```python
# Get all files and commits related to a task (< 200 tokens!)
idlergear_graph_query_task(task_id=42)

# Get all tasks and symbols in a file
idlergear_graph_query_file(path="api.py")

# Search code symbols by name pattern
idlergear_graph_query_symbols(pattern="handle.*")
```

**Token Savings:** 95-98% reduction (15,000 → 200 tokens)
**MCP Tools:** 6 tools (query_task, query_file, query_symbols, populate_git, populate_code, schema_info)

## Four Quadrants

Knowledge exists across two dimensions:

```
                VOLATILE                      PERSISTENT
          ┌─────────────────────────┬─────────────────────────┐
          │  LOCAL VOLATILE         │  LOCAL PERSISTENT       │
  LOCAL   │  • Session State        │  • .idlergear/ storage  │
          │  • Live runs            │  • Secrets (encrypted)  │
          │  • Process info         │  • File Registry        │
          ├─────────────────────────┼─────────────────────────┤
          │  SHARED VOLATILE        │  SHARED PERSISTENT      │
  SHARED  │  • Multi-agent coord    │  • GitHub repo          │
          │  • Daemon messages      │  • GitHub Issues/Wiki   │
          │  • Command queue        │  • Knowledge Graph      │
          └─────────────────────────┴─────────────────────────┘
```

## MCP Tool Summary

All 11 knowledge types are accessible via **136 MCP tools** across 17 categories:

| Category | Tools | Description |
|----------|-------|-------------|
| Session Management | 4 | Start/save/end sessions |
| Knowledge Graph | 6 | Token-efficient queries |
| Project Boards | 9 | Kanban boards + GitHub sync |
| File Registry | 4 | Track file status |
| Tasks | 12 | Create, manage, link tasks |
| Notes | 7 | Quick capture and promotion |
| Vision & Plans | 9 | Direction and organization |
| References | 6 | Documentation |
| Context & Search | 6 | Project context |
| Filesystem | 11 | File operations |
| Git | 18 | Git + task integration |
| Process Management | 11 | Runs and system info |
| Environment | 5 | Auto-activate venv/rust/.net |
| OpenTelemetry | 3 | Log collection |
| Test Framework | 11 | Test detection and coverage |
| Health | 3 | Doctor and config |

See [[MCP Server]] for complete tool reference.
