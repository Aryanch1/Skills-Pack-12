---
name: Follow Through Nudge Timing Planner
description: "Plans follow through nudges that get replies without nagging: timing, channel, message angle, and a stop rule."
author: Aryanmouli Cherupalli
---

# Follow Through Nudge Timing Planner

Author: Aryanmouli Cherupalli

Theme: Agent Work Partners: Inbox, Meetings and Follow Through

Plans follow through nudges that get replies without nagging: timing, channel, message angle, and a stop rule.

## How to trigger this skill

**Command style**

- `/follow-through-nudge-timing-planner`
- `/follow-through-nudge-timing-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Follow Through Nudge Timing Planner for this"
- "Plans follow through nudges that get replies without nagging: timing, channel, message angle, and a stop rule."
- "Run /follow-through-nudge-timing-planner on my details"

**Help style** - hear what this skill does without running it:

- `/follow-through-nudge-timing-planner help`
- "What does /follow-through-nudge-timing-planner do?"
- "Explain the Follow Through Nudge Timing Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. what is being waited on
2. relationship with the person
3. history of prior nudges

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Judge urgency from the deadline, not from anxiety.
2. Space nudges wider each time and change the angle, never repeat verbatim.
3. Give each nudge one easy reply path, such as a yes or no question.
4. Set a stop rule: final message, then close the loop gracefully.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
FOLLOW THROUGH NUDGE TIMING PLANNER RESULT
Nudge schedule: <...>
Message angles: <...>
Easy reply path: <...>
Stop rule: <...>
```

## Honesty rules

- Never nudge more than the stop rule allows; persistence past it damages the relationship.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Waiting on a client approval for a design, two nudges sent, launch in ten days.

Output:

```
FOLLOW THROUGH NUDGE TIMING PLANNER RESULT
Nudge schedule: Next nudge in three days, final one three days after that
Message angles: First nudge adds launch date impact, final offers a default option
Easy reply path: Reply approve or reply change one word questions
Stop rule: After final nudge, proceed with default and tell the client plainly
```
