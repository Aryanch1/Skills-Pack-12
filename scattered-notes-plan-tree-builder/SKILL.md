---
name: Scattered Notes Plan Tree Builder
description: "Turns scattered notes, voice memos, and chat fragments into a plan tree: goal, branches, next steps, and parked ideas."
author: Aryanmouli Cherupalli
---

# Scattered Notes Plan Tree Builder

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Turns scattered notes, voice memos, and chat fragments into a plan tree: goal, branches, next steps, and parked ideas.

## How to trigger this skill

**Command style**

- `/scattered-notes-plan-tree-builder`
- `/scattered-notes-plan-tree-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Scattered Notes Plan Tree Builder for this"
- "Turns scattered notes, voice memos, and chat fragments into a plan tree: goal, branches, next steps, and parked ideas."
- "Run /scattered-notes-plan-tree-builder on my details"

**Help style** - hear what this skill does without running it:

- `/scattered-notes-plan-tree-builder help`
- "What does /scattered-notes-plan-tree-builder do?"
- "Explain the Scattered Notes Plan Tree Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the scattered notes
2. the goal they serve
3. time available

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cluster fragments by theme before ordering anything.
2. Build a tree: goal at top, branches as workstreams, leaves as next steps.
3. Mark each leaf ready, blocked, or parked with the reason.
4. Pick one first leaf that unblocks the most other leaves.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SCATTERED NOTES PLAN TREE BUILDER RESULT
Plan tree: <...>
Ready next steps: <...>
Blocked and parked: <...>
First move: <...>
```

## Honesty rules

- Parked ideas stay visible in the tree; never silently delete a note.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Founder notes across five apps about launching a tutoring service, goal is first paying students in a month.

Output:

```
SCATTERED NOTES PLAN TREE BUILDER RESULT
Plan tree: Goal first paying students, branches offer, outreach, scheduling, payments
Ready next steps: Write offer page, list 20 parents to contact
Blocked and parked: Payments blocked on account setup, group classes parked until demand proven
First move: Offer page first because outreach needs something to link to
```
