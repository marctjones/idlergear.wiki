# Knowledge Types

IdlerGear manages 6 types of project knowledge.

## Core Types

### 1. Tasks
Things that need to be done. Have a lifecycle (open → closed). Can be prioritized and labeled.

```bash
idlergear task create "Fix parser bug"
idlergear task list
idlergear task show 1
idlergear task close 1
```

**Storage:** `.idlergear/tasks/`
**GitHub Sync:** Issues

### 2. Notes
Quick capture - the post-it note. Flexible and unstructured. Use for:
- Quick observations you don't want to forget
- Explorations and open questions (`--tag explore`)
- Vague ideas to flesh out later (`--tag idea`)
- Discoveries that might become tasks or references later

```bash
idlergear note create "Parser quirk with compound words"
idlergear note create "Should we support Windows?" --tag explore
idlergear note create "What if we cached the AST?" --tag idea
idlergear note list
idlergear note list --tag idea
idlergear note promote 1 --to task
```

**Storage:** `.idlergear/notes/`
**GitHub Sync:** Issues with "note" label

### 3. Vision
The "why" - purpose, mission, long-term direction. Protected, rarely changes. Guides decisions across the project.

```bash
idlergear vision show
idlergear vision edit
```

**Storage:** `.idlergear/vision.md`
**GitHub Sync:** VISION.md file in repository

### 4. Plans
How to achieve a specific goal. Groups related tasks, defines sequence. More tactical than vision, more structured than notes.

```bash
idlergear plan create "auth-system" --title "Authentication System"
idlergear plan list
idlergear plan show auth-system
idlergear plan switch auth-system
```

**Storage:** `.idlergear/plans/`
**GitHub Sync:** GitHub Projects v2

### 5. References
Explanations of how things work - design decisions, technical docs, world knowledge. Persists long-term.

```bash
idlergear reference add "GGUF-Format" --body "..."
idlergear reference list
idlergear reference search "quantization"
```

**Storage:** `.idlergear/reference/`
**GitHub Sync:** GitHub Wiki pages

### 6. Runs
Results from executed processes. Logs, test results, script output. Queryable history of what happened.

```bash
idlergear run start ./train.sh --name training
idlergear run status
idlergear run logs training --tail 50
idlergear run stop training
```

**Storage:** `.idlergear/runs/`
**GitHub Sync:** None (local only)

## Configuration

Not a knowledge type, but essential infrastructure:

```bash
idlergear config set backend.task github
idlergear config get backend.task
```

**Storage:** `.idlergear/config.toml`

## Knowledge Flow

```
Quick thought → Note
                  ↓
    ┌─────────────┼─────────────┐
    ↓             ↓             ↓
  Task         Reference     (discard)
    ↓
  Plan (groups tasks)
```

Notes are the inbox. They get promoted to Tasks (actionable work), References (permanent documentation), or deleted when no longer relevant.

## Deferred Features

The following were considered but deferred to maintain focus on core project management:

| Feature | Reason for Deferral |
|---------|---------------------|
| Contexts (session state) | Solve adoption problem first |
| Resources (file registry) | Out of scope - use git |
| Codebase (git wrapper) | Out of scope - use git directly |
| Memory (preferences) | Can use References with tags |
| Sessions (save/restore) | Solve adoption problem first |
| Usage (token tracking) | Tangential to project management |

See [[Architecture]] for more details on the design decisions.
