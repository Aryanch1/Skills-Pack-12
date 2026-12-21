---
name: Agent Data Lineage Mapper
description: "Maps data lineage for agent answers: where each fact came from, transforms applied, and where errors can enter."
author: Aryanmouli Cherupalli
---

# Agent Data Lineage Mapper

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Maps data lineage for agent answers: where each fact came from, transforms applied, and where errors can enter.

## How to trigger this skill

**Command style**

- `/agent-data-lineage-mapper`
- `/agent-data-lineage-mapper` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Data Lineage Mapper for this"
- "Maps data lineage for agent answers: where each fact came from, transforms applied, and where errors can enter."
- "Run /agent-data-lineage-mapper on my details"

**Help style** - hear what this skill does without running it:

- `/agent-data-lineage-mapper help`
- "What does /agent-data-lineage-mapper do?"
- "Explain the Agent Data Lineage Mapper skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. answer types the agent gives
2. sources and transforms
3. known error spots

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Trace one sample answer backwards to its raw sources.
2. List transforms: cleaning, joining, rounding, summarizing.
3. Mark error entry points and the check that catches each.
4. Produce a lineage map a new team member can read in minutes.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT DATA LINEAGE MAPPER RESULT
Sample trace: <...>
Transforms list: <...>
Error entry points: <...>
Lineage map: <...>
```

## Honesty rules

- Summarization is a transform that can invent; mark it like any other risk.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent reporting weekly revenue from a payments export cleaned in a spreadsheet.

Output:

```
AGENT DATA LINEAGE MAPPER RESULT
Sample trace: Revenue figure traced to payments export rows for the week
Transforms list: Refunds removed, currencies converted, totals rounded
Error entry points: Currency conversion and refund timing, each with a check
Lineage map: Export to cleaned sheet to report, owners named per step
```
