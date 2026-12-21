---
name: Document Table Join For Agent Planner
description: "Plans joining documents and tables for agent answers: keys, matching rules, and how conflicts are reported."
author: Aryanmouli Cherupalli
---

# Document Table Join For Agent Planner

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Plans joining documents and tables for agent answers: keys, matching rules, and how conflicts are reported.

## How to trigger this skill

**Command style**

- `/document-table-join-for-agent-planner`
- `/document-table-join-for-agent-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Document Table Join For Agent Planner for this"
- "Plans joining documents and tables for agent answers: keys, matching rules, and how conflicts are reported."
- "Run /document-table-join-for-agent-planner on my details"

**Help style** - hear what this skill does without running it:

- `/document-table-join-for-agent-planner help`
- "What does /document-table-join-for-agent-planner do?"
- "Explain the Document Table Join For Agent Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. documents agents read
2. tables agents query
3. questions needing both

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Name the join keys shared by documents and tables, such as customer or product id.
2. Define matching when keys are missing or spelled differently.
3. Decide which source wins per fact type when they conflict.
4. Require answers to cite document section and table row together.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DOCUMENT TABLE JOIN FOR AGENT PLANNER RESULT
Join keys: <...>
Matching rules: <...>
Conflict winners: <...>
Citation format: <...>
```

## Honesty rules

- Never blend a document claim and a table number into one unsourced fact.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Support agent answering from policy documents plus an orders table.

Output:

```
DOCUMENT TABLE JOIN FOR AGENT PLANNER RESULT
Join keys: Order id and customer id link tickets, documents, and rows
Matching rules: Exact id match first, fuzzy name match flagged for human check
Conflict winners: Table wins on amounts and dates, document wins on policy wording
Citation format: Policy section quoted beside the order row values
```
