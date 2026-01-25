# Knowledge Harvesting

**Extract insights, patterns, and lessons learned from completed sessions.**

⭐ **NEW in v0.8.0**

## Overview

Knowledge harvesting automatically analyzes completed sessions to extract:
- Tasks completed
- Focus areas (directories with most work)
- Tool usage patterns
- Success/failure indicators
- Session duration and efficiency

These insights help you understand productivity patterns and learn from past work.

## Commands

### Harvest Single Session

```bash
idlergear session harvest s042
```

Extract insights from a specific session.

**Output:**
```json
{
  "session_id": "s042",
  "branch": "main",
  "duration_minutes": 45,
  "insights": [
    {
      "type": "achievement",
      "content": "Completed 3 task(s)",
      "tasks": ["#123", "#124", "#125"]
    },
    {
      "type": "focus_area",
      "content": "Primary work in src/api (5 files)",
      "directories": {"src/api": 5, "tests/": 2}
    },
    {
      "type": "tool_pattern",
      "content": "Primary tool: Edit (45/80 calls)",
      "tools": {"Edit": 45, "Read": 25, "Bash": 10}
    }
  ]
}
```

### Harvest Recent Sessions

```bash
idlergear session harvest --days 7
```

Harvest insights from last 7 days of sessions.

### Save as Note

```bash
idlergear session harvest s042 --save-note
```

Extract insights and automatically create a note with:
- Session ID
- Duration
- Formatted insights
- Tags: `session-harvest`, `insights`

Useful for building a knowledge base of session learnings.

### Identify Patterns

```bash
idlergear session harvest --days 30 --patterns
```

Analyze last 30 days to identify patterns:
- Success rate across sessions
- Common focus areas
- Tool preferences
- Average session duration

**Output:**
```json
{
  "patterns": [
    {
      "type": "focus_area",
      "description": "Most work in src/api (45 files)",
      "data": {"src/api": 45, "src/models": 22, "tests/": 18}
    },
    {
      "type": "tool_preference",
      "description": "Primary tool: Edit (450 calls)",
      "data": {"Edit": 450, "Read": 280, "Bash": 120}
    },
    {
      "type": "success_rate",
      "description": "Success rate: 85.0%",
      "data": {"successful": 17, "failed": 3, "rate": 85.0}
    },
    {
      "type": "session_duration",
      "description": "Average session: 38 minutes",
      "data": {"average_minutes": 38, "total_sessions": 20}
    }
  ],
  "total_sessions": 20,
  "time_period_days": 30
}
```

### Analyze Session Efficiency

```bash
idlergear session analyze s042
```

Deep analysis of a session's efficiency:
- Task completion rate
- File change patterns
- Tool usage efficiency
- Recommendations for improvement

## Insight Types

### 1. Achievement

Tasks completed during the session.

```json
{
  "type": "achievement",
  "content": "Completed 3 task(s)",
  "tasks": ["#123", "#124", "#125"]
}
```

### 2. Focus Area

Directories where most work happened.

```json
{
  "type": "focus_area",
  "content": "Primary work in src/api (5 files)",
  "directories": {"src/api": 5, "tests/": 2}
}
```

### 3. Tool Pattern

Most-used tools and their frequencies.

```json
{
  "type": "tool_pattern",
  "content": "Primary tool: Edit (45/80 calls)",
  "tools": {"Edit": 45, "Read": 25, "Bash": 10}
}
```

### 4. Success Pattern

Successful session completion.

```json
{
  "type": "success_pattern",
  "content": "Session completed successfully",
  "duration_minutes": 45
}
```

### 5. Learning

Session encountered difficulties (failed/incomplete).

```json
{
  "type": "learning",
  "content": "Session encountered difficulties",
  "note": "Review session for lessons learned"
}
```

### 6. Context

Current task being worked on.

```json
{
  "type": "context",
  "content": "Working on task #123",
  "task_id": 123
}
```

## Use Cases

### 1. Build Knowledge Base

```bash
# Harvest last month and save as notes
for session in $(idlergear session list --format json | jq -r '.[].session_id'); do
  idlergear session harvest $session --save-note
done
```

Creates notes you can search later:
```bash
idlergear note list --tag session-harvest
idlergear search "authentication"  # Finds session insights about auth
```

### 2. Weekly Retrospective

```bash
# Check last week's patterns
idlergear session harvest --days 7 --patterns
```

See:
- What areas you focused on
- Which tools you used most
- Success rate
- Average session length

### 3. Compare Approaches

```bash
# Harvest from different branches
idlergear session harvest --branch experiment-a --days 7 --patterns
idlergear session harvest --branch experiment-b --days 7 --patterns
```

Compare:
- Which approach was more productive
- Different tool usage patterns
- Success rates

### 4. Improve Workflow

```bash
# Analyze recent sessions for inefficiencies
idlergear session analyze s040
idlergear session analyze s041
idlergear session analyze s042
```

Look for:
- Long sessions (need breaks?)
- Low tool efficiency (too much reading?)
- Failed sessions (what went wrong?)

## Pattern Analysis

The `--patterns` flag aggregates data across multiple sessions:

**Focus Areas**: Shows directories with most activity
- Helps identify where you spend time
- Useful for project planning

**Tool Preferences**: Shows which tools you use most
- Edit-heavy = lots of writing
- Read-heavy = lots of research
- Bash-heavy = lots of testing/running

**Success Rate**: Percentage of successful sessions
- Track improvement over time
- Identify periods of difficulty

**Session Duration**: Average length of sessions
- Optimize work periods
- Plan break times

## Integration with Other Features

### Session Branching

Harvest insights from experimental branches:
```bash
idlergear session harvest --branch experiment-auth --save-note
```

Compare main vs experiment branches:
```bash
idlergear session harvest --branch main --days 7 --patterns
idlergear session harvest --branch experiment-auth --days 7 --patterns
```

### Tasks

Harvested achievements link to tasks:
```json
{
  "type": "achievement",
  "tasks": ["#123", "#124"]
}
```

View task details:
```bash
idlergear task show 123
```

### Notes

Save insights as notes for future reference:
```bash
idlergear session harvest s042 --save-note
```

Creates note with metadata:
- `session_id`: Which session
- `branch`: Which branch
- `session_duration`: How long
- Tags: `session-harvest`, `insights`

## Technical Details

**Source Data**: `.idlergear/sessions/{branch}/{session_id}.json`

Each session snapshot contains:
- `state`: working_files, current_task_id
- `outcome`: tasks_created, tasks_completed, tool_usage, status
- `duration_seconds`: Session length

**Harvester**: `src/idlergear/session_knowledge.py`
- `harvest_session()`: Extract from single session
- `harvest_recent_sessions()`: Extract from date range
- `identify_patterns()`: Aggregate patterns
- `save_as_note()`: Create notes from insights

## Best Practices

1. **Harvest regularly**: Weekly or after major milestones
2. **Save important insights as notes**: Build searchable knowledge base
3. **Compare branches**: Learn from experiments
4. **Track patterns over time**: See productivity trends
5. **Act on findings**: Adjust workflow based on insights

## See Also

- [[Session Branching]] - Create experimental branches
- [[Session Analytics]] - Detailed session statistics
- [[Session Management]] - Core session features
- [[Knowledge Types]] - All knowledge types including notes
