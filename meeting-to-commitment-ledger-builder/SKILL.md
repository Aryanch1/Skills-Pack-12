---
name: Meeting To Commitment Ledger Builder
description: "Turns meeting notes into a living commitment ledger: who promised what, by when, and what is aging or blocked."
author: Aryanmouli Cherupalli
---

# Meeting To Commitment Ledger Builder

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Turns meeting notes into a living commitment ledger: who promised what, by when, and what is aging or blocked.

## How to trigger this skill

**Command style**

- `/meeting-to-commitment-ledger-builder`
- `/meeting-to-commitment-ledger-builder` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Meeting To Commitment Ledger Builder for this"
- "Turns meeting notes into a living commitment ledger: who promised what, by when, and what is aging or blocked."
- "Run /meeting-to-commitment-ledger-builder on my details"

**Help style** - hear what this skill does without running it:

- `/meeting-to-commitment-ledger-builder help`
- "What does /meeting-to-commitment-ledger-builder do?"
- "Explain the Meeting To Commitment Ledger Builder skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. meeting notes or transcript
2. people involved
3. dates mentioned

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract only explicit promises, separating them from ideas and discussion.
2. Attach owner, due date, and the exact wording of each promise.
3. Flag promises with no date or no owner as incomplete, never guess them.
4. Sort the ledger by aging risk so stale commitments surface first.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MEETING TO COMMITMENT LEDGER BUILDER RESULT
Commitment ledger: <...>
Incomplete promises: <...>
Aging risks: <...>
Next check date: <...>
```

## Honesty rules

- A suggestion in a meeting is not a commitment; never upgrade discussion into a promise.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Weekly ops meeting, three owners promised a vendor quote, a hiring update with no date, and a budget draft by Friday.

Output:

```
MEETING TO COMMITMENT LEDGER BUILDER RESULT
Commitment ledger: Vendor quote owned by Priya due Wednesday, budget draft owned by Sam due Friday
Incomplete promises: Hiring update has an owner but no date, needs confirmation
Aging risks: Vendor quote promised twice before, highest aging risk
Next check date: Thursday morning check on both dated items
```
