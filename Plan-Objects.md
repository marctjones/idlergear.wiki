# Plan Objects

**Status:** 🎯 In Development (v0.8.0 - April 2027)

Plan Objects are local-first, scale-flexible abstractions that track development work from **micro (minutes)** to **macro (months)** scales.

## Why Plans Matter

Plans transform file annotations from **static metadata** to **workflow-aware context**:

| Without Plans | With Plans |
|---------------|------------|
| File is "DEPRECATED" (why?) | File is "DEPRECATED" because plan "v1.0-legacy" was superseded by "v2.0-auth" |
| Manual annotation updates | Plan deprecation → all 20 files auto-updated |
| Bulk operations = 1.5M tokens | Plan transition = 2,000 tokens total |
| AI guesses which data file to use | Plan validation prevents using v1 data with v2 code |

## Scale Flexibility

Plans work at **all time scales**:

### Micro-Plans (Minutes-Hours)
AI-driven ephemeral plans for multi-step work:
```bash
# AI creates plan automatically when reporting multi-step workflow
idlergear_ai_report_plan(
    steps=[...],
    confidence=0.85
)
# → Creates ephemeral plan, auto-archives after completion
```

**Use Cases:**
- Multi-file refactoring (10-30 minutes)
- Feature implementation with 3-5 file changes
- AI workflow visibility in TUI

### Small Plans (Days)
Feature work (3-5 files, 1-3 tasks):
```bash
idlergear plan create "add-jwt-refresh-tokens" --milestone v2.0
```

### Medium Plans (Weeks)
Roadmap items (10-20 files, 5-10 tasks):
```bash
idlergear plan create "v2.0-auth-refactor" \
  --milestone v2.0 \
  --sync-github
```

### Large Plans (Months)
Major initiatives with sub-plans:
```bash
idlergear plan create "2026-q1-roadmap" \
  --type initiative \
  --sub-plans "v2.0-release,v2.1-release"
```

## Core Concepts

### Plan Data Model

```python
@dataclass
class Plan:
    name: str                    # "v2.0-auth-refactor"
    description: str
    status: str                  # "active", "completed", "deprecated"
    type: str                    # "ephemeral", "feature", "roadmap", "initiative"

    # Content
    files: List[str]             # Files in this plan
    tasks: List[int]             # Task IDs
    references: List[str]        # Reference IDs

    # Hierarchy
    sub_plans: List[str]         # Child plans
    parent_plan: Optional[str]   # Parent plan

    # Lifecycle
    milestone: Optional[str]
    supersedes_plan: Optional[str]
    auto_archive: bool           # For ephemeral plans

    # GitHub sync (optional)
    github_milestone_id: Optional[int]
```

### Plan Lifecycle

```
active → in_progress → completed → (optionally) archived
   ↓
deprecated (with successor)
```

### File-Plan Integration

Files belong to plans, plans track file status:

```python
# Add file to plan
idlergear plan add-file "v2.0-auth" src/auth/oauth2.py

# File annotation automatically updated:
{
    "path": "src/auth/oauth2.py",
    "plan": "v2.0-auth",
    "plan_status": "active",
    "introduced_in": "v2.0"
}

# Deprecate plan → all files updated automatically
idlergear plan deprecate "v1.0-legacy" --successor "v2.0-auth"
# → 20 files marked DEPRECATED
# → Migration tasks auto-created
# → Successor links established
```

## Use Cases

### 1. Development Phase Transitions

**Problem:** Refactoring from v1.0 to v2.0, need to track which files are current

**Solution:**
```bash
# Create new plan
idlergear plan create "v2.0-auth-refactor" --supersedes "v1.0-legacy"

# Map files (AI-assisted)
idlergear plan map-files "v1.0-legacy" "v2.0-auth-refactor"
# AI suggests:
#   src/auth/legacy_auth.py → src/auth/oauth2.py
#   src/auth/session.py → src/auth/jwt.py

# Apply mapping (bulk update)
idlergear plan apply-mapping
# → All v1.0 files marked DEPRECATED
# → All v2.0 files marked CURRENT
# → Successor relationships created
# → Token cost: ~2,000 (vs 1.5M for manual annotation)
```

