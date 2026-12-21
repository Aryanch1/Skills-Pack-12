---
name: Phone Storage AI Cache Cleanup Planner
description: "Plans AI cache cleanup on phones: what caches exist, safe deletion order, and protecting user data from cleanup."
author: Aryanmouli Cherupalli
---

# Phone Storage AI Cache Cleanup Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI and Private Mobile Workflows

Plans AI cache cleanup on phones: what caches exist, safe deletion order, and protecting user data from cleanup.

## How to trigger this skill

**Command style**

- `/phone-storage-ai-cache-cleanup-planner`
- `/phone-storage-ai-cache-cleanup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Phone Storage AI Cache Cleanup Planner for this"
- "Plans AI cache cleanup on phones: what caches exist, safe deletion order, and protecting user data from cleanup."
- "Run /phone-storage-ai-cache-cleanup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/phone-storage-ai-cache-cleanup-planner help`
- "What does /phone-storage-ai-cache-cleanup-planner do?"
- "Explain the Phone Storage AI Cache Cleanup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. AI features using storage
2. storage pressure
3. data users must never lose

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Inventory caches: models, indexes, embeddings, temporary files.
2. Order deletion by rebuild cost, cheapest to rebuild first.
3. Never touch user originals; cleanup lists exactly what it removes.
4. Show space reclaimed and what will re download later.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PHONE STORAGE AI CACHE CLEANUP PLANNER RESULT
Cache inventory: <...>
Deletion order: <...>
Protected data: <...>
Reclaim report: <...>
```

## Honesty rules

- Cleanup that deletes originals to save space is data loss with good branding.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Photo and voice AI app using several gigabytes across models and indexes.

Output:

```
PHONE STORAGE AI CACHE CLEANUP PLANNER RESULT
Cache inventory: Two models, photo index, voice embeddings, temp renders listed with sizes
Deletion order: Temp renders first, old model second, index last
Protected data: Original photos and recordings excluded and named as protected
Reclaim report: Space freed shown with re download cost per item
```
