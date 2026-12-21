---
name: Permission Aware Data View Planner
description: "Plans permission aware data views so agents only see rows and fields each user is allowed to see."
author: Aryanmouli Cherupalli
---

# Permission Aware Data View Planner

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Plans permission aware data views so agents only see rows and fields each user is allowed to see.

## How to trigger this skill

**Command style**

- `/permission-aware-data-view-planner`
- `/permission-aware-data-view-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Permission Aware Data View Planner for this"
- "Plans permission aware data views so agents only see rows and fields each user is allowed to see."
- "Run /permission-aware-data-view-planner on my details"

**Help style** - hear what this skill does without running it:

- `/permission-aware-data-view-planner help`
- "What does /permission-aware-data-view-planner do?"
- "Explain the Permission Aware Data View Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. user roles
2. data tables and fields
3. sensitive fields

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map roles to rows and fields, defaulting to no access.
2. Build views per role instead of filtering after retrieval.
3. Test with one account per role asking forbidden questions.
4. Log denied requests to spot probing or misconfiguration.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PERMISSION AWARE DATA VIEW PLANNER RESULT
Role access map: <...>
Views per role: <...>
Forbidden question tests: <...>
Denial logging: <...>
```

## Honesty rules

- Filtering after retrieval leaks through summaries; restrict at the view.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: HR agent answering from employee records, managers see their team, staff see only themselves.

Output:

```
PERMISSION AWARE DATA VIEW PLANNER RESULT
Role access map: Staff own record only, managers their team, HR all records
Views per role: Separate views exclude salary fields for staff and managers
Forbidden question tests: Staff account asking for a colleagues salary must be denied
Denial logging: Denied questions logged weekly for HR review
```
