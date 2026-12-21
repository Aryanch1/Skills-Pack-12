---
name: Verifiable Handoff Product Spec Planner
description: "Specs a product around a verifiable handoff: input, transformation, proof output, and failure behavior."
author: Aryanmouli Cherupalli
---

# Verifiable Handoff Product Spec Planner

Author: Aryanmouli Cherupalli

Theme: Solo Founder Narrow Workflow Products

Specs a product around a verifiable handoff: input, transformation, proof output, and failure behavior.

## How to trigger this skill

**Command style**

- `/verifiable-handoff-product-spec-planner`
- `/verifiable-handoff-product-spec-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Verifiable Handoff Product Spec Planner for this"
- "Specs a product around a verifiable handoff: input, transformation, proof output, and failure behavior."
- "Run /verifiable-handoff-product-spec-planner on my details"

**Help style** - hear what this skill does without running it:

- `/verifiable-handoff-product-spec-planner help`
- "What does /verifiable-handoff-product-spec-planner do?"
- "Explain the Verifiable Handoff Product Spec Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. workflow being productized
2. input source
3. who receives the handoff

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define input format and what incomplete input triggers.
2. Specify transformation steps a buyer can inspect.
3. Design proof output: receipt, diff, or before and after.
4. Write failure behavior: retry, escalate, or honest stop.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
VERIFIABLE HANDOFF PRODUCT SPEC PLANNER RESULT
Input contract: <...>
Transformation steps: <...>
Proof output: <...>
Failure behavior: <...>
```

## Honesty rules

- If the buyer cannot verify the handoff, they will not trust the automation.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Product turning voice notes from field technicians into filed job reports.

Output:

```
VERIFIABLE HANDOFF PRODUCT SPEC PLANNER RESULT
Input contract: Voice note plus job id, missing id prompts sender immediately
Transformation steps: Transcribe, extract fields, match job record, file report
Proof output: Filed report link with extracted fields highlighted
Failure behavior: Unmatched jobs escalate to dispatcher, never filed blindly
```
