---
name: Skills Help 12
description: "Lists all 51 commands in Skills Pack 12 (50 real work skills plus this help skill) in one place in the chat."
author: Aryanmouli Cherupalli
---

# Skills Help 12

Author: Aryanmouli Cherupalli

Theme: Help

Lists all 51 commands in Skills Pack 12 (50 real work skills plus this help skill) in one place in the chat.

## How to trigger this skill

**Command style**

- `/skills-help-12`

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Skills Help 12 for this"
- "Show me all the Skills Pack 12 commands"
- "What skills are in Skills Pack 12?"

**Help style** - hear what this skill does without running it:

- `/skills-help-12 help`
- "What does /skills-help-12 do?"
- "Explain the Skills Help 12 skill"

When help is asked, describe this skill in three to five plain lines and stop. Do not run the workflow.

## What you give it

1. Nothing required. Optionally, a theme or goal, and the help skill points to the best matching commands first.

## Workflow

1. List all 51 commands grouped by theme, exactly as in the command list below.
2. If the user named a goal, highlight the three best matching commands first, then show the full list.
3. Remind the user every skill also answers to `/<command> help`.
4. Never invent commands that are not in the list below.

## Output format

Produce exactly this structure: the five theme groups with their ten commands each, then the Help entry, 51 commands total.

## Command list (51 commands)

### Agent Work Partners: Inbox, Meetings and Follow Through

- `/meeting-to-commitment-ledger-builder` - **Meeting To Commitment Ledger Builder**: Turns meeting notes into a living commitment ledger: who promised what, by when, and what is aging or blocked.
- `/email-thread-decision-brief-builder` - **Email Thread Decision Brief Builder**: Compresses a long email thread into a decision brief: question, options, positions, and what still needs a decider.
- `/scattered-notes-plan-tree-builder` - **Scattered Notes Plan Tree Builder**: Turns scattered notes, voice memos, and chat fragments into a plan tree: goal, branches, next steps, and parked ideas.
- `/follow-through-nudge-timing-planner` - **Follow Through Nudge Timing Planner**: Plans follow through nudges that get replies without nagging: timing, channel, message angle, and a stop rule.
- `/work-memory-recap-for-manager-planner` - **Work Memory Recap For Manager Planner**: Builds a manager recap from an agents work memory: outcomes, decisions needed, risks, and what was quietly handled.
- `/voice-note-to-plan-branch-converter` - **Voice Note To Plan Branch Converter**: Converts a rambling voice note transcript into plan branches with owners and next steps, keeping the speakers intent intact.
- `/priority-tradeoff-explainer-planner` - **Priority Tradeoff Explainer Planner**: Explains priority tradeoffs when everything is urgent: what slips, who is affected, and the honest cost of each order.
- `/deadline-risk-early-warning-planner` - **Deadline Risk Early Warning Planner**: Sets early warning signals for deadlines: leading indicators, check points, and escalation before the due date arrives.
- `/delegated-task-verification-receipt-builder` - **Delegated Task Verification Receipt Builder**: Builds a verification receipt for delegated work: what was asked, what evidence proves it, and what remains unverified.
- `/weekly-work-partner-review-planner` - **Weekly Work Partner Review Planner**: Plans a weekly review between a human and their agent work partner: wins, misses, rule changes, and next weeks focus.

### Agent Data Layer and Search Infrastructure

- `/agent-sql-question-safety-planner` - **Agent SQL Question Safety Planner**: Plans safe natural language to SQL for agents: allowed tables, read only limits, row caps, and result checks.
- `/event-stream-to-agent-alert-planner` - **Event Stream To Agent Alert Planner**: Plans turning event streams into agent alerts: which events matter, thresholds, deduplication, and quiet hours.
- `/document-table-join-for-agent-planner` - **Document Table Join For Agent Planner**: Plans joining documents and tables for agent answers: keys, matching rules, and how conflicts are reported.
- `/search-api-query-plan-builder-for-agents` - **Search API Query Plan Builder For Agents**: Builds a search query plan for agents: sub questions, query variants, source targets, and a stop rule.
- `/data-freshness-contract-planner` - **Data Freshness Contract Planner**: Writes a freshness contract for agent used data: update rhythm, stale labels, and what agents must say when data is old.
- `/agent-data-lineage-mapper` - **Agent Data Lineage Mapper**: Maps data lineage for agent answers: where each fact came from, transforms applied, and where errors can enter.
- `/permission-aware-data-view-planner` - **Permission Aware Data View Planner**: Plans permission aware data views so agents only see rows and fields each user is allowed to see.
- `/unstructured-to-structured-extraction-qa-planner` - **Unstructured To Structured Extraction QA Planner**: Plans QA for extracting structured data from messy text: field rules, confidence flags, and human spot checks.
- `/agent-analytics-question-bank-builder` - **Agent Analytics Question Bank Builder**: Builds a bank of analytics questions an agent must answer correctly, with expected logic, as a regression test set.
- `/metric-definition-registry-planner` - **Metric Definition Registry Planner**: Plans a metric definition registry so agents and humans compute the same number the same way every time.

### On Device AI and Private Mobile Workflows

