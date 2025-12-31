# Claude Code Integration

IdlerGear provides multiple integration methods for Claude Code. This page explains the different approaches and when to use each one.

## Integration Methods Overview

| Method | How Claude Uses It | When to Use |
|--------|-------------------|-------------|
| **MCP Tools** | Claude calls tools programmatically | Automated operations during work |
| **Slash Commands** | User triggers prompts manually | Session start, complex workflows |
| **Rules** | Always-on behavioral guidance | Enforcement, habits, constraints |
| **Hooks** | Pre/post tool execution scripts | Validation, blocking, reminders |
| **CLAUDE.md** | Project context on load | Project-specific instructions |

## Slash Commands

### What Are Slash Commands?

Slash commands are user-triggered prompts stored in `.claude/commands/`. When a user types `/commandname`, Claude receives the prompt from the corresponding markdown file.

### Creating Slash Commands

Create a file `.claude/commands/<name>.md`:

```markdown
---
description: Brief description for help menu
---

Your prompt goes here. This is what Claude will receive when
the user types /name in the chat.

You can include:
1. Instructions for Claude to follow
2. Commands to run
3. Multi-step workflows
```

### IdlerGear's /start Command

IdlerGear installs a `/start` command:

```markdown
---
description: Start IdlerGear session - run context and show project state
---

Run `idlergear context` to show the project vision, current plan,
open tasks, and recent notes.

After running the command, summarize:
1. The project vision (what is this project for?)
2. Current plan if any
3. Number of open tasks and their priorities
4. Any open explorations

This gives you the full context to start working effectively.
```

Usage: Type `/start` at the beginning of a Claude Code session.

### When to Use Slash Commands

**Use slash commands when:**

- **User initiation required** - Action should happen when the user decides, not automatically
- **Complex multi-step workflows** - Several actions that should happen in sequence
- **Session transitions** - Starting, ending, or changing context
- **Infrequent but important** - Not every interaction, but when it matters

**Don't use slash commands when:**

- Action should happen automatically (use MCP tools or hooks)
- Simple operations Claude can do directly (use MCP tools)
- Enforcement is needed (use rules or hooks)

### Slash Commands vs MCP Tools

| Aspect | Slash Commands | MCP Tools |
|--------|---------------|-----------|
| **Trigger** | User types `/command` | Claude decides to call |
| **Control** | User-driven | AI-driven |
| **Complexity** | Multi-step workflows | Single operations |
| **Use case** | Session start, reports | Data operations |

**Example: Session start**

- Slash command: User types `/start` to explicitly begin a session
- The command prompts Claude to run `idlergear context` and summarize

**Example: Creating a task**

- MCP tool: Claude calls `task_create` directly when it finds a bug
- No user intervention needed, happens automatically

## Rules

### What Are Rules?

Rules are always-on instructions in `.claude/rules/`. They're loaded into Claude's context for every interaction.

### IdlerGear's Rules

IdlerGear installs `.claude/rules/idlergear.md` which:

- Requires running `idlergear context` at session start
- Mandates task creation for bugs, decisions, and tech debt
- Forbids TODO comments and knowledge files
- Lists required commands for various situations

### When to Use Rules vs Slash Commands

| Use Rules When | Use Slash Commands When |
|----------------|------------------------|
| Behavior should always apply | Behavior is user-triggered |
| Enforcement is critical | Flexibility is needed |
| No user action required | User must initiate |

## Hooks

### What Are Hooks?

Hooks are shell commands that run before or after Claude Code actions. They can block operations or provide feedback.

### IdlerGear's Hooks

`.claude/hooks.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "idlergear check --file \"$TOOL_INPUT_PATH\" --quiet"
      }
    ],
    "UserPromptSubmit": [
      {
        "command": "idlergear check --context-reminder"
      }
    ]
  }
}
```

- **PostToolUse**: After Write/Edit, checks for forbidden patterns
- **UserPromptSubmit**: On each prompt, reminds about context

### When to Use Hooks

- **Validation**: Block commits with TODO comments
- **Enforcement**: Prevent creation of forbidden files
- **Reminders**: Prompt Claude to check context
- **Integration**: Trigger external tools or services

## Comparison Matrix

| Feature | MCP Tools | Slash Commands | Rules | Hooks |
|---------|-----------|---------------|-------|-------|
| **Trigger** | Claude calls | User types | Always on | Event-based |
| **Can block?** | No | No | No | Yes |
| **Data operations** | Yes | Via prompting | No | Via scripts |
| **Complexity** | Single ops | Workflows | Guidelines | Validation |
| **User visible** | In chat | In chat | Implicit | Console |

## Choosing the Right Method

### For IdlerGear features:

1. **MCP Tools** - All data operations (tasks, notes, explorations, etc.)
2. **Slash Commands** - Session start (`/start`), complex workflows
3. **Rules** - Mandatory behaviors, forbidden patterns
4. **Hooks** - Blocking validation, context reminders

### General guidelines:

1. **Start with MCP tools** for data operations
2. **Add slash commands** for user-initiated workflows
3. **Add rules** for always-on guidance
4. **Add hooks** when you need to block or validate

## Examples

### Example 1: "Check project status"

**MCP approach**: Claude calls `context_show` tool directly

**Slash command approach**: User types `/status`, Claude runs multiple commands and formats output

**Better choice**: MCP for simple checks, slash command for formatted reports

### Example 2: "Don't use console.log for debugging"

**Rule approach**: Add to rules: "Never use console.log for debugging, use the logger"

**Hook approach**: Block writes containing console.log

**Better choice**: Rule for guidance, hook if you need enforcement

### Example 3: "Create task for every bug"

**MCP approach**: Claude calls `task_create` when it finds bugs

**Rule approach**: Rule says "You MUST create a task for every bug"

**Better choice**: Both - rule reminds Claude, MCP tool makes it easy

## See Also

- [[MCP Server]] - Full MCP tool documentation
- [[Commands Reference]] - CLI commands
- [[Getting Started]] - Initial setup
