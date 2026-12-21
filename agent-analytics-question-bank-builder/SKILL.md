---
name: Agent Analytics Question Bank Builder
description: "Builds a bank of analytics questions an agent must answer correctly, with expected logic, as a regression test set."
author: Aryanmouli Cherupalli
---

# Agent Analytics Question Bank Builder

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Builds a bank of analytics questions an agent must answer correctly, with expected logic, as a regression test set.

## How to trigger this skill

**Command style**

- `/agent-analytics-question-bank-builder`
- `/agent-analytics-question-bank-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Agent Analytics Question Bank Builder for this"
- "Builds a bank of analytics questions an agent must answer correctly, with expected logic, as a regression test set."
- "Run /agent-analytics-question-bank-builder on my details"

**Help style** - hear what this skill does without running it:

- `/agent-analytics-question-bank-builder help`
- "What does /agent-analytics-question-bank-builder do?"
- "Explain the Agent Analytics Question Bank Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. metrics the business tracks
2. decisions questions inform
3. known tricky cases

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write questions in the words real users ask, not metric names.
2. Record expected logic: filters, ranges, exclusions per question.
3. Include tricky cases: partial periods, refunds, time zones.
4. Set a pass bar and rerun the bank after every data change.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AGENT ANALYTICS QUESTION BANK BUILDER RESULT
Question bank: <...>
Expected logic: <...>
Tricky cases: <...>
Pass bar and rerun rule: <...>
```

## Honesty rules

- A question without expected logic cannot catch a wrong answer.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Shop owner asking agent about best sellers, repeat buyers, and slow weeks.

Output:

```
AGENT ANALYTICS QUESTION BANK BUILDER RESULT
Question bank: Top sellers last month, repeat buyer share, slowest weekday
Expected logic: Refunds excluded, calendar month boundaries, store time zone
Tricky cases: Partial current month and a refund heavy week included
Pass bar and rerun rule: All bank questions correct before agent answers go live
```
