---
name: Email Thread Decision Brief Builder
description: "Compresses a long email thread into a decision brief: question, options, positions, and what still needs a decider."
author: Aryanmouli Cherupalli
---

# Email Thread Decision Brief Builder

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Compresses a long email thread into a decision brief: question, options, positions, and what still needs a decider.

## How to trigger this skill

**Command style**

- `/email-thread-decision-brief-builder`
- `/email-thread-decision-brief-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Email Thread Decision Brief Builder for this"
- "Compresses a long email thread into a decision brief: question, options, positions, and what still needs a decider."
- "Run /email-thread-decision-brief-builder on my details"

**Help style** - hear what this skill does without running it:

- `/email-thread-decision-brief-builder help`
- "What does /email-thread-decision-brief-builder do?"
- "Explain the Email Thread Decision Brief Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the email thread
2. who can decide
3. deadline if any

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. State the single decision the thread is circling, in one line.
2. List options with who supports each and their stated reason.
3. Separate agreed facts from disputed claims with sender attribution.
4. End with the exact question the decider must answer.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
EMAIL THREAD DECISION BRIEF BUILDER RESULT
Decision needed: <...>
Options and supporters: <...>
Agreed versus disputed: <...>
Question for decider: <...>
```

## Honesty rules

- Attribute every position to its sender; never merge people into a false consensus.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 22 message thread about switching a booking tool, two options, cost disputed, owner must decide by Monday.

Output:

```
EMAIL THREAD DECISION BRIEF BUILDER RESULT
Decision needed: Switch booking tool now or renew current tool for one year
Options and supporters: Switch supported by front desk for speed, renew supported by manager for stability
Agreed versus disputed: Agreed current tool is slow, disputed whether switching saves money
Question for decider: Approve switch trial this month, yes or no, by Monday
```
