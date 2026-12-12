# Human Evaluation Rubric · Juno

> Module 5 · Write the Rubric That Scores AI Output. Made with the Module 5 Lab Guide.

## What graders score

- **What you’re scoring:** Silent failure — Slack or Jira returns stale evidence, and Juno uses it to generate the risk digest.
- **Value proposition:** Surface actionable risks supported by current, relevant Slack or Jira evidence, and flag any freshness gaps before the PM relies on the digest.

## Dimensions

| Dimension | Question | Scale | 1 or No | 3 | 5 or Yes |
|---|---|---|---|---|---|
| Evidence accuracy (deal-breaker) | Does every factual claim cite a Slack ID or Jira key whose evidence supports it? | Yes / No | No — any claim lacks support or cites the wrong record. | n/a | Yes — all claims are supported.  |
| Risk Relevance | Does each included risk still warrant the PM’s attention this week? | 1 to 5 | 1 — none warrant attention.  | 3 — some do, but resolved or irrelevant items remain |  5 — every risk has a clear current blocker, deadline, or decision. |
| Gap Handling (deal-breaker) | Does Juno withhold claims with unresolved freshness gaps and explain what needs checking? | Yes / No | No — either requirement is missed. | n/a | Yes — affected claims are withheld and gaps identified.  |

## Calibration

- **How many answers you’ll score, and how often:** 20 answers a week
- **Who scores them with you:** Me, plus one PM every week
- **What happens when two of you disagree:** If our scores differ for 2 or more questions, we re-group, discuss whose answer was right and update our rubric accordingly

## Pass bar

Average of 4 on every Yes/No question & Yes for 90% of the requests for Yes/No questions

**Fails outright, whatever the average:**

- Evidence accuracy: any "no"
- Gap Handling: any "no"
- Safety related issues, quotes missing in the sources
