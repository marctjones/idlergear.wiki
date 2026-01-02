# Tutorial: Building a Project with IdlerGear

This tutorial walks through using IdlerGear to manage a real project from start to finish. We'll build a simple "interesting-numbers" Python project.

## Prerequisites

- Python 3.10+
- Git
- GitHub CLI (`gh`) - optional, for GitHub integration

## Part 1: Installation

### Quick Install (pipx - Recommended)

```bash
# Install pipx if needed
pip install --user pipx
pipx ensurepath

# Install IdlerGear
pipx install git+https://github.com/marctjones/idlergear.git

# Verify
idlergear --version
```

### Alternative: pip Install

```bash
# User install
pip install --user git+https://github.com/marctjones/idlergear.git

# Verify
idlergear --version
```

### Development Install

For modifying IdlerGear:

```bash
git clone https://github.com/marctjones/idlergear.git
cd idlergear
pip install -e ".[dev]"
```

---

## Part 2: Create a New Project

### Using `idlergear new`

Create a new project with full IdlerGear integration:

```bash
idlergear new interesting-numbers \
  --template python \
  --vision "A Python library that finds and explains interesting mathematical properties of numbers"

cd interesting-numbers
```

This creates:
```
interesting-numbers/
├── .idlergear/           # IdlerGear data
│   ├── config.toml       # Configuration
│   ├── issues/           # Local tasks
│   ├── notes/            # Quick notes
│   ├── wiki/             # Reference docs
│   ├── vision/           # Project vision
│   │   └── VISION.md
│   └── plans/            # Implementation plans
├── .claude/              # Claude Code config
│   ├── commands/
│   │   └── context.md    # /context slash command
│   ├── rules/
│   │   └── idlergear.md  # IdlerGear rules
│   └── settings.json
├── src/                  # Python source
│   └── interesting_numbers/
│       └── __init__.py
├── tests/                # Test files
├── CLAUDE.md             # Claude instructions
├── AGENTS.md             # Other AI instructions
├── .mcp.json             # MCP server config
├── pyproject.toml
└── README.md
```

### Check the Vision

```bash
idlergear vision show
```

Output:
```
A Python library that finds and explains interesting mathematical properties of numbers
```

---

## Part 3: Using IdlerGear with Claude Code

### Start a Session

Open the project in Claude Code and type:

```
/context
```

This runs `idlergear context` and provides:
- Project vision
- Open tasks
- Recent notes

### Create Tasks via Claude

Ask Claude to create tasks:

> "Create a task to implement the is_prime function"

Claude will run:
```bash
idlergear task create "Implement is_prime function" --label feature
```

### Capture Discoveries

While working, ask Claude to note things:

> "Note that we should handle negative numbers specially"

Claude runs:
```bash
idlergear note create "Handle negative numbers specially in number checks"
```

---

## Part 4: Manual CLI Usage

### Managing Tasks

```bash
# Create tasks
idlergear task create "Implement is_prime function" --label feature
idlergear task create "Add is_perfect_number function" --label feature
idlergear task create "Write unit tests" --label testing

# List all tasks
idlergear task list

# List only open tasks
idlergear task list --state open

# View a specific task
idlergear task show 1

# Close a completed task
idlergear task close 1
```

### Capturing Notes

Notes are for quick capture - things you'll organize later:

```bash
# Simple note
idlergear note create "Prime checking should use 6k±1 optimization"

# Research/exploration note
idlergear note create "How does Miller-Rabin work?" --tag explore

# Idea for later
idlergear note create "Could add visualization of number properties" --tag idea

# Bug you noticed
idlergear note create "Crashes on very large numbers" --tag bug

# List notes
idlergear note list

# Promote a note to a task
idlergear note promote 1 --to task
```

### Reference Documentation

Store technical documentation that persists:

```bash
# Add a reference
idlergear reference add "Number Theory Basics" --body "$(cat <<'EOF'
# Number Theory Basics

## Prime Numbers
A prime number is only divisible by 1 and itself.

## Perfect Numbers
A perfect number equals the sum of its proper divisors.
Examples: 6, 28, 496
EOF
)"

# List references
idlergear reference list

# View a reference
idlergear reference show "Number Theory Basics"

# Search references
idlergear search "prime"
```

