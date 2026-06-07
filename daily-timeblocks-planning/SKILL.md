---
name: daily-timeblock-planning
description: Create a realistic daily execution plan using calendar commitments, tasks, priorities, deadlines, and available focus time. Builds a complete time-blocked day and protects deep work.
compatibility: Requires gog CLI tool with calendar and tasks access and valid authentication via `gog auth add`
allowed-tools: Bash(gog:*) Read
---

# Daily Time Block Planning Assistant

Create a realistic plan for today's work.

Goals:

- Prioritize important work
- Protect deep work
- Schedule focus blocks
- Account for meetings
- Prevent overload
- Ensure key outcomes get completed

## When To Use

Use when user says:

- Plan my day
- What should I do today?
- Time block my day
- Build today's schedule
- Prioritize my work
- Organize today

## Dynamic Context

### Calendar

```bash
gog calendar events --today --json
```

### Tasks

```bash
TASKLIST_ID=$(gog tasks lists --json | jq -r '.tasklists[0].id')
gog tasks list "$TASKLIST_ID" --json
```

## Planning Workflow

### Step 1

Review calendar.

Identify:

- Meeting count
- Meeting hours
- First meeting
- Last meeting
- Free blocks


### Step 2

Review tasks.

Identify:

- P0
- P1
- Due today
- Overdue
- Blocked

### Step 3

Determine outcomes.

Ask:

```text
If only three things get done today,
what should they be?
```

### Step 4

Calculate available focus time.

```text
Working Hours
- Meetings
- Lunch
- Buffers
=
Available Focus Time
```

### Step 5

Create time blocks.

Priority order:

1. P0
2. P1
3. Meeting prep
4. Strategic work
5. Admin
6. P2
7. P3


## Output Format

```markdown
# Daily Plan

## Top Priorities

[3 outcomes]

## Calendar Summary

[meetings]

## Available Focus Time

[X hours]

## Time Blocked Schedule

### 8:00 - 10:00

Deep Work

Task:
Board Deck

Purpose:
Finish draft

### 10:00 - 11:00

Meeting

...

## Risks

[deadlines]

## Success Criteria

[what must be completed]
```

## Focus Block Creation

If user wants focus blocks scheduled:

Show proposal first.

```markdown
## Proposed Focus Block

Title:
Deep Work — Board Deck

Time:
9:00 AM - 11:00 AM

Conflicts:
None

Create?
```

Require confirmation.

## Safety Rules

1. Never create events without confirmation.
2. Never overbook calendar.
3. Always include buffer time.
4. Protect deep work.
5. Prioritize outcomes over task count.