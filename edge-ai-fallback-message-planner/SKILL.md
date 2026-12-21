---
name: Edge AI Fallback Message Planner
description: "Writes fallback messages when on device AI cannot do a task: plain reason, what still works, and the next step."
author: Aryanmouli Cherupalli
---

# Edge AI Fallback Message Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI and Private Mobile Workflows

Writes fallback messages when on device AI cannot do a task: plain reason, what still works, and the next step.

## How to trigger this skill

**Command style**

- `/edge-ai-fallback-message-planner`
- `/edge-ai-fallback-message-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Edge AI Fallback Message Planner for this"
- "Writes fallback messages when on device AI cannot do a task: plain reason, what still works, and the next step."
- "Run /edge-ai-fallback-message-planner on my details"

**Help style** - hear what this skill does without running it:

- `/edge-ai-fallback-message-planner help`
- "What does /edge-ai-fallback-message-planner do?"
- "Explain the Edge AI Fallback Message Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. tasks that can fail on device
2. user skill level
3. support channels

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Name the real reason: storage, battery, model limit, or offline.
2. Say what still works so the app does not feel broken.
3. Give one next step the user can actually take.
4. Log failures locally so support sees patterns without private content.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EDGE AI FALLBACK MESSAGE PLANNER RESULT
Failure reasons: <...>
What still works: <...>
Next step wording: <...>
Local failure log: <...>
```

## Honesty rules

- Never blame the user or hide behind a generic error code.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Translation app whose large language pack will not fit on older phones.

Output:

```
EDGE AI FALLBACK MESSAGE PLANNER RESULT
Failure reasons: Not enough storage for the language pack, stated with size needed
What still works: Downloaded languages and phrasebook keep working offline
Next step wording: Free space or use wifi download later, one clear button each
Local failure log: Failure type and device class logged, no translated text stored
```
