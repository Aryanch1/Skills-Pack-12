---
name: Sensitive Document On Device Redaction Planner
description: "Plans redacting sensitive documents on device before sharing: detection, manual review, and proof nothing leaks."
author: Aryanmouli Cherupalli
---

# Sensitive Document On Device Redaction Planner

Author: Aryanmouli Cherupalli

Theme: On Device AI and Private Mobile Workflows

Plans redacting sensitive documents on device before sharing: detection, manual review, and proof nothing leaks.

## How to trigger this skill

**Command style**

- `/sensitive-document-on-device-redaction-planner`
- `/sensitive-document-on-device-redaction-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Sensitive Document On Device Redaction Planner for this"
- "Plans redacting sensitive documents on device before sharing: detection, manual review, and proof nothing leaks."
- "Run /sensitive-document-on-device-redaction-planner on my details"

**Help style** - hear what this skill does without running it:

- `/sensitive-document-on-device-redaction-planner help`
- "What does /sensitive-document-on-device-redaction-planner do?"
- "Explain the Sensitive Document On Device Redaction Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. document types
2. fields to hide
3. who receives redacted copies

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Detect sensitive fields on device, nothing uploaded for scanning.
2. Require human review of every detected field before export.
3. Burn redactions into the exported file, never overlay boxes only.
4. Verify export by searching it for the hidden values.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SENSITIVE DOCUMENT ON DEVICE REDACTION PLANNER RESULT
On device detection: <...>
Review step: <...>
Permanent redaction: <...>
Leak verification: <...>
```

## Honesty rules

- A black box over selectable text is not redaction; prove the values are gone.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Freelancer sharing bank statements with an accountant, account numbers must be hidden.

Output:

```
SENSITIVE DOCUMENT ON DEVICE REDACTION PLANNER RESULT
On device detection: Account numbers and balances detected locally on the phone
Review step: Each detected field confirmed or adjusted by hand
Permanent redaction: Exported file has values removed, not covered
Leak verification: Export searched for hidden numbers, zero matches required
```
