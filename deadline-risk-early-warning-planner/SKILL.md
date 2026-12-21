---
name: Deadline Risk Early Warning Planner
description: "Sets early warning signals for deadlines: leading indicators, check points, and escalation before the due date arrives."
author: Aryanmouli Cherupalli
---

# Deadline Risk Early Warning Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Sets early warning signals for deadlines: leading indicators, check points, and escalation before the due date arrives.

## How to trigger this skill

**Command style**

- `/deadline-risk-early-warning-planner`
- `/deadline-risk-early-warning-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Deadline Risk Early Warning Planner for this"
- "Sets early warning signals for deadlines: leading indicators, check points, and escalation before the due date arrives."
- "Run /deadline-risk-early-warning-planner on my details"

**Help style** - hear what this skill does without running it:

- `/deadline-risk-early-warning-planner help`
- "What does /deadline-risk-early-warning-planner do?"
- "Explain the Deadline Risk Early Warning Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the deadline and deliverable
2. dependencies
3. past slippage patterns

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Work backwards from the deadline to dated checkpoints.
2. Pick leading indicators visible early, not percent complete claims.
3. Set warning thresholds: what signal at what date triggers escalation.
4. Write the escalation message in advance so it is sent, not debated.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DEADLINE RISK EARLY WARNING PLANNER RESULT
Checkpoints: <...>
Leading indicators: <...>
Warning thresholds: <...>
Escalation message: <...>
```

## Honesty rules

- Percent complete is not evidence; warnings must rest on visible artifacts.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Product launch in six weeks depending on design, payments, and app review.

Output:

```
DEADLINE RISK EARLY WARNING PLANNER RESULT
Checkpoints: Design locked week two, payments tested week four, review submitted week five
Leading indicators: Approved screens count, test transactions passed, review build uploaded
Warning thresholds: Payments untested by week four triggers escalation same day
Escalation message: Prewritten note naming the slipping dependency and options
```
