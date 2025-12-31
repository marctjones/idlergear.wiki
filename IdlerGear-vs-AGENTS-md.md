# IdlerGear vs AGENTS.md

This page explains IdlerGear's architectural philosophy compared to the AGENTS.md/instruction file approach used by most AI coding assistants.

## The Two Approaches

### AGENTS.md Approach (File Conventions)

AI assistants like Claude Code, Copilot CLI, and Codex CLI use instruction files:

```markdown
# AGENTS.md

## Project Vision
Look for vision in docs/VISION.md

## Issue Tracking
We use GitHub Issues. Check the issue tracker for open tasks.
Label conventions: bug, enhancement, documentation...

## Build System
This project uses npm. Run `npm run build` to build.
The build output goes to dist/...

## Testing
Run `npm test` for unit tests. Integration tests are in tests/integration/...
```

**How it works:**
1. AI assistant loads AGENTS.md (or CLAUDE.md, GEMINI.md, etc.) at session start
2. Entire file is read into context
3. AI interprets natural language descriptions
4. AI must re-read file when context refreshes
5. Multiple files may need to be read (docs/VISION.md, etc.)

### IdlerGear Approach (Structured API)

IdlerGear provides a command-based API with structured data:

```bash
idlergear vision show          # Returns vision, wherever stored
idlergear task list            # Returns tasks with status, labels
idlergear config get build.tool # Returns "npm"
```

**How it works:**
1. AI assistant calls IdlerGear command when it needs information
2. Returns structured, targeted response
3. No interpretation needed - data format is consistent
4. Information is always current (not stale file content)
5. AI can also store new information via API

## Efficiency Comparison

| Aspect | AGENTS.md | IdlerGear |
|--------|-----------|-----------|
| **Token cost** | Full file read every session | Targeted query, minimal tokens |
| **Data freshness** | Stale until file edited | Always current |
| **Structure** | Natural language, varies | Structured, consistent |
| **Interpretation** | AI must parse prose | No interpretation needed |
| **Write capability** | Manual file edits | `idlergear note create`, etc. |
| **Multi-session** | Re-read everything | Query only what's needed |
| **Consistency** | Depends on authoring | Enforced by schema |

### Token Efficiency Example

**AGENTS.md approach** - Getting project build info:
```
Read AGENTS.md (2000 tokens)
Parse natural language to find build section
Maybe read additional files mentioned
Total: 2000-5000 tokens
```

**IdlerGear approach** - Same information:
```
idlergear config get build
Returns: {"tool": "npm", "command": "npm run build", "output": "dist/"}
Total: ~50 tokens
```

**40-100x more efficient per query.**

### Cumulative Impact

In a typical development session:
- 10-20 context refreshes
- Each refresh re-reads AGENTS.md
- Total: 20,000-100,000 tokens on instruction files alone

With IdlerGear:
- Query only when needed
- Cached responses where appropriate
- Total: 500-2,000 tokens for same information

## Compatibility, Not Competition

IdlerGear is **compatible with** AGENTS.md, not a replacement:

```markdown
# AGENTS.md

## Knowledge Management
This project uses IdlerGear for knowledge management.
- Get vision: `idlergear vision show`
- List tasks: `idlergear task list`
- Check build: `idlergear config get build`
- Add notes: `idlergear note create "..."`

Use IdlerGear commands rather than searching for files.
```

This gives you:
1. **Minimal AGENTS.md** - Just references IdlerGear
2. **Structured data** - IdlerGear provides consistent formats
3. **Read AND write** - AI can update knowledge, not just read
4. **Backend flexibility** - Same commands, different storage

## The Adoption Challenge

The main challenge: **Getting AI assistants to actually use IdlerGear.**

### Current State

AI assistants are trained on:
- Reading files
- Parsing documentation
- Pattern matching in prose

They are NOT trained on:
- Using structured APIs for knowledge
- Storing discoveries for future sessions
- Preferring API calls over file reads

### Strategies for Adoption

1. **Instruction file training** - CLAUDE.md tells AI to use IdlerGear
2. **MCP integration** - Native tool protocol, appears as built-in
3. **Slash commands** - User-triggered workflows that use IdlerGear
4. **Fine-tuning** - Train models on IdlerGear usage patterns

### The Bidirectional Problem

Getting AI to **read** from IdlerGear is easier than getting it to **write**:

| Direction | Challenge | Solution |
|-----------|-----------|----------|
| **Read** | AI prefers file search | MCP tools appear as native |
| **Write** | AI doesn't "think" to store | Hooks, slash commands, training |

For example, when an AI discovers "this API requires auth header":
- **Current behavior**: Mentions in chat, forgotten next session
- **Desired behavior**: `idlergear note create "API requires auth header"`

### Potential Solutions

1. **Hooks** - Post-tool hooks that prompt "should this be saved?"
2. **Slash commands** - `/ig-note` captures current discovery
3. **Session end hooks** - Prompt to save session learnings
4. **Model fine-tuning** - Train on IdlerGear usage patterns
5. **Explicit prompting** - CLAUDE.md instructions to store discoveries

## The Vision

**AGENTS.md tells AI what to do. IdlerGear tells AI what it knows.**

```
AGENTS.md: "We use GitHub Issues for tracking"
           (AI must interpret, search, figure out)

IdlerGear: idlergear task list --status=open
           (AI gets structured list immediately)
```

The goal is a virtuous cycle:
1. AI queries IdlerGear for information
2. AI stores discoveries in IdlerGear
3. Future AI sessions benefit from past sessions
4. Knowledge accumulates, doesn't reset

## Future: LLM Fine-Tuning

IdlerGear's structured API makes it a good candidate for fine-tuning:

```python
# Training data format
{
  "context": "User asks about project issues",
  "action": "idlergear task list",
  "reasoning": "IdlerGear provides structured task data"
}

{
  "context": "Discovered that API requires authentication",
  "action": "idlergear note create 'API requires auth header'",
  "reasoning": "Store discovery for future sessions"
}
```

A model fine-tuned on IdlerGear patterns would:
- Naturally query IdlerGear for project context
- Store discoveries without explicit prompting
- Prefer structured API over file parsing
- Build up project knowledge over time

## See Also

- [[Architecture]] - System design
- [[MCP Server]] - Tool protocol integration
- [[Slash Commands]] - User-triggered workflows
- [[AI Assistant Comparison]] - Assistant capabilities

## References

- [AGENTS.md Specification](https://github.com/anthropics/agents-md)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Fine-tuning for Tool Use](https://platform.openai.com/docs/guides/fine-tuning)
