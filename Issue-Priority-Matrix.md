# Issue Priority Matrix

This page ranks all open issues by **Priority**, **Dependency** (how many issues depend on it), **Difficulty**, and **Centrality to Purpose** (how core it is to IdlerGear's mission).

**Scoring:** 1-5 scale (5 = highest priority/most central/most difficult/most dependencies)

## Composite Score Rankings

| Rank | Issue | Title | Priority | Deps | Difficulty | Centrality | **Score** |
|------|-------|-------|----------|------|------------|------------|-----------|
| 1 | #94 | AI Assistant Adoption | 5 | 4 | 3 | 5 | **17** |
| 2 | #79 | Sync commands for GitHub | 5 | 4 | 4 | 4 | **17** |
| 3 | #55 | Filesystem schema | 5 | 5 | 3 | 4 | **17** |
| 4 | #18 | Local issue tracker | 5 | 4 | 4 | 4 | **17** |
| 5 | #66 | Unified daemon architecture | 4 | 4 | 4 | 4 | **16** |
| 6 | #101 | Cross-type search | 4 | 2 | 2 | 5 | **13** |
| 7 | #102 | Health check command | 4 | 1 | 2 | 4 | **11** |
| 8 | #95 | Proactive Claude behavior | 4 | 2 | 3 | 5 | **14** |
| 9 | #91 | Slash commands for Claude | 4 | 2 | 2 | 4 | **12** |
| 10 | #100 | Pluggable language support | 3 | 4 | 3 | 3 | **13** |

---

## Tier 1: Foundation (Do First)

These issues are either dependencies for many others or core to the mission.

| # | Title | Why First |
|---|-------|-----------|
| **#94** | AI Assistant Adoption | **THE CORE PROBLEM** - Getting AI to use IdlerGear is the entire point |
| **#55** | Filesystem schema | Foundation for all storage - other issues assume this exists |
| **#18** | Local issue tracker | Prerequisite for offline work and sync |
| **#79** | Sync commands | Completes the GitHub integration story |

### #94 - AI Adoption (Start Here)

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
| #66 | Daemon architecture | High | High | Enables multi-agent coordination |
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
#55 (Filesystem Schema)
 └── #18 (Local Tracker)
      └── #79 (Sync Commands)
           ├── #87 (Wiki Init)
           └── #88 (Wiki Branch)

#66 (Daemon)
 ├── #75 (Multi-Instance)
 └── #80 (Event Bus)

#100 (Pluggable Languages)
 ├── #98 (Dev Env Setup)
 │    └── #99 (MCP Env Tool)
 └── #97 (Test Management)

#94 (AI Adoption) ← START HERE
 └── #95 (Proactive Claude)
```

---

## Recommended Execution Order

### Phase 1: Validate Core Value (1-2 weeks)
1. **#94** - AI Adoption research and testing
2. **#101** - Search command (quick win)
3. **#102** - Check command (quick win)

### Phase 2: Foundation (2-3 weeks)
4. **#55** - Filesystem schema
5. **#18** - Local issue tracker
6. **#79** - Sync commands

### Phase 3: Multi-Agent (2 weeks)
7. **#66** - Daemon architecture
8. **#75** - Multi-instance coordination

### Phase 4: UX (ongoing)
9. **#91** - Slash commands
10. **#95** - Proactive Claude
11. **#103** - Import command

### Phase 5: Language Support (if needed)
12. **#100** → **#98** → **#99** → **#97**

---

## Quick Wins (Can Do Anytime)

| # | Title | Effort | Impact |
|---|-------|--------|--------|
| #101 | Search command | 2-4 hours | High |
| #102 | Check command | 2-4 hours | Medium |
| #104 | Export command | 2-4 hours | Medium |
| #105 | Stats command | 2-4 hours | Medium |
| #88 | Wiki master branch | 1 hour | Low |
| #89 | Wiki footer | 30 min | Low |
| #90 | Wiki sidebar | 30 min | Low |

---

*Last updated: January 2026*
