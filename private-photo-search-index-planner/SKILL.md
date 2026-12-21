---
name: Private Photo Search Index Planner
description: "Plans private on device photo search: local index, what never leaves the phone, and honest limits of recognition."
author: Aryanmouli Cherupalli
---

# Private Photo Search Index Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI and Private Mobile Workflows

Plans private on device photo search: local index, what never leaves the phone, and honest limits of recognition.

## How to trigger this skill

**Command style**

- `/private-photo-search-index-planner`
- `/private-photo-search-index-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Private Photo Search Index Planner for this"
- "Plans private on device photo search: local index, what never leaves the phone, and honest limits of recognition."
- "Run /private-photo-search-index-planner on my details"

**Help style** - hear what this skill does without running it:

- `/private-photo-search-index-planner help`
- "What does /private-photo-search-index-planner do?"
- "Explain the Private Photo Search Index Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. photo library size
2. searches users want
3. privacy expectations

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Build the index on device and state plainly what never uploads.
2. Define searchable concepts the model can honestly recognize.
3. Handle people search with extra care and opt in only.
4. Plan index rebuilds when the model updates, with time estimates.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PRIVATE PHOTO SEARCH INDEX PLANNER RESULT
Local index design: <...>
Searchable concepts: <...>
People search rules: <...>
Rebuild plan: <...>
```

## Honesty rules

- Never upload a private library to make search feel smarter.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Family photo app with 20000 photos, users want search by beach, birthday, and dog.

Output:

```
PRIVATE PHOTO SEARCH INDEX PLANNER RESULT
Local index design: Embeddings stored on phone, photos never leave the device
Searchable concepts: Scenes, objects, and activities the model supports, listed in app
People search rules: Face grouping opt in, names stored only on device
Rebuild plan: Model update reindexes overnight on charger with progress shown
```
