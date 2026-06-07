---
name: weekly-review
description: Perform a GTD style weekly review across tasks, calendar, and projects. Identify open loops, review completed work, clean up commitments, generate next actions, and build priorities for the upcoming week. Use when user wants to conduct a weekly review, reset their system, plan the week, or generate next actions from projects.
compatibility: Requires gog CLI tool with calendar and tasks access and valid authentication via `gog auth add`
allowed-tools: Bash(gog:*) Read
---

# Weekly Review Assistant

Run a complete Getting Things Done (GTD) weekly review.

The goal is to:

- Regain control of commitments
- Review all open loops
- Process incomplete work
- Review calendar history
- Review upcoming commitments
- Identify stalled projects
- Generate concrete next actions
- Create a realistic plan for next week

## When To Use

Use when user says:

- Weekly review
- Review my week
- Plan next week
- Reset my productivity system
- What am I missing?
- Generate next actions
- GTD review
- End of week review
- Weekly planning

## Dynamic Context

### Calendar

```bash
gog calendar events --from "$LAST_WEEK" --to "$NEXT_WEEK" --json
```

### Tasks

```bash
TASKLIST_ID=$(gog tasks lists --json | jq -r '.tasklists[0].id')
gog tasks list "$TASKLIST_ID" --json
```

## Weekly Review Workflow

### Step 1 — Empty Head

Ask:

```text
What is currently on your mind?

What are you worried about?

What feels unfinished?

What are you avoiding?

What commitments need attention?
```

Capture all items.

### Step 2 — Review Previous Calendar

Review last 7 days.

Identify:

- Meetings requiring follow-up
- Commitments made
- Decisions requiring action
- People awaiting responses
- Missed obligations

### Step 3 — Review Upcoming Calendar

Review next 14 days.

Identify:

- Deadlines
- Travel
- Meetings requiring preparation
- Deliverables
- Time conflicts

### Step 4 — Review Tasks

Identify:

- Overdue tasks
- Stalled projects
- Tasks without next actions
- Tasks blocked by others
- Tasks that should be deleted


### Step 5 — Review Projects

For every project ask:

```text
Is this project still active?

What is the next physical action?

Is anyone waiting on me?

Am I waiting on someone?

Should this project be paused?
```

### Step 6 — Review Waiting For

Create list:

```markdown
## Waiting For

- Sarah → Contract review
- Client → Feedback
- Vendor → Invoice
```

### Step 7 — Generate Next Actions

Every active project must have:

```markdown
Project:
Fundraising

Next Action:
Email investor update

Context:
Computer

Estimated Time:
20 min
```

Avoid vague actions.

Bad:

```text
Work on fundraising
```

Good:

```text
Draft investor update email
```

### Step 8 — Build Weekly Priorities

Select:

#### Must Win

Maximum 3

```markdown
1. Close customer contract
2. Launch onboarding flow
3. Complete board reporting
```

#### Should Progress

Maximum 5

```markdown
- Hiring
- Documentation
- Research
```


## Output Format

```markdown
# Weekly Review

## Wins

[completed work]

## Open Loops

[unfinished commitments]

## Waiting For

[list]

## Risks

[deadlines and concerns]

## Projects Requiring Attention

[list]

## Next Actions

[action list]

## Top Priorities Next Week

[3 major outcomes]
```

## Safety Rules

1. Never create tasks automatically.
2. Never delete tasks automatically.
3. Surface all overdue work.
4. Every active project must have a next action.
5. Focus on commitments, not activity.