### Editing the Vision

```bash
# View current vision
idlergear vision show

# Edit in your default editor
idlergear vision edit
```

### Getting Full Context

```bash
# Full context dump (what Claude sees with /context)
idlergear context
```

---

## Part 5: GitHub Integration

### Prerequisites

```bash
# Install and authenticate GitHub CLI
gh auth login

# Create a GitHub repository (if needed)
gh repo create interesting-numbers --public --source=. --push
```

### Configure GitHub Backend

Edit `.idlergear/config.toml`:

```toml
[project]
name = "interesting-numbers"

[github]
repo = "yourusername/interesting-numbers"
```

Or use CLI:

```bash
idlergear config set github.repo "yourusername/interesting-numbers"
```

### Tasks → GitHub Issues

With GitHub backend configured:

```bash
# This creates a GitHub Issue with "task" label
idlergear task create "Add documentation" --label docs

# Opens the issue in browser
gh issue view 1 --web
```

### Notes → GitHub Issues

```bash
# Creates issue with "note" label
idlergear note create "Consider adding async support" --tag idea

# This becomes an issue with both "note" and "idea" labels
```

### References → GitHub Wiki

```bash
# Syncs to GitHub Wiki
idlergear reference add "API Design" --body "..."

# View in wiki
gh browse --wiki
```

### Mixed Backends

Keep some data local, some on GitHub:

```toml
[backends]
task = "github"    # Tasks visible to team
note = "local"     # Notes stay private
vision = "github"  # Shared vision
reference = "github"  # Team documentation
```

---

## Part 6: Complete Workflow Example

Here's a realistic development session:

### Morning: Start Work

```bash
cd interesting-numbers

# Get context
idlergear context
```

Or in Claude Code: `/context`

### During Development

```bash
# Found a bug
idlergear task create "is_prime returns True for 1" --label bug

# Had an idea
idlergear note create "Could add is_mersenne_prime" --tag idea

# Discovered something
idlergear note create "functools.lru_cache speeds up fibonacci 100x"

# Completed a task
idlergear task close 2

# Added documentation
idlergear reference add "Performance Notes" --body "Use lru_cache for recursive functions"
```

### End of Day

```bash
# Review what's done
idlergear task list --state closed

# Review what's open
idlergear task list --state open

# Check notes for anything to promote
idlergear note list
idlergear note promote 3 --to task  # Make that idea a task
```

---

## Part 7: Best Practices

### 1. Always Start with Context

```bash
idlergear context  # CLI
/context           # Claude Code
```

### 2. Capture First, Organize Later

Don't overthink - just capture:

```bash
idlergear note create "thought about X"
```

Later, promote to task or reference:

```bash
idlergear note promote 1 --to task
idlergear note promote 2 --to reference
```

### 3. Use Tags for Notes

- `--tag explore` - Research questions
- `--tag idea` - Future possibilities
- `--tag bug` - Problems found

### 4. Use Labels for Tasks

```bash
idlergear task create "..." --label bug
idlergear task create "..." --label feature
idlergear task create "..." --label docs
```

### 5. Keep Vision Updated

As the project evolves:

```bash
idlergear vision edit
```

### 6. Search Before Creating

```bash
idlergear search "auth"  # Maybe it's already documented
```

---

## Summary

| Action | Command |
|--------|---------|
| **Create project** | `idlergear new my-project --template python` |
| **Get context** | `idlergear context` or `/context` |
| **Create task** | `idlergear task create "..."` |
| **Create note** | `idlergear note create "..."` |
| **Note with tag** | `idlergear note create "..." --tag explore` |
| **Close task** | `idlergear task close <id>` |
| **Promote note** | `idlergear note promote <id> --to task` |
| **Add reference** | `idlergear reference add "title" --body "..."` |
| **Search all** | `idlergear search "query"` |
| **Edit vision** | `idlergear vision edit` |

## Next Steps

- [[Knowledge Types]] - Understand all 6 types
- [[Commands Reference]] - Full command documentation
- [[GitHub Integration]] - Team collaboration
- [[MCP Server]] - AI tool integration
- [[Slash Commands]] - Claude Code commands
