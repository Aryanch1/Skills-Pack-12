---
name: Delegated Task Verification Receipt Builder
description: "Builds a verification receipt for delegated work: what was asked, what evidence proves it, and what remains unverified."
author: Aryanmouli Cherupalli
---

# Delegated Task Verification Receipt Builder

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Builds a verification receipt for delegated work: what was asked, what evidence proves it, and what remains unverified.

## How to trigger this skill

**Command style**

- `/delegated-task-verification-receipt-builder`
- `/delegated-task-verification-receipt-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Delegated Task Verification Receipt Builder for this"
- "Builds a verification receipt for delegated work: what was asked, what evidence proves it, and what remains unverified."
- "Run /delegated-task-verification-receipt-builder on my details"

**Help style** - hear what this skill does without running it:

- `/delegated-task-verification-receipt-builder help`
- "What does /delegated-task-verification-receipt-builder do?"
- "Explain the Delegated Task Verification Receipt Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the delegated task
2. evidence provided
3. acceptance criteria

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Restate the task and criteria exactly as delegated.
2. Match each criterion to specific evidence, link or artifact.
3. Mark criteria with no evidence as unverified, never assumed done.
4. End with accept, accept with gaps, or send back, with reasons.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DELEGATED TASK VERIFICATION RECEIPT BUILDER RESULT
Task and criteria: <...>
Evidence matched: <...>
Unverified items: <...>
Verdict: <...>
```

## Honesty rules

- A claim of done without evidence is unverified, however confident it sounds.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent delegated to update 50 product listings, returned a summary saying all done.

Output:

```
DELEGATED TASK VERIFICATION RECEIPT BUILDER RESULT
Task and criteria: 50 listings updated with new prices and photos
Evidence matched: Export shows 50 prices changed, 44 photo updates visible
Unverified items: Six listings show no photo change and need proof or rework
Verdict: Accept with gaps, six listings sent back with names listed
```
