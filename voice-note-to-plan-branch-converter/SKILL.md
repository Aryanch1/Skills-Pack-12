---
name: Voice Note To Plan Branch Converter
description: "Converts a rambling voice note transcript into plan branches with owners and next steps, keeping the speakers intent intact."
author: Aryanmouli Cherupalli
---

# Voice Note To Plan Branch Converter

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Converts a rambling voice note transcript into plan branches with owners and next steps, keeping the speakers intent intact.

## How to trigger this skill

**Command style**

- `/voice-note-to-plan-branch-converter`
- `/voice-note-to-plan-branch-converter` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Voice Note To Plan Branch Converter for this"
- "Converts a rambling voice note transcript into plan branches with owners and next steps, keeping the speakers intent intact."
- "Run /voice-note-to-plan-branch-converter on my details"

**Help style** - hear what this skill does without running it:

- `/voice-note-to-plan-branch-converter help`
- "What does /voice-note-to-plan-branch-converter do?"
- "Explain the Voice Note To Plan Branch Converter skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. voice note transcript
2. who is involved
3. any deadline spoken

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split the transcript into topics in the order spoken.
2. Turn each topic into a branch with the intended outcome.
3. Extract actions only where the speaker clearly committed.
4. List unclear fragments verbatim for the speaker to confirm.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VOICE NOTE TO PLAN BRANCH CONVERTER RESULT
Plan branches: <...>
Committed actions: <...>
Unclear fragments: <...>
Confirmation questions: <...>
```

## Honesty rules

- Never invent intent for mumbled or ambiguous fragments; quote them back.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Four minute voice note from a shop owner about a sale weekend, staffing, and a broken freezer.

Output:

```
VOICE NOTE TO PLAN BRANCH CONVERTER RESULT
Plan branches: Sale weekend, staffing rota, freezer repair as three branches
Committed actions: Owner will call repair service today, manager drafts rota tonight
Unclear fragments: A discount percentage was unclear in the recording, quoted verbatim
Confirmation questions: Confirm discount percent and sale start time
```
