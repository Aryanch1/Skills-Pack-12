---
name: Metric Definition Registry Planner
description: "Plans a metric definition registry so agents and humans compute the same number the same way every time."
author: Aryanmouli Cherupalli
---

# Metric Definition Registry Planner

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Plans a metric definition registry so agents and humans compute the same number the same way every time.

## How to trigger this skill

**Command style**

- `/metric-definition-registry-planner`
- `/metric-definition-registry-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Metric Definition Registry Planner for this"
- "Plans a metric definition registry so agents and humans compute the same number the same way every time."
- "Run /metric-definition-registry-planner on my details"

**Help style** - hear what this skill does without running it:

- `/metric-definition-registry-planner help`
- "What does /metric-definition-registry-planner do?"
- "Explain the Metric Definition Registry Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. metrics in use
2. where definitions disagree
3. who owns each metric

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write each metric definition with formula and exclusions.
2. Name one owner per metric who approves definition changes.
3. Version definitions so old reports stay explainable.
4. Point agents at the registry and ban improvised formulas.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
METRIC DEFINITION REGISTRY PLANNER RESULT
Metric definitions: <...>
Owners: <...>
Versioning rule: <...>
Agent usage rule: <...>
```

## Honesty rules

- Two definitions of one metric means the metric does not exist yet.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Team arguing over active users and revenue definitions across three dashboards.

Output:

```
METRIC DEFINITION REGISTRY PLANNER RESULT
Metric definitions: Active user and revenue formulas written with exclusions
Owners: Product owns active users, finance owns revenue
Versioning rule: Definition changes dated, old reports keep old version note
Agent usage rule: Agents cite registry version with every metric answer
```
