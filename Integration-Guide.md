# IdlerGear Integration Guide

**Last Updated:** 2026-01-25

This guide shows you how to integrate IdlerGear with your preferred AI coding assistant.

## Quick Start (Any Assistant)

The minimum integration that works everywhere:

```bash
# 1. Initialize IdlerGear
idlergear init

# 2. Create project vision
idlergear vision edit

# 3. At the start of every AI session, run:
idlergear context

# 4. Use IdlerGear commands for knowledge
idlergear task create "Add login feature"
idlergear note create "OAuth2 vs JWT decision"
idlergear vision show
```

**That's it!** This works with any AI assistant that can run shell commands.

---

## Integration Levels

### Level 1: CLI Only (5 minutes)
- Run `idlergear init`
- Manually run `idlergear context` at session start
- Use CLI commands when needed

**Pros:** Works everywhere, simple
**Cons:** Manual discipline required, no automation

---

### Level 2: Config File (10 minutes)
- Level 1 + create assistant-specific config file
- Instructions reminder to use IdlerGear
- Forbidden practices documented

**Pros:** Assistant reminds you to use IdlerGear
**Cons:** Still mostly manual

---

### Level 3: MCP Integration (15 minutes)
- Level 2 + configure MCP server
- AI can call IdlerGear tools directly
- Bi-directional integration

**Pros:** Automated, token-efficient, seamless
**Cons:** Requires MCP-capable assistant

---

### Level 4: Full Integration (Claude Code only, 20 minutes)
- Level 3 + hooks + slash commands + rules
- Completely automated workflow
- Enforced best practices

**Pros:** Perfect integration, zero manual work
**Cons:** Only available for Claude Code

---

## Per-Assistant Setup

### Claude Code (Level 4 - Recommended)

**Time:** 20 minutes | **Difficulty:** Easy | **Integration Quality:** 10/10

```bash
# 1. Initialize IdlerGear
cd ~/my-project
idlergear init

# 2. Install Claude Code integration
idlergear install

# This creates:
# - .mcp.json (MCP server config)
# - CLAUDE.md (project instructions)
# - .claude/rules/idlergear.md (always-on rules)
# - .claude/commands/*.md (slash commands)
# - .claude/hooks.json (lifecycle hooks)

# 3. That's it! Claude Code will now:
# - Automatically run `idlergear context` at session start (hook)
# - Block TODO.md creation (hook)
# - Block inline TODO comments (pre-commit hook)
# - Provide /ig-start, /ig-task commands (slash commands)
# - Use IdlerGear MCP tools (60+ tools available)
```

**Verify:**
```bash
# Start Claude Code, you should see:
# "✅ IdlerGear session started"
#
# Try a slash command:
# /ig-start
```

**What you get:**
- ✅ Automatic context loading at session start
- ✅ 60+ MCP tools (tasks, notes, vision, context, graph, etc.)
- ✅ Pre-commit hooks block forbidden practices
- ✅ Slash commands for common workflows
- ✅ Knowledge graph for 98% token savings
- ✅ Zero manual work - everything automated

**Token efficiency:**
- Context: ~750 tokens (minimal mode)
- Knowledge graph queries: ~100-150 tokens vs 3000-7500 for grep+read

---

### Cursor AI (Level 2 - Manual)

**Time:** 10 minutes | **Difficulty:** Easy | **Integration Quality:** 3/10

```bash
# 1. Initialize IdlerGear
cd ~/my-project
idlergear init

# 2. Create .cursorrules file
cat > .cursorrules << 'EOF'
# IdlerGear Integration

**ALWAYS run at session start:**
```bash
idlergear context
```

## Knowledge Management

Use IdlerGear for all project knowledge:
- Tasks: `idlergear task create "description"`
- Notes: `idlergear note create "content"`
- Vision: `idlergear vision show`

## Forbidden Practices

❌ DO NOT create: TODO.md, NOTES.md, SESSION_*.md
❌ DO NOT write: `// TODO:`, `# FIXME:`, `/* HACK: */`

✅ USE: `idlergear task create` and `idlergear note create`

## Quick Reference

