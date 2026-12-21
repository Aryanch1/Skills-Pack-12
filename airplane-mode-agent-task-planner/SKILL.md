---
name: Airplane Mode Agent Task Planner
description: "Plans which agent tasks keep working offline on a phone, what queues for later, and what honestly cannot run."
author: Aryanmouli Cherupalli
---

# Airplane Mode Agent Task Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI and Private Mobile Workflows

Plans which agent tasks keep working offline on a phone, what queues for later, and what honestly cannot run.

## How to trigger this skill

**Command style**

- `/airplane-mode-agent-task-planner`
- `/airplane-mode-agent-task-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Airplane Mode Agent Task Planner for this"
- "Plans which agent tasks keep working offline on a phone, what queues for later, and what honestly cannot run."
- "Run /airplane-mode-agent-task-planner on my details"

**Help style** - hear what this skill does without running it:

- `/airplane-mode-agent-task-planner help`
- "What does /airplane-mode-agent-task-planner do?"
- "Explain the Airplane Mode Agent Task Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks the agent does
2. connectivity pattern
3. data stored on device

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sort tasks into works offline, queues for sync, and needs connection.
2. Pre download data offline tasks depend on, with size noted.
3. Design the queue: order, expiry, and conflict handling on reconnect.
4. Write honest offline messages instead of spinning loaders.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AIRPLANE MODE AGENT TASK PLANNER RESULT
Task sorting: <...>
Offline data pack: <...>
Sync queue design: <...>
Offline messages: <...>
```

## Honesty rules

- Never fake a result offline that needs live data; queue it and say so.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Travel assistant agent used on flights for itinerary, translation, and booking changes.

Output:

```
AIRPLANE MODE AGENT TASK PLANNER RESULT
Task sorting: Itinerary and translation offline, booking changes queue, live prices need connection
Offline data pack: Itinerary, maps for destination, phrase pack downloaded before flight
Sync queue design: Queued changes send in order on landing, conflicts flagged to user
Offline messages: Clear note that prices refresh after landing, no fake figures
```
