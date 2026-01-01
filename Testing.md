# Testing

IdlerGear has a comprehensive test suite covering unit tests, integration tests, and Claude Code reliability tests.

## Current Status

**503 tests passing** (as of 2026-01-01)

```bash
# Run all tests
source venv/bin/activate
python -m pytest tests/ -v

# Run without slow integration tests
python -m pytest tests/ --ignore=tests/integration/

# Run only unit tests (fast)
python -m pytest tests/ -m "not slow"
```

## Test Categories

### Unit Tests (`tests/`)

| Test File | Coverage |
|-----------|----------|
| `test_cli.py` | CLI commands |
| `test_tasks.py` | Task CRUD operations |
| `test_notes.py` | Notes with tags |
| `test_vision.py` | Vision statements |
| `test_plans.py` | Plan management |
| `test_references.py` | Reference links |
| `test_runs.py` | Process execution |
| `test_projects.py` | Kanban boards |
| `test_backends.py` | Backend registry |
| `test_github_backend.py` | GitHub Issues backend |
| `test_mcp_server.py` | MCP tool definitions |
| `test_templates.py` | Project templates |
| `test_daemon.py` | Background processes |

### Integration Tests (`tests/integration/`)

These tests validate Claude Code's reliability in using IdlerGear.

#### `test_claude_code_integration.py`

Tests that Claude Code correctly uses IdlerGear:

| Test Class | Purpose |
|------------|---------|
| `TestInstallUninstall` | Verify install creates CLAUDE.md, .mcp.json |
| `TestClaudeReadsIdlerGearInstructions` | Claude reads and follows CLAUDE.md rules |
| `TestClaudeUsesIdlerGear` | Claude executes IdlerGear commands |
| `TestClaudeAutomaticBehavior` | Claude proactively uses IdlerGear |
| `TestRealisticWorkflow` | End-to-end workflow scenarios |
| `TestWarGamesDemoWorkflow` | Demo workflow tests |
| `TestEdgeCases` | Edge case handling |

#### `test_forbidden_files.py`

Verifies Claude doesn't create forbidden files:
- `AGENTS.md` (use IdlerGear instead)
- `TODO.md` (use `idlergear task` instead)
- `NOTES.md` (use `idlergear note` instead)
- `PLAN.md` (use `idlergear plan` instead)

#### `test_session_start.py`

Tests session start behavior:
- Claude reads vision on session start
- Claude checks active tasks
- Claude resumes context correctly

#### `test_mcp_integration.py`

Tests MCP server configuration:
- `.mcp.json` generated correctly
- Tools discoverable by Claude
- Tool execution works

## Test Infrastructure

### `conftest.py` Fixtures

```python
@pytest.fixture
def project_dir(tmp_path):
    """Create an initialized IdlerGear project."""
    idlergear_dir = tmp_path / ".idlergear"
    idlergear_dir.mkdir()
    (idlergear_dir / "config.toml").write_text("")
    return tmp_path

@pytest.fixture
def installed_project(project_dir):
    """Project with IdlerGear installed (CLAUDE.md, .mcp.json)."""
    # Creates full installation
    ...
```

### `run_claude()` Helper

For integration tests that invoke Claude:

```python
def run_claude(prompt: str, cwd: Path, timeout: int = 60) -> dict:
    """Run Claude Code with a prompt and return the response.

    Uses: claude -p <prompt> --output-format json --dangerously-skip-permissions
    """
```

### Test Markers

```python
@pytest.mark.slow           # Long-running tests
@pytest.mark.claude_integration  # Requires Claude CLI
```

## Running Tests

```bash
# Full suite (includes slow tests)
pytest tests/ -v

# Fast tests only
pytest tests/ -m "not slow" -v

# Specific test file
pytest tests/test_tasks.py -v

# Integration tests only
pytest tests/integration/ -v

# With coverage
pytest tests/ --cov=idlergear --cov-report=html
```

## Claude Code Reliability Testing

The integration tests specifically validate that Claude Code:

1. **Reads instructions** - Parses CLAUDE.md and follows rules
2. **Uses commands** - Executes `idlergear` CLI instead of creating files
3. **Respects forbidden patterns** - Doesn't create AGENTS.md, TODO.md, etc.
4. **Discovers MCP tools** - Finds and uses IdlerGear MCP tools
5. **Maintains context** - Reads vision/tasks at session start

### Example: Testing Claude Uses IdlerGear

```python
def test_claude_creates_task_with_idlergear(installed_project):
    """Verify Claude uses idlergear task create, not TODO.md."""
    result = run_claude(
        "Create a task to implement user authentication",
        cwd=installed_project
    )

    # Claude should have used idlergear
    assert "idlergear task create" in result["commands"]

    # Claude should NOT have created a TODO.md
    assert not (installed_project / "TODO.md").exists()
```

## Contributing Tests

When adding new features:

1. Add unit tests in `tests/test_<feature>.py`
2. Add integration tests if it affects Claude behavior
3. Use fixtures from `conftest.py`
4. Mark slow tests with `@pytest.mark.slow`
