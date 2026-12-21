---
name: Churn Signal Interview Planner
description: "Plans churn signal interviews: who to ask, questions that surface truth, and turning answers into fixes."
author: Aryanmouli Cherupalli
---

# Churn Signal Interview Planner

Author: Aryanmouli Cherupalli

Theme: Solo Founder Narrow Workflow Products

Plans churn signal interviews: who to ask, questions that surface truth, and turning answers into fixes.

## How to trigger this skill

**Command style**

- `/churn-signal-interview-planner`
- `/churn-signal-interview-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Churn Signal Interview Planner for this"
- "Plans churn signal interviews: who to ask, questions that surface truth, and turning answers into fixes."
- "Run /churn-signal-interview-planner on my details"

**Help style** - hear what this skill does without running it:

- `/churn-signal-interview-planner help`
- "What does /churn-signal-interview-planner do?"
- "Explain the Churn Signal Interview Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. churned or quiet users
2. product usage data
3. founder time available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pick recent churners and quiet accounts, not only loud critics.
2. Ask about the moment they decided, not feature wishlists.
3. Separate fixable product causes from fit and budget causes.
4. Rank fixes by how many accounts share the cause.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CHURN SIGNAL INTERVIEW PLANNER RESULT
Interviewee selection: <...>
Truth surfacing questions: <...>
Cause separation: <...>
Fix ranking: <...>
```

## Honesty rules

- Leading questions produce polite lies; ask about behavior and timing.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: SaaS with rising churn, usage data shows accounts going quiet in week three.

Output:

```
CHURN SIGNAL INTERVIEW PLANNER RESULT
Interviewee selection: Five recent churners, five quiet week three accounts
Truth surfacing questions: When did it stop being useful, what replaced it
Cause separation: Onboarding gap versus wrong fit versus budget cut
Fix ranking: Week three value gap fixed before new features
```