- `idlergear context` - Load project context
- `idlergear task list` - View open tasks
- `idlergear vision show` - Check project goals

See AGENTS.md for full command reference.
EOF

# 3. Also create AGENTS.md (optional, for reference)
idlergear agents generate
```

**Verify:**
- Open Cursor in your project
- Cursor should read .cursorrules automatically
- Ask Cursor: "What knowledge management system does this project use?"
- Cursor should mention IdlerGear

**What you get:**
- 🟡 Cursor reminds you to run `idlergear context`
- 🟡 Forbidden practices documented
- ❌ No automation (must run commands manually)
- ❌ No MCP integration yet (coming soon)

**When MCP support arrives:**
Cursor plans to add MCP support. When available, upgrade to Level 3 by adding MCP config.

---

### Gemini CLI (Level 2 - Manual, upgrading to Level 3)

**Time:** 10 minutes | **Difficulty:** Easy | **Integration Quality:** 4/10

```bash
# 1. Initialize IdlerGear
cd ~/my-project
idlergear init

# 2. Create GEMINI.md
cat > GEMINI.md << 'EOF'
# GEMINI.md - IdlerGear Integration

## CRITICAL: Session Start

**ALWAYS run at the start of EVERY session:**
```bash
idlergear context
```

## Available Commands

