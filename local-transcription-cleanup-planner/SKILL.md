---
name: Local Transcription Cleanup Planner
description: "Plans cleaning on device transcripts: filler removal, speaker labels, punctuation, without changing meaning."
author: Aryanmouli Cherupalli
---

# Local Transcription Cleanup Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI and Private Mobile Workflows

Plans cleaning on device transcripts: filler removal, speaker labels, punctuation, without changing meaning.

## How to trigger this skill

**Command style**

- `/local-transcription-cleanup-planner`
- `/local-transcription-cleanup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Local Transcription Cleanup Planner for this"
- "Plans cleaning on device transcripts: filler removal, speaker labels, punctuation, without changing meaning."
- "Run /local-transcription-cleanup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/local-transcription-cleanup-planner help`
- "What does /local-transcription-cleanup-planner do?"
- "Explain the Local Transcription Cleanup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. recording types
2. speakers involved
3. how transcripts are used

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Keep a verbatim original beside any cleaned version.
2. Remove fillers and false starts only in the cleaned copy.
3. Label speakers and mark uncertain words instead of guessing.
4. Protect names and numbers from cleanup edits, flag them for review.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
LOCAL TRANSCRIPTION CLEANUP PLANNER RESULT
Verbatim and cleaned copies: <...>
Cleanup rules: <...>
Speaker and uncertainty labels: <...>
Protected details: <...>
```

## Honesty rules

- Cleanup must never polish a quote into different meaning.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Interview recordings transcribed on phone for a local news reporter.

Output:

```
LOCAL TRANSCRIPTION CLEANUP PLANNER RESULT
Verbatim and cleaned copies: Original transcript kept, cleaned version separate and labeled
Cleanup rules: Fillers removed, sentences punctuated, wording otherwise untouched
Speaker and uncertainty labels: Two speakers labeled, unclear words marked with timestamps
Protected details: Names and figures highlighted for reporter verification
```
