---
name: Unstructured To Structured Extraction QA Planner
description: "Plans QA for extracting structured data from messy text: field rules, confidence flags, and human spot checks."
author: Aryanmouli Cherupalli
---

# Unstructured To Structured Extraction QA Planner

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Plans QA for extracting structured data from messy text: field rules, confidence flags, and human spot checks.

## How to trigger this skill

**Command style**

- `/unstructured-to-structured-extraction-qa-planner`
- `/unstructured-to-structured-extraction-qa-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Unstructured To Structured Extraction QA Planner for this"
- "Plans QA for extracting structured data from messy text: field rules, confidence flags, and human spot checks."
- "Run /unstructured-to-structured-extraction-qa-planner on my details"

**Help style** - hear what this skill does without running it:

- `/unstructured-to-structured-extraction-qa-planner help`
- "What does /unstructured-to-structured-extraction-qa-planner do?"
- "Explain the Unstructured To Structured Extraction QA Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. documents to extract from
2. fields needed
3. error tolerance

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define each field with examples of valid and invalid values.
2. Require confidence flags on fields the extractor is unsure about.
3. Spot check a sample against source text, sized by error tolerance.
4. Track error types so prompts or rules fix causes, not symptoms.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
UNSTRUCTURED TO STRUCTURED EXTRACTION QA PLANNER RESULT
Field definitions: <...>
Confidence flags: <...>
Spot check plan: <...>
Error type tracking: <...>
```

## Honesty rules

- Extraction without spot checks is guessing at scale.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Extracting invoice number, date, and total from 1000 supplier emails.

Output:

```
UNSTRUCTURED TO STRUCTURED EXTRACTION QA PLANNER RESULT
Field definitions: Invoice number format, date normalized, total with currency
Confidence flags: Totals without currency and ambiguous dates flagged for review
Spot check plan: 50 random extractions checked against emails before bulk use
Error type tracking: Date format errors logged separately from missing fields
```
