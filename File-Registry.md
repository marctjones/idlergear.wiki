# File Registry

**Track which files are current, deprecated, archived, or problematic to prevent AI from using outdated code.**

> **NEW in v0.6.0**: File Registry with MCP file access interception and file annotations.

## Overview

The File Registry helps you:
- **Prevent AI mistakes**: Block AI assistants from reading deprecated files
- **Track file lifecycle**: Know which files are current vs outdated
- **Automatic protection**: MCP server intercepts file operations
- **Token-efficient discovery**: 93% token savings with file annotations

## Quick Start

### Register a Current File

```bash
idlergear file register src/api/auth.py --status current
```

### Deprecate a File

```bash
idlergear file deprecate old_api.py \
  --successor new_api.py \
  --reason "Refactored to use async/await"
```

### Check File Status

```bash
idlergear file status old_api.py
```

## File Statuses

| Status | Meaning | AI Access | Use Case |
|--------|---------|-----------|----------|
| `current` | Active, should be used | ✅ Allowed | Production code |
| `deprecated` | Outdated, successor exists | ❌ Blocked (reads) | Refactored files |
| `archived` | Historical reference only | ❌ Blocked | Old versions |
| `problematic` | Has known issues | ❌ Blocked | Buggy code |

## Automatic MCP Protection

When IdlerGear's MCP server is running, file operations are automatically intercepted:

### Deprecated Files
- **Reads**: ❌ Blocked with error message suggesting successor
- **Writes**: ⚠️ Allowed with warning (updating deprecated file is OK)
- **Access log**: All attempts logged to `.idlergear/access_log.jsonl`

**Example error message:**
```
⚠️  old_api.py is deprecated. Use new_api.py instead.
Reason: Refactored to use async/await
```

### Override Protection

Use `_allow_deprecated=True` parameter to bypass checks:

```python
# Intentionally read deprecated file for migration
result = idlergear_fs_read_file(
    path="old_api.py",
    _allow_deprecated=True
)
```

## File Annotations (v0.6.0)

### Why Annotate?

**Token savings: 93%**
- **Without annotations**: grep + read 10-15 files = ~15,000 tokens
- **With annotations**: search annotations = ~200 tokens

### Annotate Files Proactively

```python
idlergear_file_annotate(
    path="src/api/auth.py",
    description="REST API endpoints for user authentication, JWT generation, session management",
    tags=["api", "auth", "jwt"],
    components=["AuthController", "TokenManager", "login"],
    related_files=["src/models/user.py", "src/middleware/auth.py"]
)
```

### Search by Annotations

```python
# Find authentication files
result = idlergear_file_search(query="authentication")

# Find API files
result = idlergear_file_search(tags=["api"])

# Returns: {"count": 2, "files": [...]}
```

### When to Annotate

✅ **Annotate immediately after:**
- Creating a new file
- Reading a file to understand it
- Refactoring (update annotations to stay accurate)

❌ **Don't use grep when:**
- Annotations exist (search them instead)
- Doing exploratory file discovery

## MCP Tools (AI Assistants)

### Status Management

```python
# Register file
idlergear_file_register(path="api_v2.py", status="current")

# Deprecate file
idlergear_file_deprecate(
    path="api_v1.py",
    successor="api_v2.py",
    reason="Outdated version"
)

# Update status
idlergear_file_update_status(path="api_v2.py", status="current")

# Check status
idlergear_file_status(path="api_v1.py")

# List files
idlergear_file_list(status="deprecated")

# Unregister
idlergear_file_unregister(path="api_v1.py")
```

### Annotations

```python
# Annotate file
idlergear_file_annotate(
    path="src/api/auth.py",
    description="Authentication endpoints",
    tags=["api", "auth"],
    components=["login", "logout"]
)

# Get annotations
idlergear_file_get_annotation(path="src/api/auth.py")

# Search by annotations
idlergear_file_search(query="authentication", tags=["api"], limit=10)

# List all tags
idlergear_file_list_tags()
```

## CLI Commands

### Register Files

```bash
# Register as current
idlergear file register src/new_feature.py --status current

# Register as problematic
idlergear file register src/buggy.py \
  --status problematic \
  --reason "Memory leak in production"
```

### Deprecate Files

```bash
# Basic deprecation
idlergear file deprecate old.py --successor new.py

# With reason
idlergear file deprecate data.csv \
  --successor data_v2.csv \
  --reason "Fixed schema inconsistencies"
```

