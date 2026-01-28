# Roadmap

IdlerGear ships **quarterly releases** with major features. Each milestone delivers production-ready capabilities.

## Current Status: v0.7.51 (January 2027)

Latest release focuses on TUI performance and usability improvements.

## Release Timeline

| Milestone | Theme | Target | Status | Key Features |
|-----------|-------|--------|--------|--------------|
| **v0.5.11** ✅ | Plugin System Foundation | October 2026 | Released | LlamaIndex, Langfuse plugins, semantic search, observability |
| **v0.6.0** ✅ | File Registry Complete | November 2026 | Released | MCP interception, daemon integration, file annotations |
| **v0.7.51** ✅ | TUI & Performance | January 2027 | **CURRENT** | Lazy loading (5x faster), keyboard nav, GitHub issue display |
| **v0.8.0** 🎯 | File Intelligence | April 2027 | In Development | Plan Objects, automatic file annotations, workflow-aware context |
| **v0.9.0** 🤖 | Multi-Assistant | September 2027 | Planned | Multi-agent coordination, memory decay, AI observability |
| **v0.10.0** 💎 | Polish & Maturity | December 2027 | Planned | Pre-release maturity, 80%+ coverage, production validation |

**[View All Milestones](https://github.com/marctjones/idlergear/milestones)** | **[View Project Board](https://github.com/users/marctjones/projects/18)**

---

## v0.8.0 - File Intelligence (April 2027)

**Combined effort:** 9-12 weeks (Epics #385 + #384)

### Epic #385: Plan Objects (7 weeks)

Scale-flexible development tracking from micro (minutes) to macro (months).

**Why Critical:** Plans provide the "why" context that makes file annotations work automatically.

**Phases:**
1. ✅ Core Infrastructure (#386) - 1-2 weeks
2. ✅ Lifecycle Management (#387) - 1 week
3. 🎯 File-Plan Integration (#388) - 1-2 weeks ⭐ **Critical for annotations**
4. GitHub Sync (#389) - 1-2 weeks
5. AI Workflow Integration (#390) - 1 week
6. Hierarchical Plans (#391) - 1 week

**Deliverables:**
- Plan Objects API (CLI + MCP tools)
- File-plan linking with automatic status propagation
- Ephemeral plans for AI workflow visibility
- Optional GitHub Milestone/Project sync
- Hierarchical plans for large initiatives

### Epic #384: File Annotation Strategy (5-7 weeks)

Systematic approach to file annotations with token-efficient creation and maintenance.

**Dependencies:** Requires Epic #385 Phases 1-3

**Deliverables:**
- Automatic annotation triggers from plan events
- Bulk annotation updates via plan transitions
- Data file version validation
- Token savings metrics (93% savings target)
- AI rules for annotation usage

---

## v0.9.0 - Multi-Assistant & Collaboration (September 2027)

**Duration:** 23 weeks (17 original + 7 AI observability)

### Key Features

**Multi-Agent Coordination:**
- Real-time session monitoring across assistants
- Daemon-based message broadcasting
- Command queuing for asynchronous work
- Graceful degradation when offline

**AI Observability:**
- TUI View 6: Real-time AI activity monitor
- Current activity, planned next steps, uncertainties
- Intervention controls (pause, inject context, answer)
- Multi-agent conflict detection

**Intelligent Knowledge Management:**
- Memory decay with relevance scoring
- Knowledge gap detection (6 types)
- Context pollution detection
- Proactive suggestions

**Universal Assistant Framework:**
- SKILLS.md/AGENTS.md from single source
- Template system for 10+ assistants
- Token-efficient skill references

**Deliverables:**
- Daemon integration for multi-client coordination
- AI state reporting MCP tools
- TUI Views 1-6 (complete redesign)
- Relevance scoring and decay
- Knowledge gap detection engine
- Suggestion engine

**Milestone:** [v0.9.0 - Multi-Assistant & Collaboration](https://github.com/marctjones/idlergear/milestone/11)

---

## v0.10.0 - Polish & Maturity (December 2027)

**Duration:** 12+ weeks

### Key Features

**Production Readiness:**
- 80%+ test coverage
- Performance benchmarks
- Production validation
- Migration tools

**Integrations:**
- Jira backend
- Confluence backend
- Enhanced GitHub tools

**Documentation:**
- Complete API reference
- AI training materials
- Video tutorials

**Path to v1.0:**
- Stability assessment
- Breaking change audit
- Upgrade guides

**Milestone:** [v0.10.0 - Polish & Maturity](https://github.com/marctjones/idlergear/milestone/12)

---

## Philosophy

**Ship features users can adopt immediately.** No waiting for "v1.0" to get value.

Every release delivers production-ready capabilities that work standalone but integrate with future features.

---

## Feature Status

See [Features Status](Features-Status.md) for detailed tracking of individual features.

## Integration Status

See [Integration Status](Integration-Status.md) for AI assistant integration progress.
