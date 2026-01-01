# IdlerGear Roadmap

This page documents the planned features, design gaps, and implementation priorities for IdlerGear.

## Current Status

As of January 2026, IdlerGear has:
- **6 knowledge types** implemented (Tasks, Notes, Vision, Plans, References, Runs)
- **CLI** with all core commands
- **MCP Server** with 30+ tools
- **Local backend** fully functional
- **GitHub backend** for tasks (via Issues)
- **46 passing tests**

## Design Gap Analysis

The following gaps were identified by comparing DESIGN.md against the issue tracker:

### Gap 1: Cross-Knowledge-Type Search

**Issue:** [#101](https://github.com/marctjones/idlergear/issues/101)

DESIGN.md mentions `idlergear search "query"` but only `reference search` exists.

**Solution:** Add `idlergear search` command that searches across all knowledge types.

### Gap 2: Health Check Command

**Issue:** [#102](https://github.com/marctjones/idlergear/issues/102)

No way to verify IdlerGear setup is correct.

**Solution:** Add `idlergear check` command for setup verification and health monitoring.

### Gap 3: Migration/Import

**Issue:** [#103](https://github.com/marctjones/idlergear/issues/103)

No way to import existing project management data (TODO.md, GitHub Issues, etc.).

**Solution:** Add `idlergear import` command for migration from existing systems.

### Gap 4: Sync Architecture

**Issue:** [#79](https://github.com/marctjones/idlergear/issues/79) (updated with architecture details)

Bi-directional sync between local and GitHub needs clear architecture:
- `idlergear sync push` / `pull` / auto
- Conflict resolution strategies
- Sync state tracking

### Gap 5: Plan-Task Management

**Issue:** [#82](https://github.com/marctjones/idlergear/issues/82) (updated with details)

DESIGN.md shows `note → task → plan` flow but no commands for:
- Adding/removing tasks from plans
- Plan progress tracking
- Task-plan relationships

## Issue Dependencies

### Language Support Hierarchy

Issue #100 is the parent for pluggable language support:

```
#100 Pluggable language support
 ├── #98 Dev environment setup
 │    └── #99 MCP env activation tool
 └── #97 Test management defaults
```

### Related Issue Clusters

| Cluster | Issues | Focus |
|---------|--------|-------|
| **Sync** | #18, #79, #87, #88 | Local↔GitHub synchronization |
| **AI Assistants** | #23, #24, #93, #94, #95 | Multi-assistant support and adoption |
| **Wiki** | #17, #28, #87, #88, #89, #90 | GitHub Wiki integration |
| **Language** | #6, #7, #33, #97, #98, #99, #100 | Language-specific tooling |

## Priority Matrix

### High Priority (Core v1)

| Issue | Title | Reason |
|-------|-------|--------|
| #18 | Local issue tracker | Prerequisite for offline work |
| #55 | Filesystem schema | Foundation for all storage |
| #66 | Unified daemon | Multi-agent coordination |
| #79 | Sync commands | GitHub integration |

### Medium Priority (Essential Features)

| Issue | Title | Reason |
|-------|-------|--------|
| #101 | Search command | Core usability |
| #102 | Check command | Debugging and setup |
| #103 | Import command | Adoption ease |
| #91 | Slash commands | Claude Code UX |
| #94 | AI adoption | Getting AI to use IdlerGear |

### Lower Priority (Nice to Have)

| Issue | Title | Reason |
|-------|-------|--------|
| #15 | Interactive init | Polish |
| #33 | More language templates | Expansion |
| #83, #84 | Reference/task subtypes | Advanced features |

## Overlapping Issues to Consolidate

| Issues | Overlap | Resolution |
|--------|---------|------------|
| #23, #93 | Multi-assistant config | Consider merging |
| #49, #15 | Project initialization | #49 should absorb #15 |
| #38, #55 | Secrets storage | Coordinate implementation |

## Recently Added Issues

The following features were identified as missing and now have issues:

| Issue | Title | Description |
|-------|-------|-------------|
| #104 | Export command | Backup and data portability |
| #105 | Stats command | Project health metrics |
| #106 | Archive functionality | Archive items instead of delete |
| #107 | Template management | Customize templates after install |

---

*Last updated: January 2026*