### Query Files

```bash
# List all deprecated files
idlergear file list --status deprecated

# Search by annotations
idlergear file search --query "authentication"
idlergear file search --tags api auth
```

### Annotations

```bash
# Annotate file
idlergear file annotate src/api/auth.py \
  --description "REST API authentication endpoints" \
  --tags api,auth,jwt \
  --components AuthController,login

# Get annotations
idlergear file get-annotations src/api/auth.py

# List all tags
idlergear file list-tags
```

## Pattern-Based Rules

Register patterns to auto-apply status to matching files:

```python
from idlergear.file_registry import FileRegistry, FileStatus

registry = FileRegistry()

# All .old files are archived
registry.register_pattern(
    pattern="*.old",
    status=FileStatus.ARCHIVED,
    reason="Backup file"
)

# All data_v1* files deprecated
registry.register_pattern(
    pattern="data_v1*.csv",
    status=FileStatus.DEPRECATED,
    reason="Use data_v2 instead"
)
```

## Access Logging

All file access attempts are logged to `.idlergear/access_log.jsonl`:

```json
{
  "timestamp": "2026-01-21T10:30:00Z",
  "tool": "Read",
  "file_path": "old_api.py",
  "status": "deprecated",
  "allowed": false,
  "successor": "new_api.py",
  "agent_id": "claude-abc123"
}
```

Use this audit trail to:
- Track which deprecated files AI assistants try to access
- Identify files that should be deleted
- Monitor AI behavior patterns

## Multi-Agent Coordination

When using IdlerGear daemon, file registry changes broadcast to all connected AI agents:

```bash
# Terminal 1: Start daemon
idlergear daemon start

# Terminal 2: Deprecate file
idlergear file deprecate old.py --successor new.py

# All agents receive notification within 1 second
```

**Event flow:**
1. File registry change (deprecate, register, etc.)
2. Registry emits event (`file_deprecated`, `file_registered`)
3. Daemon broadcasts to all subscribed agents
4. Agents invalidate cache and receive notification

## Best Practices

### 1. Deprecate Before Deleting

```bash
# Step 1: Mark as deprecated (blocks AI access)
idlergear file deprecate old_code.py --successor new_code.py

# Step 2: Wait 1-2 weeks, check access log
cat .idlergear/access_log.jsonl | grep old_code.py

# Step 3: If no recent access attempts, safe to delete
rm old_code.py
idlergear file unregister old_code.py
```

### 2. Annotate Proactively

```bash
# Right after creating a file
idlergear file annotate src/new_feature.py \
  --description "..." \
  --tags feature,api

# Not later when you've forgotten what it does
```

### 3. Use Patterns for Consistency

```python
# Auto-deprecate all v1 files
registry.register_pattern("*_v1.*", FileStatus.DEPRECATED, "Use v2 instead")
```

### 4. Review Access Logs

```bash
# Check what deprecated files are still being accessed
jq 'select(.allowed == false)' .idlergear/access_log.jsonl | \
  jq -r '.file_path' | sort | uniq -c
```

## Common Workflows

### Refactoring Legacy Code

```bash
# 1. Annotate current files before refactoring
idlergear file annotate src/old_api.py \
  --description "Legacy REST API - being refactored" \
  --tags legacy,api

# 2. Create new version
# ... (write new_api.py) ...

# 3. Deprecate old version
idlergear file deprecate src/old_api.py \
  --successor src/new_api.py \
  --reason "Refactored to async/await pattern"

# 4. AI assistants now blocked from old_api.py
```

### Data File Versioning

```bash
# Mark old dataset as deprecated
idlergear file deprecate data/users_2024.csv \
  --successor data/users_2025.csv \
  --reason "Updated schema with email validation"

# AI assistants will use users_2025.csv automatically
```

### Managing Experiments

```bash
# Mark experimental code as problematic
idlergear file register experiments/feature_flags.py \
  --status problematic \
  --reason "Experimental: not production ready"
```

## Related Documentation

- [MCP Server](MCP-Server.md) - MCP tool reference
- [Commands Reference](Commands-Reference.md) - CLI command details
- [Multi-Agent Coordination](Architecture.md#daemon) - Daemon integration

## See Also

- Source: `src/idlergear/file_registry.py`
- Tests: `tests/test_file_registry.py`, `tests/test_mcp_interception.py`
- Guide: Full documentation at `docs/guides/file-registry.md`
