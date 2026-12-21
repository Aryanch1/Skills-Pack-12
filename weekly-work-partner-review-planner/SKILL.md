---
name: Weekly Work Partner Review Planner
description: "Plans a weekly review between a human and their agent work partner: wins, misses, rule changes, and next weeks focus."
author: Aryanmouli Cherupalli
---

# Weekly Work Partner Review Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Plans a weekly review between a human and their agent work partner: wins, misses, rule changes, and next weeks focus.

## How to trigger this skill

**Command style**

- `/weekly-work-partner-review-planner`
- `/weekly-work-partner-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Weekly Work Partner Review Planner for this"
- "Plans a weekly review between a human and their agent work partner: wins, misses, rule changes, and next weeks focus."
- "Run /weekly-work-partner-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/weekly-work-partner-review-planner help`
- "What does /weekly-work-partner-review-planner do?"
- "Explain the Weekly Work Partner Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the weeks outcomes
2. misses or annoyances
3. upcoming priorities

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Review outcomes against last weeks stated focus first.
2. Name misses with cause: unclear instruction, wrong data, or bad timing.
3. Turn each miss into one rule change the agent will follow.
4. Set next weeks focus in three lines maximum.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WEEKLY WORK PARTNER REVIEW PLANNER RESULT
Focus versus outcomes: <...>
Misses with causes: <...>
Rule changes: <...>
Next week focus: <...>
```

## Honesty rules

- Rule changes must be specific enough to test next week, not vague intentions.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Solo consultant reviewing a week of agent handled inbox, research, and scheduling.

Output:

```
WEEKLY WORK PARTNER REVIEW PLANNER RESULT
Focus versus outcomes: Focus was client delivery, inbox cleared daily, research delivered late once
Misses with causes: Research late because sources were not ranked, timing cause
Rule changes: Research tasks now confirm sources before starting
Next week focus: Two client deadlines, one proposal, inbox kept under control
```
