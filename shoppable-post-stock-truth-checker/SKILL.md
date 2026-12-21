---
name: Shoppable Post Stock Truth Checker
description: "Checks shoppable posts against real stock and price before publishing so followers never tap into a dead end."
author: Aryanmouli Cherupalli
---

# Shoppable Post Stock Truth Checker

Author: Aryanmouli Cherupalli

Theme: Creator Commerce and Feed Driven Ads

Checks shoppable posts against real stock and price before publishing so followers never tap into a dead end.

## How to trigger this skill

**Command style**

- `/shoppable-post-stock-truth-checker`
- `/shoppable-post-stock-truth-checker` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Shoppable Post Stock Truth Checker for this"
- "Checks shoppable posts against real stock and price before publishing so followers never tap into a dead end."
- "Run /shoppable-post-stock-truth-checker on my details"

**Help style** - hear what this skill does without running it:

- `/shoppable-post-stock-truth-checker help`
- "What does /shoppable-post-stock-truth-checker do?"
- "Explain the Shoppable Post Stock Truth Checker skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. posts planned
2. store stock source
3. price change frequency

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Verify each tagged product exists, is in stock, and price matches.
2. Flag low stock items that may sell out during the post peak.
3. Prepare a swap product or waitlist link for risky tags.
4. Recheck on publish morning, not just at planning time.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SHOPPABLE POST STOCK TRUTH CHECKER RESULT
Tag verification: <...>
Low stock flags: <...>
Swap plan: <...>
Publish day recheck: <...>
```

## Honesty rules

- A sold out tag with no alternative wastes the exact moment of intent.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Fashion creator posting a haul with twelve tagged products, three nearly sold out.

Output:

```
SHOPPABLE POST STOCK TRUTH CHECKER RESULT
Tag verification: Twelve tags checked, prices matched to store that morning
Low stock flags: Three items under five units flagged risky
Swap plan: Similar in stock alternatives prepared for each risky tag
Publish day recheck: Recheck one hour before posting, swaps applied if needed
```
