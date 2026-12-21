---
name: Mobile AI Thermal Throttling Planner
description: "Plans graceful slowdowns when a phone heats up during AI work: checkpoints, resume, and honest progress."
author: Aryanmouli Cherupalli
---

# Mobile AI Thermal Throttling Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI and Private Mobile Workflows

Plans graceful slowdowns when a phone heats up during AI work: checkpoints, resume, and honest progress.

## How to trigger this skill

**Command style**

- `/mobile-ai-thermal-throttling-planner`
- `/mobile-ai-thermal-throttling-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Mobile AI Thermal Throttling Planner for this"
- "Plans graceful slowdowns when a phone heats up during AI work: checkpoints, resume, and honest progress."
- "Run /mobile-ai-thermal-throttling-planner on my details"

**Help style** - hear what this skill does without running it:

- `/mobile-ai-thermal-throttling-planner help`
- "What does /mobile-ai-thermal-throttling-planner do?"
- "Explain the Mobile AI Thermal Throttling Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. AI workload on phone
2. session lengths
3. devices targeted

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Checkpoint work so throttling pauses instead of losing progress.
2. Slow in steps: smaller batches, then pause with a message.
3. Show progress that reflects real completed work, not timers.
4. Resume automatically when temperature allows, notify if long.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MOBILE AI THERMAL THROTTLING PLANNER RESULT
Checkpoint design: <...>
Slowdown steps: <...>
Honest progress: <...>
Resume behavior: <...>
```

## Honesty rules

- A frozen progress bar during throttling destroys trust faster than slowness.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Video captioning app processing long clips on mid range phones in summer.

Output:

```
MOBILE AI THERMAL THROTTLING PLANNER RESULT
Checkpoint design: Captions saved per minute of video processed
Slowdown steps: Batch size halves when hot, pauses with cooling message at limit
Honest progress: Percent based on minutes captioned, updated per checkpoint
Resume behavior: Auto resumes when cool, user notified if pause passes five minutes
```
