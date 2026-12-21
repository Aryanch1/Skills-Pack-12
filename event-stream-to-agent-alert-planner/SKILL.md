---
name: Event Stream To Agent Alert Planner
description: "Plans turning event streams into agent alerts: which events matter, thresholds, deduplication, and quiet hours."
author: Aryanmouli Cherupalli
---

# Event Stream To Agent Alert Planner

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Plans turning event streams into agent alerts: which events matter, thresholds, deduplication, and quiet hours.

## How to trigger this skill

**Command style**

- `/event-stream-to-agent-alert-planner`
- `/event-stream-to-agent-alert-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Event Stream To Agent Alert Planner for this"
- "Plans turning event streams into agent alerts: which events matter, thresholds, deduplication, and quiet hours."
- "Run /event-stream-to-agent-alert-planner on my details"

**Help style** - hear what this skill does without running it:

- `/event-stream-to-agent-alert-planner help`
- "What does /event-stream-to-agent-alert-planner do?"
- "Explain the Event Stream To Agent Alert Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. events available
2. actions alerts should trigger
3. who receives alerts

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Pick events that change a decision, ignore vanity events.
2. Set thresholds with counts and time windows, not single spikes.
3. Deduplicate repeat alerts into one thread with updates.
4. Respect quiet hours except for named emergency events.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EVENT STREAM TO AGENT ALERT PLANNER RESULT
Events that matter: <...>
Thresholds: <...>
Deduplication rules: <...>
Quiet hours and emergencies: <...>
```

## Honesty rules

- An alert nobody acts on must be removed, not sent louder.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Ecommerce events for orders, refunds, stock, and failed payments, owner wants fewer pings.

Output:

```
EVENT STREAM TO AGENT ALERT PLANNER RESULT
Events that matter: Failed payments, stock under threshold, refund spikes
Thresholds: Three failed payments in an hour, stock under ten units
Deduplication rules: Repeat stock alerts merge into one daily digest
Quiet hours and emergencies: Quiet overnight except payment system down
```
