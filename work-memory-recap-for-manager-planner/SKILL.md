---
name: Work Memory Recap For Manager Planner
description: "Builds a manager recap from an agents work memory: outcomes, decisions needed, risks, and what was quietly handled."
author: Aryanmouli Cherupalli
---

# Work Memory Recap For Manager Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Builds a manager recap from an agents work memory: outcomes, decisions needed, risks, and what was quietly handled.

## How to trigger this skill

**Command style**

- `/work-memory-recap-for-manager-planner`
- `/work-memory-recap-for-manager-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Work Memory Recap For Manager Planner for this"
- "Builds a manager recap from an agents work memory: outcomes, decisions needed, risks, and what was quietly handled."
- "Run /work-memory-recap-for-manager-planner on my details"

**Help style** - hear what this skill does without running it:

- `/work-memory-recap-for-manager-planner help`
- "What does /work-memory-recap-for-manager-planner do?"
- "Explain the Work Memory Recap For Manager Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. work done in the period
2. open decisions
3. risks or delays

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Lead with outcomes, not activity: what changed for the business.
2. List decisions only the manager can make, each with options.
3. Name risks early with the date they become problems.
4. Close with handled quietly items in one compact line each.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WORK MEMORY RECAP FOR MANAGER PLANNER RESULT
Outcomes: <...>
Decisions needed: <...>
Risks with dates: <...>
Handled quietly: <...>
```

## Honesty rules

- Never pad a recap with activity that produced no outcome.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Week of agent handled support, scheduling, and vendor follow ups for a small agency owner.

Output:

```
WORK MEMORY RECAP FOR MANAGER PLANNER RESULT
Outcomes: Support backlog cleared, two vendor contracts renewed, calendar conflicts resolved
Decisions needed: Approve new support hire or extend contractor, options listed
Risks with dates: Renewal deadline in 12 days becomes a price rise after that
Handled quietly: Rescheduled three meetings, chased two invoices, updated client records
```