- `idlergear context --mode detailed` - Load full context (use Gemini's 2M token window!)
- `idlergear task create "description"` - Create tasks
- `idlergear note create "content"` - Capture notes
- `idlergear vision show` - Check project goals
- `idlergear reference add "title" --file image.png` - Multimodal reference!

## Gemini-Specific Features

**Large Context Window:** Gemini 2.0 has 2M tokens - use detailed mode:
```bash
idlergear context --mode detailed  # ~7000 tokens, comprehensive view
```

**Multimodal Integration:** Gemini can analyze images:
```bash
# Add architecture diagram as reference
idlergear reference add "System Architecture" --file docs/architecture.png

# Gemini can then analyze it when you ask about architecture
```

## Forbidden Practices

❌ DO NOT create: TODO.md, NOTES.md, SESSION_*.md
❌ DO NOT write: `// TODO:`, `# FIXME:`

✅ USE: IdlerGear commands instead

See AGENTS.md for full reference.
EOF

# 3. (Optional) Configure MCP when available
# Gemini MCP support is planned - check https://ai.google.dev/gemini-api
```

**Verify:**
```bash
# Start Gemini CLI
gemini

# First message should be:
idlergear context --mode detailed

# Gemini should load comprehensive project context
```

**What you get:**
- 🟡 Gemini reads GEMINI.md for instructions
- 🟡 Can use large context window (2M tokens)
- 🟡 Multimodal support (analyze diagrams/screenshots)
- ❌ No automation yet
- 🔄 MCP support coming (will upgrade to Level 3)

**Future:** When Gemini adds MCP, run `idlergear install --assistant gemini` to upgrade.

---

### Aider (Level 2 - Manual)

**Time:** 15 minutes | **Difficulty:** Medium | **Integration Quality:** 5/10

```bash
# 1. Initialize IdlerGear
cd ~/my-project
idlergear init

# 2. Create/update .aider.conf.yml
cat > .aider.conf.yml << 'EOF'
# Model configuration
model: claude-3-sonnet-20240620

# Custom commands for IdlerGear
# (Not real Aider feature, but shows intent)

# Lint command - run after edits
lint-cmd: echo "✅ Remember to track changes with IdlerGear"
auto-lint: false

# Test command
test-cmd: pytest
auto-test: false

# Other Aider settings
auto-commits: true
dirty-commits: true
gitignore: true
EOF

# 3. Create IdlerGear instruction file
cat > AIDER_GUIDE.md << 'EOF'
# Aider + IdlerGear Integration

## At Session Start
Run: `idlergear context`

## During Development
Use /run command to execute IdlerGear:
```
/run idlergear task create "Add authentication"
/run idlergear note create "Decision: use JWT tokens"
/run idlergear context  # Refresh context
```

## Workflow
1. Ask Aider to make changes
2. Aider auto-commits to git
3. Run: /run idlergear task create "..." to track work
4. Use: /run idlergear vision show to check goals

## Integration
Aider doesn't support IdlerGear natively. Use /run for all commands.
EOF
```

**Verify:**
```bash
# Start Aider
aider

# At the prompt:
/run idlergear context

# Should see project context output
```

**What you get:**
- 🟡 Can run IdlerGear via /run command
- 🟡 Auto-commits work well with IdlerGear task tracking
- ❌ No MCP integration
- ❌ No automation
- ❌ Must remember to use /run

**Tip:** Create shell aliases for common IdlerGear commands.

---

### GitHub Copilot CLI (Level 2 - Minimal)

**Time:** 10 minutes | **Difficulty:** Easy | **Integration Quality:** 2/10

```bash
# 1. Initialize IdlerGear
cd ~/my-project
idlergear init

# 2. Create COPILOT.md
cat > COPILOT.md << 'EOF'
# GitHub Copilot - IdlerGear Integration

## Quick Commands

**Always start with:**
```bash
idlergear context
```

**Common commands:**
- `idlergear task create "description"` - Create task
- `idlergear task list` - View tasks
- `idlergear note create "content"` - Capture note
- `idlergear vision show` - Check project goals

## Knowledge Management

This project uses IdlerGear for persistent knowledge. Never create:
- ❌ TODO.md
- ❌ NOTES.md
- ❌ Inline TODO comments

See AGENTS.md for full details.
EOF

# 3. Also create AGENTS.md
idlergear agents generate
```

**Verify:**
- Copilot will read COPILOT.md when working in your project
- No automated integration possible yet

**What you get:**
- 🟡 Copilot aware of IdlerGear
- ❌ No automation
- ❌ No MCP integration
- ❌ Minimal integration

**Future:** Watch for GitHub Copilot Workspace MCP support.

---

### Continue.dev (Level 1 - Future Level 3)

**Time:** 5 minutes | **Difficulty:** Easy | **Integration Quality:** 0/10 (future: 8/10)

```bash
# 1. Initialize IdlerGear
cd ~/my-project
idlergear init

# 2. Wait for Continue.dev MCP support
# (Planned for 2026)

# 3. When MCP available, configure:
# Edit ~/.continue/config.json:
{
  "mcpServers": {
    "idlergear": {
      "command": "idlergear",
      "args": ["mcp"]
    }
  }
}

# 4. Continue.dev will then have full access to IdlerGear tools
```

**Current status:** CLI-only integration
**Future status:** Full MCP integration when Continue adds support

---

### Cline (VS Code Extension) (Level 3 - MCP)

**Time:** 15 minutes | **Difficulty:** Medium | **Integration Quality:** 6/10

```bash
# 1. Initialize IdlerGear
cd ~/my-project
idlergear init

# 2. Configure MCP in VS Code settings
# Add to .vscode/settings.json:
{
  "cline.mcpServers": {
    "idlergear": {
      "command": "idlergear",
      "args": ["mcp"]
    }
  }
}

# 3. Create cline_docs/idlergear-guide.md
mkdir -p cline_docs
cat > cline_docs/idlergear-guide.md << 'EOF'
# IdlerGear Integration for Cline

Always start sessions with: `idlergear context`

Use MCP tools for:
- Creating tasks
- Capturing notes
- Checking project vision
- Querying knowledge graph

Never create TODO.md or inline TODO comments.
See AGENTS.md for full reference.
EOF

# 4. Reload VS Code
```

**Verify:**
- Open Command Palette (Cmd/Ctrl+Shift+P)
- Type "Cline: Chat"
- Cline should have access to IdlerGear MCP tools

**What you get:**
- ✅ Full MCP integration (60+ tools)
- ✅ Token-efficient knowledge queries
- 🟡 Manual session start (no hooks yet)
- ❌ No automated enforcement

---

## Common Integration Patterns

### Pattern A: Morning Routine (Any Assistant)

```bash
# Terminal 1: Start daemon (optional, for multi-agent coordination)
idlergear daemon start

# Terminal 2: Your AI assistant
<start assistant>

# First command in assistant:
idlergear context

# See project state, pick a task, start working
```

### Pattern B: Bug Discovery (Any Assistant)

```bash
# You (to AI): "There's a bug in the login flow"
# AI investigates, finds the issue

# AI should run (or you manually run):
idlergear task create "Bug: Login redirects to wrong page after OAuth" --label bug

# AI continues fixing the bug
```

### Pattern C: End of Session (Any Assistant)

```bash
# Before closing:
idlergear task list  # Check open tasks

# If you completed work:
idlergear task close 123

# If you have thoughts to capture:
idlergear note create "Tomorrow: investigate performance of auth query"
```

### Pattern D: Multi-Assistant Workflow (Requires daemon)

```bash
# Terminal 1: Claude Code
idlergear daemon start
idlergear context

# Terminal 2: Gemini CLI (simultaneously)
idlergear context

# Both assistants can now:
# - See each other's active sessions (via daemon)
# - Share task list, notes, vision
# - Coordinate work without conflicts
```

---

## Troubleshooting

### "Not in an IdlerGear project"
**Solution:** Run `idlergear init` first

### "MCP server not responding"
**Solution:**
```bash
# Check if idlergear is in PATH
which idlergear

# Test MCP server manually
idlergear mcp

# If not working, reinstall:
pip install --upgrade idlergear
```

### "Assistant not using IdlerGear"
**Solutions:**
1. Check config file exists (CLAUDE.md, GEMINI.md, etc.)
2. Explicitly tell assistant: "Use IdlerGear for knowledge management"
3. Check MCP configuration if using MCP

### "Knowledge graph queries failing"
**Solution:**
```bash
# Populate knowledge graph
idlergear graph populate-all

# Check status
idlergear graph schema-info
```

---

## Best Practices

### DO ✅
- Always run `idlergear context` at session start
- Create tasks for all actionable work
- Capture decisions and notes as they happen
- Close tasks when work completes
- Use knowledge graph for token efficiency (MCP only)
- Run daemon for multi-assistant coordination

### DON'T ❌
- Never create TODO.md, NOTES.md, SESSION_*.md files
- Never write inline TODO comments (`// TODO:`)
- Don't modify `.idlergear/` files directly
- Don't skip `idlergear context` at session start
- Don't use grep when knowledge graph is available (MCP only)

---

## Upgrading Integration Levels

### From Level 1 to Level 2
```bash
# Generate config file for your assistant
idlergear install --assistant <name>

# Or manually create config file (see assistant-specific guides above)
```

### From Level 2 to Level 3 (when MCP available)
```bash
# Configure MCP server in assistant config
# See assistant-specific guides above

# Verify MCP working:
idlergear mcp
```

### From Level 3 to Level 4 (Claude Code only)
```bash
# Already Level 4 if using Claude Code!
# Just run: idlergear install
```

---

## Token Efficiency Comparison

| Integration Level | Typical Session Tokens | Notes |
|-------------------|------------------------|-------|
| **Level 1 (CLI only)** | Variable | Depends on what you run |
| **Level 2 (Config)** | 500-1000 | Config file read by AI |
| **Level 3 (MCP)** | 750-2500 | Context API, mode-based |
| **Level 4 (Full)** | 100-150 | Knowledge graph queries |

**Example:** Finding a function definition
- Level 1/2: `grep -r "function_name"` → Read 5 files → ~7,500 tokens
- Level 3: MCP context API → 750 tokens (90% savings)
- Level 4: Knowledge graph query → 100 tokens (98.7% savings!)

---

## Next Steps

After integration:
1. Read [[Getting-Started]] for basic workflows
2. Explore [[MCP-Server]] for available tools (MCP users)
3. Check [[Knowledge-Graph]] for token-efficient queries
4. Review [[Commands-Reference]] for CLI commands

---

## See Also

- [[AI-Assistant-Comparison]] - Compare all assistants
- [[Integration-Status]] - Current status and roadmap
- [[Claude-Code-Integration]] - Complete Claude Code guide
- [[MCP-Server]] - MCP tool documentation
- [[Getting-Started]] - Basic workflows