### 2. Data File Version Control

**Problem:** Multiple CSV files (data-v1.csv, data-v2.csv), AI uses wrong version

**Solution:**
```python
# Data file belongs to plan
{
    "path": "data/users-v2.csv",
    "plan": "v2.0-auth-refactor",
    "plan_status": "active",
    "safe_to_use": True
}

# AI reads data file → automatic validation
def idlergear_read_data_file(file_path):
    entry = get_file_annotation(file_path)

    # Check plan status
    if entry.plan_status == "deprecated":
        raise DataFileError(
            f"Cannot use {file_path} - belongs to deprecated plan\n"
            f"Use {entry.successor_file} instead"
        )

    # Check plan compatibility with current code
    current_plan = get_active_plan()
    if entry.plan != current_plan:
        raise DataFileError(
            f"Plan mismatch: data from '{entry.plan}' but code uses '{current_plan}'"
        )
```

### 3. AI Multi-Step Workflow Visibility

**Problem:** User can't see what AI is doing or planning

**Solution:**
```bash
# AI creates ephemeral plan
# (automatically via idlergear_ai_report_plan MCP tool)

# User sees in TUI View 6 (AI Monitor):
Current Plan: refactor-auth-error-handling
Files: src/auth/handler.py, tests/test_auth.py
Steps: 2/3 complete
Confidence: 90%

# Plan auto-completes when AI finishes
# Auto-archives after 7 days
```

## CLI Commands

```bash
# Create plan
idlergear plan create <name> --type feature --milestone v2.0

# List plans
idlergear plan list
idlergear plan list --status active
idlergear plan list --type roadmap

# Show plan details
idlergear plan show <name>

# Lifecycle
idlergear plan complete <name>
idlergear plan deprecate <name> --successor <new-name>
idlergear plan archive <name>

# File management
idlergear plan add-file <plan> <file-path>
idlergear plan remove-file <plan> <file-path>
idlergear plan files <plan>

# GitHub sync (optional)
idlergear plan sync <name>
idlergear plan link <name> --project <number>
idlergear plan pull <name>

# Hierarchical plans
idlergear plan create <name> --parent <parent-plan>
idlergear plan show <name> --recursive
```

## MCP Tools

```python
# Core
idlergear_plan_create(name, description, type, milestone)
idlergear_plan_list(status=None, type=None)
idlergear_plan_show(name)

# Lifecycle
idlergear_plan_complete(name)
idlergear_plan_deprecate(name, successor_name)

# File integration
idlergear_plan_add_file(plan_name, file_path)
idlergear_plan_files(plan_name)
idlergear_validate_data_file_plan(file_path)  # Prevent wrong version

# AI workflow
idlergear_get_active_plan()  # Returns current AI plan
idlergear_ai_complete_plan(plan_name)
```

## Storage

Plans are stored locally in `.idlergear/plans/`:

```
.idlergear/
  plans/
    v2.0-auth-refactor.json
    v1.0-legacy.json
    refactor-auth-errors.json  # Ephemeral plan
```

**Optional GitHub sync:**
- Link to GitHub Milestones (name, description, due date)
- Link to GitHub Projects (task boards)
- Does NOT sync file lists (GitHub doesn't support)

## Implementation Timeline

See [Epic #385](https://github.com/marctjones/idlergear/issues/385) for full implementation plan.

**6 Phases (7 weeks total):**
1. Core Infrastructure (1-2 weeks) - #386
2. Lifecycle Management (1 week) - #387
3. File-Plan Integration (1-2 weeks) - #388 ⭐ **Critical for file annotations**
4. GitHub Sync (1-2 weeks) - #389
5. AI Workflow Integration (1 week) - #390
6. Hierarchical Plans (1 week) - #391

## Related

- [File Annotations](File-Annotations.md) - Requires plans for automatic updates
- [Epic #385: Plan Objects](https://github.com/marctjones/idlergear/issues/385)
- [Epic #384: File Annotation Strategy](https://github.com/marctjones/idlergear/issues/384)
- [Milestone v0.8.0](https://github.com/marctjones/idlergear/milestone/15)
