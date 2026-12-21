---
name: Data Freshness Contract Planner
description: "Writes a freshness contract for agent used data: update rhythm, stale labels, and what agents must say when data is old."
author: Aryanmouli Cherupalli
---

# Data Freshness Contract Planner

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Writes a freshness contract for agent used data: update rhythm, stale labels, and what agents must say when data is old.

## How to trigger this skill

**Command style**

- `/data-freshness-contract-planner`
- `/data-freshness-contract-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Data Freshness Contract Planner for this"
- "Writes a freshness contract for agent used data: update rhythm, stale labels, and what agents must say when data is old."
- "Run /data-freshness-contract-planner on my details"

**Help style** - hear what this skill does without running it:

- `/data-freshness-contract-planner help`
- "What does /data-freshness-contract-planner do?"
- "Explain the Data Freshness Contract Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. data sources agents use
2. how fast each changes
3. cost of stale answers

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Set expected update rhythm per source with an owner.
2. Define stale thresholds and the label agents must attach.
3. Ban silent use of stale data for prices, stock, or deadlines.
4. Plan the refresh trigger when a source misses its rhythm.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DATA FRESHNESS CONTRACT PLANNER RESULT
Update rhythms: <...>
Stale thresholds and labels: <...>
Banned silent uses: <...>
Refresh triggers: <...>
```

## Honesty rules

- Old data presented as current is a wrong answer, not a small flaw.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent quoting prices and stock from sheets updated daily and weekly.

Output:

```
DATA FRESHNESS CONTRACT PLANNER RESULT
Update rhythms: Price sheet daily by sales, stock sheet twice daily by warehouse
Stale thresholds and labels: Prices older than one day labeled possibly outdated
Banned silent uses: No firm quote from stale prices, no stock promise from stale stock
Refresh triggers: Missed update pings the owner and switches agent to caveat mode
```
