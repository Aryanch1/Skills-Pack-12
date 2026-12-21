---
name: Priority Tradeoff Explainer Planner
description: "Explains priority tradeoffs when everything is urgent: what slips, who is affected, and the honest cost of each order."
author: Aryanmouli Cherupalli
---

# Priority Tradeoff Explainer Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Explains priority tradeoffs when everything is urgent: what slips, who is affected, and the honest cost of each order.

## How to trigger this skill

**Command style**

- `/priority-tradeoff-explainer-planner`
- `/priority-tradeoff-explainer-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Priority Tradeoff Explainer Planner for this"
- "Explains priority tradeoffs when everything is urgent: what slips, who is affected, and the honest cost of each order."
- "Run /priority-tradeoff-explainer-planner on my details"

**Help style** - hear what this skill does without running it:

- `/priority-tradeoff-explainer-planner help`
- "What does /priority-tradeoff-explainer-planner do?"
- "Explain the Priority Tradeoff Explainer Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. competing tasks and deadlines
2. who waits on each
3. capacity available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. List tasks with deadline, effort, and who is blocked by each.
2. Show two or three orderings with what slips in each.
3. Name the human cost: who waits, who works late, what quality drops.
4. Recommend one ordering with the reason stated plainly.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PRIORITY TRADEOFF EXPLAINER PLANNER RESULT
Competing tasks: <...>
Ordering options: <...>
Cost of each order: <...>
Recommendation: <...>
```

## Honesty rules

- Never claim everything fits when capacity says otherwise; show the arithmetic.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Three client deliverables due same week, one designer, each needs two days.

Output:

```
PRIORITY TRADEOFF EXPLAINER PLANNER RESULT
Competing tasks: Three deliverables, two days each, six days of work in a five day week
Ordering options: Order by client deadline, by revenue, or by shortest first
Cost of each order: Deadline order delays smallest client by one day, revenue order risks a penalty
Recommendation: Deadline order, with the delayed client told today, not Friday
```
