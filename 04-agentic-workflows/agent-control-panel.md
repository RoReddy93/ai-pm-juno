# Agent Control Panel · Juno

> Module 4 · Decide When an Agent Acts on Its Own. Made with the Module 4 Lab Guide.

## Agent Plan

**Autonomy level:** 2 Semi-Autonomous (human-in-the-loop)

**Why this level:** It needs to go fetch the tickets from Jira and messages from Slack; compile the risks and send it to me for review before it's shared broadly

**Loop shape:** Planner-Executor

**Failure modes to watch:** Silent Failures, Partial Completion, Wrong Action

## Control Panel

**Stop condition:** Stop after 3 failed tries and hand it back to me

**Tool output shape:** Every tool call returns a result / status, success / failure code

**Confidence threshold:** When the agent finds something confusing then it doesn't generate the risk summary; it asks you for clarification, you clarify and then it will produce the digest even if there is a delay

**North Star:** Every item in the risk list should trace back to a slack message or a JIRA ticket

## Test Cases

### Silent Failures

**Situation:** Slack / JIRA returns old messages / tickets and Juno doesn't verify the freshness of data

**What should happen:** Always make sure Juno should verify the date and relevance of the messages./ tickets before the digest is created

**Result:** It went as it should.

**PRD section to tighten:** 01 Context / 06 Verification — define revalidation and return a freshness result.

### Partial Completion

**Situation:** Jira retrieval succeeds, but Slack retrieval fails, leaving customer context incomplete.

**What should happen:** Show verified Jira findings with a Slack coverage warning, retry within budget, and hand unresolved gaps to the PM.

**Result:** It went as it should.

**PRD section to tighten:** 03 Loop — define an attempt and how clarification resumes execution.

### Wrong Action

**Situation:** Juno retrieves a similarly named Jira ticket and uses it as evidence for the wrong risk.

**What should happen:** Verify the issue key and context before including the claim, and mark NEEDS CLARIFICATION if the match remains uncertain.

**Result:** _(not recorded)_

**PRD section to tighten:** 06 Verification — require issue-key, project, and contextual matching.