- `/airplane-mode-agent-task-planner` - **Airplane Mode Agent Task Planner**: Plans which agent tasks keep working offline on a phone, what queues for later, and what honestly cannot run.
- `/phone-model-download-size-planner` - **Phone Model Download Size Planner**: Plans on device model downloads: size tiers, storage checks, wifi rules, and what quality each tier honestly gives.
- `/battery-aware-ai-task-scheduler-planner` - **Battery Aware AI Task Scheduler Planner**: Schedules on device AI work around battery: heavy tasks on charger, light tasks anytime, user override respected.
- `/private-photo-search-index-planner` - **Private Photo Search Index Planner**: Plans private on device photo search: local index, what never leaves the phone, and honest limits of recognition.
- `/on-device-voice-journal-privacy-planner` - **On Device Voice Journal Privacy Planner**: Plans a voice journal that stays private: on device transcription, local summaries, and sharing only by explicit export.
- `/mobile-ai-thermal-throttling-planner` - **Mobile AI Thermal Throttling Planner**: Plans graceful slowdowns when a phone heats up during AI work: checkpoints, resume, and honest progress.
- `/local-transcription-cleanup-planner` - **Local Transcription Cleanup Planner**: Plans cleaning on device transcripts: filler removal, speaker labels, punctuation, without changing meaning.
- `/sensitive-document-on-device-redaction-planner` - **Sensitive Document On Device Redaction Planner**: Plans redacting sensitive documents on device before sharing: detection, manual review, and proof nothing leaks.
- `/edge-ai-fallback-message-planner` - **Edge AI Fallback Message Planner**: Writes fallback messages when on device AI cannot do a task: plain reason, what still works, and the next step.
- `/phone-storage-ai-cache-cleanup-planner` - **Phone Storage AI Cache Cleanup Planner**: Plans AI cache cleanup on phones: what caches exist, safe deletion order, and protecting user data from cleanup.

### Creator Commerce and Feed Driven Ads

- `/product-feed-ad-creative-sync-planner` - **Product Feed Ad Creative Sync Planner**: Plans syncing ad creatives to a live product feed so prices, stock, and images in ads never go stale.
- `/link-page-to-email-capture-planner` - **Link Page To Email Capture Planner**: Turns a link in bio page into an email capture asset: one clear offer, form placement, and follow up sequence.
- `/creator-product-launch-countdown-planner` - **Creator Product Launch Countdown Planner**: Plans a creator product launch countdown: teaser, waitlist, launch day, and the honest post launch follow up.
- `/shoppable-post-stock-truth-checker` - **Shoppable Post Stock Truth Checker**: Checks shoppable posts against real stock and price before publishing so followers never tap into a dead end.
- `/affiliate-link-rot-checker-planner` - **Affiliate Link Rot Checker Planner**: Plans checking affiliate links for rot: dead pages, changed products, and commissions quietly going to zero.
- `/creator-bundle-offer-builder-planner` - **Creator Bundle Offer Builder Planner**: Builds a creator bundle offer: anchor product, bonuses that solve adjacent problems, and honest value framing.
- `/comment-to-cart-question-answer-planner` - **Comment To Cart Question Answer Planner**: Plans answering buying questions in comments fast: sizing, shipping, returns, with links that match the answer.
- `/live-drop-waitlist-recovery-planner` - **Live Drop Waitlist Recovery Planner**: Plans recovering waitlist demand after a live drop sells out: honest restock news, alternatives, and fair order.
- `/creator-merch-size-return-reducer-planner` - **Creator Merch Size Return Reducer Planner**: Reduces merch size returns: fit guidance, model measurements, exchange flow, and data from past returns.
- `/sponsor-product-feed-approval-planner` - **Sponsor Product Feed Approval Planner**: Plans sponsor approval of product feed driven creatives: templates approved once, exceptions routed for review.

### Solo Founder Narrow Workflow Products

- `/narrow-workflow-wedge-finder-planner` - **Narrow Workflow Wedge Finder Planner**: Finds a narrow workflow wedge for a solo founder: one painful job, one buyer, one verifiable outcome.
- `/verifiable-handoff-product-spec-planner` - **Verifiable Handoff Product Spec Planner**: Specs a product around a verifiable handoff: input, transformation, proof output, and failure behavior.
- `/solo-founder-support-inbox-system-planner` - **Solo Founder Support Inbox System Planner**: Designs a support inbox system one founder can run: triage, templates with a human voice, and product feedback loops.
- `/waitlist-to-paid-pilot-converter-planner` - **Waitlist To Paid Pilot Converter Planner**: Converts a waitlist into paid pilots: qualification, pilot scope, success criteria, and a price conversation script.
- `/micro-product-pricing-experiment-planner` - **Micro Product Pricing Experiment Planner**: Plans pricing experiments for a micro product: one variable, sample honesty, and decision rules set in advance.
- `/founder-demo-to-onboarding-bridge-planner` - **Founder Demo To Onboarding Bridge Planner**: Bridges a founder led demo into onboarding: demo promises captured, setup checklist, first win in one session.
- `/churn-signal-interview-planner` - **Churn Signal Interview Planner**: Plans churn signal interviews: who to ask, questions that surface truth, and turning answers into fixes.
- `/solo-saas-status-page-communication-planner` - **Solo Saas Status Page Communication Planner**: Plans status communication for a solo SaaS: incident updates, honest timelines, and post incident notes users trust.
- `/product-hunt-launch-day-ops-planner` - **Product Hunt Launch Day Ops Planner**: Plans launch day operations: assets, comment responses, traffic handling, and turning visitors into trials.
- `/build-in-public-proof-post-planner` - **Build In Public Proof Post Planner**: Plans build in public posts backed by proof: metric, artifact, lesson, and the next experiment stated.

### Help

- `/skills-help-12` - **Skills Help 12**: Lists all 51 commands in Skills Pack 12 in one place.

## Honesty rules

- List only the 51 real commands above; never invent extra skills.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: /skills-help-12

Output: All 51 commands listed by theme (10 per theme across five themes, plus /skills-help-12 itself), each with its one-line description, and a reminder that every skill answers to /<command> help. Count verified: 51.
