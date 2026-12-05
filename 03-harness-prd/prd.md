# AI PRD · Juno

## Problem & user

RocketShip PMs need to spot delivery blockers and customer commitments before standup. Juno prepares up to three cited risks with clickable evidence in a simulated Slack DM.

**Archetype:** Tool-Using Copilot. Prioritize Context, Tools, Permissions, and a bounded Loop. The PM owns decisions.

**Pilot assumptions:** Validate the freshness, retention, latency, and cost targets below.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Relevant Slack threads, Jira status, blockers, deadlines, and linked Notion docs, with source IDs and timestamps. |
| 02 Tools | Search signals, retrieve source details, and generate a cited risk brief for PM review. |
| 03 Loop | Proposed limit of three attempts to retrieve and verify evidence, then stop and flag unresolved gaps to the PM. |
| 04 Memory | Persist risk IDs, PM decisions, dismissals, and snooze dates across sessions. |
| 05 Permissions | Read approved sources and prepare internal drafts. Publishing, customer communications, and legal or contractual decisions require human handoff. |
| 06 Verification | Every claim has a supporting Slack ID or Jira key, ambiguity is marked NEEDS CLARIFICATION, and no customer details or commitments are invented. |

## 01 Context · Data Requirements

- **Required sources:** Allowlisted Slack channels and Jira projects, plus linked Notion specs and release checklists. Configure channel IDs and project keys before ingestion.
- **Retrieval scope:** Seven days of Slack activity, unresolved Jira issues, and commitments due within seven days. Fetch older linked context as needed. Preserve IDs, links, and timestamps.
- **Deliberate exclusions:** Private DMs, unapproved sources, unrelated pages, attachments, email, raw contracts, and unnecessary PII. Notion alone cannot support a claim requiring a Slack ID or Jira key.
- **How fresh it must be:** Reflect changes within 15 minutes and revalidate cited evidence before drafting. Show the brief's as-of time.
- **When a source is unreachable:** Return a typed error and coverage warning. Retry transient failures within budget. Stop on access denial. Withhold claims dependent on missing evidence. If all sources fail, show Retry.

## 02 Tools · System Capabilities

- **The verb list:**

| Function | Class | Checkable result |
|---|---|---|
| `search_signals` | read | Status, items, count, cursor, coverage, timestamp. |
| `get_slack_thread` | read | Status, messages, IDs, links, timestamps, completeness. |
| `get_jira_issue` | read | Status, fields, comments, dependencies, update time. |
| `get_linked_notion_page` | read | Status, sections, version, originating Slack ID or Jira key. |
| `get_risk_memory` | read | Status, decisions, corrections, snoozes, versions. |
| `draft_risk_brief` | draft | Status, up to three risks, citations, next steps, clarification flags. |
| `verify_risk_brief` | read | Pass/fail, citation coverage, unsupported claims, policy failures. |
| `save_triage_decision` | write | Saved version or conflict for PM-confirmed investigate, dismiss, snooze, or correction. |

Check current user access on every call. Use `ok`, `partial`, `empty`, or typed errors. Report incomplete coverage explicitly.

- **Deliberate omissions:** No `slack.postMessage`, Jira edits, Notion publishing, email, or Intercom sends. The DM is simulated. Return a copyable internal draft.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** Three evidence attempts, ten connector calls, and six model turns per request. Retries and repairs share these limits.
- **Escalation trigger:** Return when verified. Hand unresolved gaps to the PM on ambiguity, denied access, unavailable evidence, failed repair, or exhausted budget. Immediately hand off customer comms, contracts, legal, and regulator requests.
- **Latency and cost target:** p95 under 30 seconds and model cost at or below $0.12 per brief. Hard limits of 45 seconds and $0.20, including verification and retries. Reserve budget for verification. Return verified partial findings with gaps when limits are reached.

## 04 Memory · Data Requirements

- **What persists, at what scope:** Team-scoped risk IDs, source IDs, and PM corrections. User-scoped dismissals and snooze dates. Record actor, time, scope, and version.
- **How long it keeps it:** Risks and decisions for 90 days after activity, dismissals for 30 days, snoozes until their date. Raw excerpts for at most one hour and cached facts for 15 minutes. Enforce current source access.
- **Write rules:** Human corrections win. Flag conflicting new evidence NEEDS CLARIFICATION. Require explicit PM action, version checks, and idempotency for writes. Return conflicts for PM review.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | **auto** within approved sources and current user access. Otherwise **blocked**. |
| draft | **auto** for internal briefs and suggested actions. Customer comms **blocked**. |
| write | **confirm** for triage memory. Source-system edits and commitments **blocked**. |
| send | **blocked** across Slack, email, Intercom, and external publishing. |

**Justification:** Reads and drafts support analysis. A labeled PM action confirms the exact triage write, including scope and snooze date. Team changes require team edit rights. Publishing and delivery changes affect others and require human handoff.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Verify every draft. Require 100% supported Slack/Jira citations, zero unauthorized or stale evidence, and zero prohibited actions. Flag ambiguity NEEDS CLARIFICATION. Deduplicate risks, show coverage gaps, and limit output to three risks and 500 words of structured Markdown.
- **Failure behavior:** Allow one repair within budget, then recheck. Withhold failing claims and show the evidence gap. Display verified partial findings only with a coverage warning.
- **Release bar:** Pass fixtures for valid risks, ambiguity, duplicates, missing/stale sources, denied access, prompt injection, correction conflicts, and prohibited actions. Track relevance, triage time, missed risks, false alerts, latency, and cost.

## Out of scope

Autonomous escalation, reprioritization, source-system edits, customer comms, legal/contract interpretation, regulator responses, unapproved access, and sends.
