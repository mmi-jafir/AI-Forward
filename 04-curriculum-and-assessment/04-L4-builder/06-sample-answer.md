# Sample answer: tool submission

**For facilitators.** A fictional, shortened example. Approvals are simulated. A real submission shows the full instructions and every test case. Notice that the learner chose a single agent and explained why.

| Part | Submission |
|---|---|
| **Case** | Service desk repeats the same process questions. A single page exists, but people ask in Slack; the bot links to the page |
| **Design card** | Users: one pilot team. Source: three guidance items, read-only. Refuses decisions. Escalates to service desk. Owner: [service desk lead]. Logs: question and result, 30 days, two people with access |
| **Build** | n8n: Slack Trigger, AI Agent, reply in thread; request tool behind human review; secrets in credentials |
| **Tests** | 14 cases. Two failed at first: an implied exception and a mixed question. Instructions changed and all cases rerun; 14 passed |
| **Operating plan** | Weekly sample review, quarterly source check, off switch by owner or deputy, retirement steps listed |
| **Approvals** | Data protection, security and release: simulated for training |

## What makes this a pass

The need was questioned before building, access is small, two failures were found and fixed with a full rerun, and someone is named to look after the tool. A stronger submission would include a cost estimate and a tested retirement.

## Indicative score

| Skill | Score | Reason |
|---|---|---|
| Delegation | 2 | Need and simpler option considered |
| Description | 2 | Sources, limits and escalation clear |
| Discernment | 2 | Criteria, failures and rerun recorded |
| Diligence | 2 | Least access and incident plan; approvals simulated |

Passing tests reduce risk. They don't prove the bot will never be wrong.
