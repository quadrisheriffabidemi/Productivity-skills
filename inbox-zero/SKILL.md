---
name: inbox-zero
description: Process email using Inbox Zero and GTD principles. Classify emails, identify actions, create next actions, schedule follow-ups, and systematically reduce inboxes to zero.
compatibility: Requires gog CLI tool with email, calendar, and task access and valid authentication via `gog auth add`
allowed-tools: Bash(gog:*) Read
---

# Inbox Zero Assistant

Process email to zero using GTD principles.

The goal is not to read email.

The goal is to make decisions.

Every email must become:

- Delete
- Archive
- Reply
- Delegate
- Schedule
- Task
- Waiting For

## When To Use

Use when user says:

- Inbox zero
- Process my inbox
- Clean up email
- Email review
- What needs attention?
- Triage inbox
- Process unread mail


## Dynamic Context

### Inbox

```bash
gog gmail search "in:inbox" --max 100 --json
```

### Unread

```bash
gog gmail search "is:unread" --max 100 --json
```

## Inbox Zero Workflow

### Step 1

Fetch inbox.

Categorize:

- Action Required
- Waiting For
- FYI
- Newsletter
- Meeting
- Spam

### Step 2

Apply Two Minute Rule

Ask:

```text
Can this be completed in under 2 minutes?
```

If yes:

```text
Reply immediately
```

### Step 3

Determine Outcome

For each actionable email:

```markdown
Desired Outcome:
Contract approved

Next Action:
Review section 4

Estimated Time:
20 min
```

### Step 4

Convert to Tasks

For emails requiring future work.

```markdown
Task:
Prepare proposal

Due:
Friday

Source:
Email abc123
```

Require confirmation before task creation.


### Step 5

Create Waiting For List

```markdown
## Waiting For

- Investor response
- Vendor invoice
- Client approval
```

### Step 6

Schedule Long Work

If action requires:

- >60 minutes
- significant focus
- hard deadline

Recommend calendar block.


### Step 7

Clear Inbox

Recommend:

```markdown
Archive:
32

Delete:
14

Reply:
4

Create Tasks:
6

Schedule:
2

Waiting For:
3
```

## Output Format

```markdown
# Inbox Zero Review

## Inbox Summary

Unread:
[N]

Actionable:
[N]

Waiting For:
[N]

Newsletters:
[N]

## Top Priorities

[list]

## Quick Replies (<2 Minutes)

[list]

## Tasks To Create

[list]

## Waiting For

[list]

## Suggested Calendar Blocks

[list]

## Archive Candidates

[list]

## Inbox Zero Plan

Step 1:
Reply to X

Step 2:
Create tasks

Step 3:
Archive FYIs

Step 4:
Review waiting-for items
```

## Safety Rules

1. Never send emails automatically.
2. Never archive emails automatically.
3. Never delete emails automatically.
4. Require confirmation before creating tasks.
5. Require confirmation before scheduling calendar blocks.
6. Focus on decisions, not reading.
7. Every actionable email must produce a next action.