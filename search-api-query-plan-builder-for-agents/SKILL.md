---
name: Search API Query Plan Builder For Agents
description: "Builds a search query plan for agents: sub questions, query variants, source targets, and a stop rule."
author: Aryanmouli Cherupalli
---

# Search API Query Plan Builder For Agents

Author: Aryanmouli Cherupalli

Theme: Agent Data Layer and Search Infrastructure

Builds a search query plan for agents: sub questions, query variants, source targets, and a stop rule.

## How to trigger this skill

**Command style**

- `/search-api-query-plan-builder-for-agents`
- `/search-api-query-plan-builder-for-agents` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Search API Query Plan Builder For Agents for this"
- "Builds a search query plan for agents: sub questions, query variants, source targets, and a stop rule."
- "Run /search-api-query-plan-builder-for-agents on my details"

**Help style** - hear what this skill does without running it:

- `/search-api-query-plan-builder-for-agents help`
- "What does /search-api-query-plan-builder-for-agents do?"
- "Explain the Search API Query Plan Builder For Agents skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. research question
2. sources worth trusting
3. time or call budget

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split the question into sub questions that can be answered separately.
2. Write query variants per sub question, including exact phrase forms.
3. Target source types per sub question: official, data, expert, news.
4. Set a stop rule by evidence quality, not by result count.
5. Produce the result in the exact output format below, complete and in order.
6. Final check: every fact and number traces to the user's inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SEARCH API QUERY PLAN BUILDER FOR AGENTS RESULT
Sub questions: <...>
Query variants: <...>
Source targets: <...>
Stop rule: <...>
```

## Honesty rules

- More searches are not better evidence; stop when sub questions are sourced.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Agent researching whether a city requires permits for food trucks, budget of 20 searches.

Output:

```
SEARCH API QUERY PLAN BUILDER FOR AGENTS RESULT
Sub questions: Permit types, fees, inspection rules, renewal cycle
Query variants: Official terms plus plain language variants per sub question
Source targets: City government pages first, then local news for changes
Stop rule: Stop when each sub question has an official source or a stated gap
```
