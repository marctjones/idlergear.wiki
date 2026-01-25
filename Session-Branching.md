# Session Branching

**Git-like branching for experimental work without losing main session state.**

⭐ **NEW in v0.8.0**

## Overview

Session branching allows you to create experimental branches to try different implementation approaches, compare solutions, and learn from failed experiments—all without risking your main work.

## Key Concepts

- **Main branch**: Default session branch where stable work lives
- **Experiment branches**: Try new approaches without affecting main
- **Merge**: Bring successful experiments back to main
- **Abandon**: Discard failed experiments with documentation

## Commands

### Create Branch

```bash
idlergear session branch experiment-auth --purpose "Try OAuth2 implementation"
```

Creates a new session branch from the latest session in the current branch.

**Options:**
- `--from-session SESSION_ID`: Branch from specific session (default: latest)
- `--from-branch BRANCH`: Branch from different branch (default: current)
- `--purpose TEXT`: Description of why this branch was created

### Switch Branch

```bash
idlergear session checkout experiment-auth
```

Switch to a different branch. All new sessions will be created in this branch.

### List Branches

```bash
idlergear session branches
```

Shows all session branches with:
- Branch name
- Number of sessions
- Latest session ID
- Created date
- Forked from (parent)
- Status (active/merged/abandoned)

### Compare Branches

```bash
idlergear session diff experiment-auth main
```

Compare two branches to see:
- Number of sessions in each
- Total duration
- Files modified in each
- Tasks created in each
- Common files vs unique files

### Merge Branch

```bash
idlergear session merge experiment-auth main
```

Merge successful experiment into target branch (usually main). This:
1. Creates new session in target with source branch's latest state
2. Marks source branch as "merged"
3. Preserves history for future reference

### Abandon Branch

```bash
idlergear session abandon experiment-auth --reason "Approach failed, complexity too high"
```

Mark an experiment as abandoned with reason. This:
1. Updates branch status to "abandoned"
2. Records reason for future reference
3. Switches to main branch if currently on abandoned branch

### Delete Branch

```bash
idlergear session delete-branch experiment-auth
```

Permanently delete a branch and its sessions. Requires branch to be merged or abandoned first (use `--force` to override).

## Use Cases

### 1. Try Different Implementation Approaches

```bash
# Create branches for two different approaches
idlergear session branch approach-a --purpose "Use Redux for state"
idlergear session checkout approach-a
# ... work on approach-a ...

idlergear session checkout main
idlergear session branch approach-b --purpose "Use Context API for state"
idlergear session checkout approach-b
# ... work on approach-b ...

# Compare results
idlergear session diff approach-a approach-b

# Merge winner
idlergear session merge approach-b main

# Document loser
idlergear session abandon approach-a --reason "Context API simpler, Redux overkill"
```

### 2. Risky Refactoring

```bash
# Branch before major refactoring
idlergear session branch refactor-auth --purpose "Refactor to microservices"

# Do risky work
# ...

# If successful
idlergear session merge refactor-auth main

# If failed
idlergear session abandon refactor-auth --reason "Too much coupling, need prep work"
idlergear session checkout main
```

### 3. Learning Experiments

```bash
# Try new technology/library
idlergear session branch experiment-graphql --purpose "Evaluate GraphQL vs REST"

# Implement and evaluate
# ...

# Document findings
idlergear note create "GraphQL pros: ... cons: ..." --tag experiment
idlergear session abandon experiment-graphql --reason "Sticking with REST for now, documented findings"
```

## Branch Metadata

Each branch stores:
- **name**: Branch identifier
- **created**: Timestamp
- **forked_from**: Parent session (e.g., "main/s042")
- **status**: `active`, `merged`, or `abandoned`
- **purpose**: Why this branch was created
- **outcome**: Result (set on merge/abandon)
- **merged_at/abandoned_at**: Timestamp of completion

Metadata stored in `.idlergear/sessions/{branch}/branch.json`

## Session Parent Tracking

Sessions track their parent:
```json
{
  "session_id": "s001",
  "branch": "experiment-auth",
  "parent": "main/s042",
  "timestamp": "2026-01-25T10:30:00",
  ...
}
```

This enables:
- Full session lineage tracking
- Understanding experiment origins
- Branch comparison with common ancestors

## Best Practices

1. **Name branches descriptively**: `experiment-oauth2` not `test1`
2. **Always add purpose**: Helps future you understand why
3. **Merge or abandon promptly**: Don't leave stale active branches
4. **Document failures**: Use `--reason` to capture learnings
5. **Use for risky changes**: If you might need to revert, branch first

## Integration with Knowledge Harvesting

Session branching works seamlessly with [[Knowledge Harvesting]]:

```bash
# Harvest insights from experiment
idlergear session harvest --branch experiment-auth --save-note

# Compare patterns across branches
idlergear session analyze --branch main
idlergear session analyze --branch experiment-auth
```

## Technical Details

**Storage**: `.idlergear/sessions/{branch}/`
- `branch.json`: Branch metadata
- `s001.json`, `s002.json`, etc.: Session snapshots

**Index**: `.idlergear/sessions/index.json` tracks all branches and current branch

**Session IDs**: Each branch has its own numbering (s001, s002, ...) independent of other branches

## See Also

- [[Knowledge Harvesting]] - Extract insights from branch sessions
- [[Session Analytics]] - Compare branch productivity
- [[Session Management]] - Core session features
