---
name: Agent SQL Question Safety Planner
description: "Plans safe natural language to SQL for agents: allowed tables, read only limits, row caps, and result checks."
author: Aryanmouli Cherupalli
---

# Agent SQL Question Safety Planner

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Plans safe natural language to SQL for agents: allowed tables, read only limits, row caps, and result checks.

## How to trigger this skill

**Command style**

- `/agent-sql-question-safety-planner`
- `/agent-sql-question-safety-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent SQL Question Safety Planner for this"
- "Plans safe natural language to SQL for agents: allowed tables, read only limits, row caps, and result checks."
- "Run /agent-sql-question-safety-planner on my details"

**Help style** - hear what this skill does without running it:

- `/agent-sql-question-safety-planner help`
- "What does /agent-sql-question-safety-planner do?"
- "Explain the Agent SQL Question Safety Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. database tables available
2. questions users ask
3. data that must stay hidden

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Allowlist tables and columns the agent may ever touch.
2. Force read only access with row and time limits on every query.
3. Require the agent to show its query logic in plain words with results.
4. Add sanity checks: totals, null counts, and date ranges verified.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT SQL QUESTION SAFETY PLANNER RESULT
Allowed data: <...>
Query limits: <...>
Plain word logic: <...>
Result sanity checks: <...>
```

## Honesty rules

- Never let an agent query production data with write access, even for convenience.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Sales team asking questions over orders and customers tables, payment details must stay hidden.

Output:

```
AGENT SQL QUESTION SAFETY PLANNER RESULT
Allowed data: Orders and customers summary columns only, payment fields excluded
Query limits: Read only, maximum 500 rows, 10 second timeout
Plain word logic: Each answer states filters and date range used
Result sanity checks: Row count and total compared against a known dashboard figure
```
