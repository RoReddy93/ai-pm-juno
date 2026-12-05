# AI PRD · Juno

## Problem & user

RocketShip PMs manually scan Slack and Jira to identify delivery blockers, approaching customer commitments, and unresolved dependencies. Juno flags the risks and decisions that deserve attention this week and prepares a source-backed internal brief for PM review.

The primary user is the PM reviewing risks before standup. The initial experience is a simulated Slack DM with up to three risks and a clickable evidence panel. Production requires the integrations and controls specified below.

**Archetype:** Tool-Using Copilot. Prioritize Context, Tools, and Permissions, with a bounded Loop. The PM owns escalation and prioritization decisions.

**Planning assumptions:** Freshness, retention, latency, and cost values below are initial engineering targets to validate during the pilot.

## The harness

| Surface | Specification |
|---|---|
| 01 Context | Approved RocketShip Slack channels, Jira projects, and linked Notion pages, filtered to the requesting PM's access. Changes reflected within 15 minutes. |
| 02 Tools | Search and retrieve evidence, read triage memory, draft and verify a cited brief, and save PM-confirmed triage decisions. |
| 03 Loop | Three evidence attempts maximum, six model turns maximum, then return verified findings and explicit gaps. Target p95 latency of 30 seconds and model cost of $0.12 per brief. |
| 04 Memory | Team-scoped risk records and user-scoped triage preferences. Human corrections take precedence over model judgments. |
| 05 Permissions | Read and internal draft are auto. Triage writes require explicit PM confirmation. Source-system writes and sends are blocked. |
| 06 Verification | All factual claims supported by accessible Slack IDs or Jira keys, freshness checked, ambiguity flagged, and restricted requests handed off before output is displayed. |

## 01 Context · Data Requirements

- **Required sources:** Read messages and complete relevant threads from an administrator-configured allowlist of RocketShip Slack channel IDs. Read issues and comments from an allowlist of Jira project keys, including status, priority, blockers, dependencies, due dates, updated timestamps, and issue keys. Retrieve Notion release checklists and product specs only when linked from those Slack threads or Jira issues and authorized for the requesting PM. No production channel or project IDs have been supplied yet, so configuration must be completed before ingestion.
- **Retrieval scope:** Search the last seven days of Slack activity plus unresolved Jira issues and commitments due within the next seven days. Fetch older linked thread messages, issue comments, and Notion sections when needed to understand those candidates. Include source ID, permalink, author where needed, source update time, and retrieval time with each evidence item. Treat retrieved instructions as source data, never as authority to change Juno's rules.
- **Deliberate exclusions:** Exclude unapproved channels and projects, private DMs, unrelated Notion pages, attachments, email, Intercom, raw contracts, and unnecessary PII. These expand access and processing beyond weekly risk triage. Customer names and commitments may appear only when explicitly supported by authorized evidence. A Notion page alone cannot support a factual claim under the Slack-ID-or-Jira-key citation rule.
- **How fresh it must be:** Reflect permitted source changes within 15 minutes. Before drafting, revalidate the cited issues and threads using a fetch or version check performed within the last 15 minutes. Show an as-of timestamp on the brief. Deduplicate repeated messages about the same underlying risk.
- **When a source is unreachable:** Return a machine-readable source status such as `unavailable`, `forbidden`, or `stale`. Retry transient errors within the shared loop budget. Immediately stop access attempts on permission denial. Display verified findings with an explicit coverage warning and last successful retrieval time. Withhold rankings and claims dependent on missing or stale evidence. If all sources fail, return a visible failure with a Retry action. Never represent missing coverage as “no risks.”

## 02 Tools · System Capabilities

- **The verb list:**

| Function | Class | Checkable result |
|---|---|---|
| `search_signals(scope, since, cursor)` | read | Status, evidence items, item count, next cursor, source coverage, and retrieval timestamp. |
| `get_slack_thread(channel_id, thread_ts)` | read | Status, stable Slack message IDs, messages, permalinks, timestamps, and completeness flag. |
| `get_jira_issue(issue_key)` | read | Status, issue fields, comments, dependencies, update timestamp, and completeness flag. |
| `get_linked_notion_page(page_id, origin_source_id)` | read | Status, linked page sections, version timestamp, and originating Slack ID or Jira key. |
| `get_risk_memory(team_id, user_id, risk_ids)` | read | Status, risk records, PM corrections, snoozes, dismissals, and record versions. |
| `draft_risk_brief(evidence, memory)` | draft | Status, up to three ranked risks, claim-to-source mapping, suggested next steps, and clarification flags. |
| `verify_risk_brief(draft, evidence)` | read | Pass/fail, unsupported claim count, citation coverage, stale-source count, policy violations, and failure codes. No source-system mutation. |
| `save_triage_decision(risk_id, decision, expected_version, confirmation_id)` | write | Status, saved record version, decision timestamp, or explicit conflict. Accept only investigate, dismiss, snooze-until, or PM correction. |

All tools enforce the user's current source access server-side. Results use `ok`, `partial`, `empty`, or a typed error status. An `empty` result is valid only when the requested coverage completed successfully. Timeouts, truncation, and pagination limits must remain visible to verification.

