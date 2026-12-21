---
name: Battery Aware AI Task Scheduler Planner
description: "Schedules on device AI work around battery: heavy tasks on charger, light tasks anytime, user override respected."
author: Aryanmouli Cherupalli
---

# Battery Aware AI Task Scheduler Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI and Private Mobile Workflows

Schedules on device AI work around battery: heavy tasks on charger, light tasks anytime, user override respected.

## How to trigger this skill

**Command style**

- `/battery-aware-ai-task-scheduler-planner`
- `/battery-aware-ai-task-scheduler-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Battery Aware AI Task Scheduler Planner for this"
- "Schedules on device AI work around battery: heavy tasks on charger, light tasks anytime, user override respected."
- "Run /battery-aware-ai-task-scheduler-planner on my details"

**Help style** - hear what this skill does without running it:

- `/battery-aware-ai-task-scheduler-planner help`
- "What does /battery-aware-ai-task-scheduler-planner do?"
- "Explain the Battery Aware AI Task Scheduler Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. AI tasks and their weight
2. charging habits
3. deadlines for results

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Classify tasks by battery and heat cost with rough estimates.
2. Run heavy tasks while charging or above a battery threshold.
3. Batch small tasks to avoid waking the device repeatedly.
4. Always offer run now override with the cost stated.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BATTERY AWARE AI TASK SCHEDULER PLANNER RESULT
Task weight classes: <...>
Charging rules: <...>
Batching plan: <...>
Override design: <...>
```

## Honesty rules

- Battery saving that silently misses deadlines is a bug, not a feature.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Photo organizer app tagging thousands of photos with on device AI.

Output:

```
BATTERY AWARE AI TASK SCHEDULER PLANNER RESULT
Task weight classes: Tagging heavy, search light, face grouping heaviest
Charging rules: Heavy tagging runs on charger or above 70 percent battery
Batching plan: New photos tagged in batches of 100, not one by one
Override design: Run now button shows estimated battery cost before starting
```
