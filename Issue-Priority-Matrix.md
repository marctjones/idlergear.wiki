# Issue Priority Matrix

This page ranks all open issues by **Priority**, **Dependency** (how many issues depend on it), **Difficulty**, and **Centrality to Purpose** (how core it is to IdlerGear's mission).

**Scoring:** 1-5 scale (5 = highest priority/most central/most difficult/most dependencies)

## Composite Score Rankings

| Rank | Issue | Title | Priority | Deps | Difficulty | Centrality | **Score** |
|------|-------|-------|----------|------|------------|------------|-----------|
| 1 | #114 | Session persistence | 5 | 3 | 3 | 5 | **16** |
| 2 | #94 | AI Assistant Adoption | 5 | 4 | 3 | 5 | **17** |
| 3 | #79 | Sync commands for GitHub | 5 | 4 | 4 | 4 | **17** |
| 4 | #55 | Filesystem schema | 5 | 5 | 3 | 4 | **17** |
| 5 | #18 | Local issue tracker | 5 | 4 | 4 | 4 | **17** |
| 6 | #113 | Project status dashboard | 5 | 1 | 2 | 5 | **13** |
| 7 | #66 | Unified daemon architecture | 4 | 4 | 4 | 4 | **16** |
| 8 | #112 | Change monitoring (watch) | 4 | 2 | 4 | 4 | **14** |
| 9 | #116 | Wiki sync | 4 | 2 | 3 | 4 | **13** |
| 10 | #101 | Cross-type search | 4 | 2 | 2 | 5 | **13** |
| 11 | #102 | Health check command | 4 | 1 | 2 | 4 | **11** |
| 12 | #95 | Proactive Claude behavior | 4 | 2 | 3 | 5 | **14** |
| 13 | #91 | Slash commands for Claude | 4 | 2 | 2 | 4 | **12** |
| 14 | #115 | Release automation | 3 | 1 | 3 | 3 | **10** |
| 15 | #100 | Pluggable language support | 3 | 4 | 3 | 3 | **13** |

---

## Tier 1: Foundation (Do First)

These issues are either dependencies for many others or core to the mission.

| # | Title | Why First |
|---|-------|-----------|
| **#114** | Session persistence | **SESSION CONTINUITY** - Addresses #1 pain point (141x "continue where left off") |
| **#113** | Project status dashboard | **QUICK WIN** - Addresses #2 pain point (238x "what's the status") |
| **#94** | AI Assistant Adoption | **THE CORE PROBLEM** - Getting AI to use IdlerGear is the entire point |
| **#55** | Filesystem schema | Foundation for all storage - other issues assume this exists |
| **#18** | Local issue tracker | Prerequisite for offline work and sync |
| **#79** | Sync commands | Completes the GitHub integration story |

### #114 - Session Persistence (Start Here)

**Centrality: 5/5** - Directly addresses the most frequent user pain point: session continuity.

What to do:
1. `idlergear session save` - Capture current state
2. `idlergear session restore` - Load previous state into context
3. Auto-save on significant events
4. List/manage sessions

### #113 - Status Dashboard (Quick Win)

**Centrality: 5/5** - One-command project health snapshot.

What to do:
1. `idlergear status` - Single command showing tasks, notes, git status, runs
2. Human-readable output with color coding
3. Machine-readable JSON option

### #94 - AI Adoption

**Centrality: 5/5** - This IS the mission. IdlerGear only succeeds if AI actually uses it.

What to do:
1. Document current adoption patterns
2. Test what works (hooks, rules, slash commands)
3. Create integration tests that verify AI uses IdlerGear
4. Iterate on templates/rules until AI consistently uses IdlerGear

---

## Tier 2: Core Features

| # | Title | Priority | Difficulty | Notes |
|---|-------|----------|------------|-------|
| #112 | Watch command | High | High | Change monitoring with commit/doc prompts |
| #116 | Wiki sync | High | Medium | Syncs references to GitHub wiki (176x release requests) |
| #66 | Daemon architecture | High | High | Enables multi-agent coordination, watch continuous mode |
| #75 | Multi-instance coordination | High | High | Depends on #66 |
| #101 | Search command | High | Low | Quick win, high value |
| #102 | Check command | High | Low | Quick win, helps debugging |
| #82 | Plan-task linking | Medium | Medium | Completes knowledge model |

---

## Tier 3: UX Polish

| # | Title | Priority | Difficulty | Notes |
|---|-------|----------|------------|-------|
| #91 | Slash commands | Medium | Low | Better Claude UX |
| #103 | Import command | Medium | Medium | Eases adoption |
| #104 | Export command | Medium | Low | Backup and portability |
| #105 | Stats command | Medium | Low | Project health metrics |
| #106 | Archive functionality | Medium | Medium | Archive vs delete |
| #107 | Template management | Medium | Medium | Post-install customization |
| #95 | Proactive Claude | Medium | Medium | Depends on #94 learnings |
| #23 | agents command | Medium | Medium | AGENTS.md management |
| #24 | mcp-config command | Medium | Medium | MCP orchestration |

---

## Tier 4: Language/Project Setup

These form a dependency chain: #100 → #98 → #99 → #97

| # | Title | Priority | Difficulty | Notes |
|---|-------|----------|------------|-------|
| #100 | Pluggable languages | Medium | Medium | Parent issue |
| #98 | Dev environment setup | Medium | Medium | Uses #100 |
| #99 | MCP env activation | Medium | Low | Uses #98 |
| #97 | Test management | Medium | Medium | Uses #100 |
| #49 | Project wizard | Low | Large | Nice to have |

---

## Tier 5: GitHub/Wiki Integration

| # | Title | Priority | Difficulty | Notes |
|---|-------|----------|------------|-------|
| #87 | Auto-init wiki | Low | Low | Convenience |
| #88 | Wiki master branch | Low | Low | Bug fix |
| #89 | Wiki footer | Low | Low | Polish |
| #90 | Wiki sidebar | Low | Low | Polish |
| #17 | Init wiki pages | Low | Low | Documentation |
| #28 | Local wiki viewers | Low | Large | Out of scope? |

---

## Tier 6: Future/Defer

| # | Title | Why Defer |
|---|-------|-----------|
| #115 | Release automation | Nice to have, not core (tagged "later") |
| #86 | OpenTelemetry | Nice to have, not core |
| #80 | Event bus | Needs daemon first (#66) |
| #71 | Periodic reminders | Needs hooks infrastructure |
| #72 | Claude Code plugin | Different distribution model |
| #38 | Secrets management | Security scope creep |
| #30 | Issues API wrapper | gh CLI already does this |
| #33 | More language templates | Wait for #100 first |
| #60 | Default tool impls | Scope creep |

---

## Dependency Graph

```
#114 (Session) ← START HERE (addresses #1 pain point)
 └── standalone, no dependencies

#113 (Status) ← QUICK WIN
 └── standalone, no dependencies

#55 (Filesystem Schema)
 └── #18 (Local Tracker)
      └── #79 (Sync Commands)
           ├── #87 (Wiki Init)
           ├── #88 (Wiki Branch)
           └── #116 (Wiki Sync)

#66 (Daemon)
 ├── #75 (Multi-Instance)
 ├── #80 (Event Bus)
 └── #112 (Watch - continuous mode)

#112 (Watch)
 └── standalone for one-shot mode
 └── depends on #66 for continuous mode

#100 (Pluggable Languages)
 ├── #98 (Dev Env Setup)
 │    └── #99 (MCP Env Tool)
 └── #97 (Test Management)

#94 (AI Adoption)
 └── #95 (Proactive Claude)
```

---

## Recommended Execution Order

### Phase 1: Session & Status (Quick Wins)
1. **#113** - Status command (2-4 hours, high impact)
2. **#114** - Session persistence (addresses #1 pain point)
3. **#101** - Search command (quick win)
4. **#102** - Check command (quick win)

### Phase 2: AI Adoption & Foundation
5. **#94** - AI Adoption research and testing
6. **#55** - Filesystem schema
7. **#18** - Local issue tracker
8. **#79** - Sync commands

### Phase 3: Monitoring & Sync
9. **#112** - Watch command (one-shot mode first)
10. **#116** - Wiki sync
11. **#66** - Daemon architecture
12. **#75** - Multi-instance coordination
13. **#112** - Watch continuous mode (after daemon)

### Phase 4: UX (ongoing)
14. **#91** - Slash commands
15. **#95** - Proactive Claude
16. **#103** - Import command

### Phase 5: Language Support (if needed)
17. **#100** → **#98** → **#99** → **#97**

### Phase 6: Defer
18. **#115** - Release automation (when needed)

---

## Quick Wins (Can Do Anytime)

| # | Title | Effort | Impact |
|---|-------|--------|--------|
| #113 | Status command | 2-4 hours | **Very High** |
| #101 | Search command | 2-4 hours | High |
| #102 | Check command | 2-4 hours | Medium |
| #104 | Export command | 2-4 hours | Medium |
| #105 | Stats command | 2-4 hours | Medium |
| #88 | Wiki master branch | 1 hour | Low |
| #89 | Wiki footer | 30 min | Low |
| #90 | Wiki sidebar | 30 min | Low |

---

*Last updated: January 2026*
