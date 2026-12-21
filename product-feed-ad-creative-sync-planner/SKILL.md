---
name: Product Feed Ad Creative Sync Planner
description: "Plans syncing ad creatives to a live product feed so prices, stock, and images in ads never go stale."
author: Aryanmouli Cherupalli
---

# Product Feed Ad Creative Sync Planner

Author: Aryanmouli Cherupalli

Theme: Creator Commerce and Feed Driven Ads

Plans syncing ad creatives to a live product feed so prices, stock, and images in ads never go stale.

## How to trigger this skill

**Command style**

- `/product-feed-ad-creative-sync-planner`
- `/product-feed-ad-creative-sync-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Product Feed Ad Creative Sync Planner for this"
- "Plans syncing ad creatives to a live product feed so prices, stock, and images in ads never go stale."
- "Run /product-feed-ad-creative-sync-planner on my details"

**Help style** - hear what this skill does without running it:

- `/product-feed-ad-creative-sync-planner help`
- "What does /product-feed-ad-creative-sync-planner do?"
- "Explain the Product Feed Ad Creative Sync Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product feed source
2. ad platforms used
3. how often prices change

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Map feed fields to creative slots: image, price, title, availability.
2. Set sync rhythm and the stale limit that pauses an ad.
3. Handle out of stock and price drops as creative events, not errors.
4. Add a human approval step for template changes, not every sync.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PRODUCT FEED AD CREATIVE SYNC PLANNER RESULT
Feed to creative map: <...>
Sync rhythm and stale limit: <...>
Stock and price events: <...>
Approval rules: <...>
```

## Honesty rules

- An ad showing a wrong price is a trust loss, not a rounding issue.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Skincare shop with 200 products, prices change weekly, ads on two platforms.

Output:

```
PRODUCT FEED AD CREATIVE SYNC PLANNER RESULT
Feed to creative map: Product image, price, and title slots filled from feed fields
Sync rhythm and stale limit: Sync hourly, ads pause if feed is stale over six hours
Stock and price events: Out of stock swaps creative to waitlist, price drop adds badge
Approval rules: Template redesign needs approval, routine syncs run automatically
```