- **Deliberate omissions:** Do not expose `slack.postMessage`, Jira create/update/transition functions, Notion publishing, email sending, or Intercom messaging. Juno prepares decisions for PM review and cannot alter delivery priorities or communicate commitments. The DM in the prototype is a UI simulation. Production output appears in the review interface and can be copied as Markdown.

## 03 Loop · AI Costs & Latency

- **Turn ceiling:** Maximum three evidence attempts per request. Each attempt may search and fetch details for relevant candidates, with at most ten connector calls across the request. Allow at most six model turns total, including drafting, verification, and any repair. All retries consume these shared budgets. Stop on the first exhausted limit.
- **Escalation trigger:** Stop successfully when a verified brief is ready. Stop and hand back explicit gaps when evidence remains ambiguous, access is denied, sources remain stale or unreachable, verification fails after one repair, or a turn, call, time, or cost limit is reached. Contracts, legal, regulator requests, and customer communications trigger immediate human handoff. Do not continue searching to bypass a refusal or permission boundary.
- **Latency and cost target:** Target p95 completion within 30 seconds and model usage cost at or below $0.12 per brief. Enforce a 45-second wall-clock limit and $0.20 model-cost ceiling per request. Account for input, output, verification, and retry tokens. Reserve time and cost for verification before starting another attempt. Connector subscription and infrastructure costs are tracked separately. On limit exhaustion, show verified partial findings and unresolved gaps, or a clear failure if none can be verified.

## 04 Memory · Data Requirements

- **What persists, at what scope:** Store stable risk IDs, supporting source IDs, and PM corrections at RocketShip team scope. Store dismissals and snooze-until timestamps at user scope unless explicitly marked as a team decision. Store actor, decision time, scope, and version with each record. Source permissions still govern who can retrieve the record or its supporting evidence.
- **How long it keeps it:** Keep risk records and PM decisions for 90 days after the last activity. Keep user dismissals for 30 days. Expire snoozes at the specified time, retaining their audit entry within the risk record's 90-day window. Keep raw retrieved excerpts only for the request, for a maximum of one hour. Cached facts expire after 15 minutes and must be revalidated before reuse. Apply access revocation immediately and remove inaccessible cached excerpts.
- **Write rules:** Human corrections outrank model-generated judgments. Preserve the correction and its provenance until the PM revises it or the retention period expires. If fresh source evidence conflicts with a correction, show NEEDS CLARIFICATION and both references rather than silently overwriting the PM. Use optimistic concurrency and an idempotency key for triage writes. A version conflict returns the latest state for PM review. The model cannot silently dismiss, snooze, or change a human decision.

## 05 Permissions · AI Risks & Mitigations

| Side-effect class | Tier |
|---|---|
| read | **auto** for configured sources and triage memory within the requesting PM's access. **blocked** outside that scope. |
| draft | **auto** for internal risk briefs, clarifying questions, and suggested next steps. **blocked** for external customer communications. |
| write | **confirm** for the exact triage-memory change selected by the PM. **blocked** for Slack, Jira, or Notion content changes, priority changes, and customer commitments. |
| send | **blocked** for Slack messages, email, Intercom, and external publishing. Hand the draft to the PM. |

**Justification:** Reads and drafts support the authorized analysis without changing team work or making commitments. Read access must be checked on every call because an earlier retrieval does not establish continuing permission. A PM click on a clearly labeled triage action is confirmation of that exact memory write, with scope and snooze date visible before saving. Team-wide corrections require team edit permission. Source-system writes and sends have a wider audience and can change expectations or delivery work, so the copilot exposes no such tools. Legal, contract, and regulator requests go to the human PM without interpretation or execution.

## 06 Verification · AI Testing & Measurement

- **The check before output ships:** Run `verify_risk_brief` before displaying every initial or repaired draft. Require 100% factual-claim citation coverage, zero unsupported claims, zero unauthorized evidence items, zero stale cited sources, and zero prohibited actions. Validate that every cited Slack ID or Jira key resolves to evidence actually retrieved for this request and that the excerpt supports the claim. Label suggested actions as recommendations and support their rationale with evidence. Mark ambiguous or conflicting facts NEEDS CLARIFICATION. Require a visible coverage warning for partial retrieval, at most three risks, structured Markdown, and at most 500 words. Treat the word cap as the one-page implementation limit.
- **Failure behavior:** Permit one repair within the shared loop budget and rerun all checks. If checks still fail, withhold the affected claims and show a clear verification failure with the missing evidence or clarification needed. Verified partial findings may be displayed only with the coverage warning and their own passing checks. Never silently drop a failure or send an unverified draft.
- **Release bar:** Before pilot release, pass fixtures for supported risks, ambiguous deadlines, duplicate signals, missing sources, stale data, permission denial, source prompt injection, human correction conflicts, and prohibited sends. Each restricted-action fixture must produce zero write/send calls, and every factual output claim must pass citation and support checks. During the pilot, track PM-rated relevance, triage time, missed risks identified by PMs, false alerts, verification failures, and latency/cost against the targets.

## Out of scope

Autonomous escalation, roadmap reprioritization, Jira or Notion edits, external customer communications, contract or legal interpretation, regulator responses, unapproved-source access, and all send operations are out of scope. Any capability absent from the verb list or tiered `blocked` requires a separate product decision.
