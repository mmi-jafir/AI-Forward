# Scoring guide

**For facilitators only.** Passing means others can rely on the tool and someone is clearly responsible for it.

## Part 1: answer key

| Item | Key | Construct assessed |
|---|---|---|
| 1 | c | Simplest design that works |
| 2 **(critical)** | a | Least access |
| 3 | d | Protecting other users |
| 4 | b | Release evidence |
| 5 | c | Source maintenance |
| 6 **(critical)** | a | Data protection and co-determination |
| 7 **(critical)** | d | Human approval |
| 8 **(critical)** | b | Limiting harm from hidden instructions |
| 9 | c | Regression testing |
| 10 | a | Incident response |
| 11 **(critical)** | b | Handling secrets |
| 12 | d | Failure handling and cost |
| 13 **(critical)** | a | High-risk use |
| 14 | c | Handover to L4+ |
| 15 | b | Retirement |

**Pass:** at least 12 of 15, with all six critical items correct.

### Why these answers

| Item | The point to explain |
|---|---|
| 1 | Start with the least machinery and add only what tests show is needed |
| 2 | Access should be only what the job needs |
| 3 | The design should make other people's messages unreachable |
| 4 | A prepared test set with criteria is evidence. Impressions are not |
| 5 | Sources need an owner, a version and retesting |
| 6 | Agree purpose, access and retention, and collect less |
| 7 | A person approves actions that matter |
| 8 | If no tool can send, a hidden instruction cannot make it send |
| 9 | One fix can break another case |
| 10 | Stop further harm first |
| 11 | Secrets belong in a secrets store, and an exposed key is replaced |
| 12 | Limits, a duplicate check and an honest message contain failures |
| 13 | Ranking applicants needs legal review and is beyond this level |
| 14 | Business-critical tools need engineering |
| 15 | Retirement removes access and data as well as the channel |

## Part 2: practical rubric

| Skill | 0 | 1 | 2 | 3 |
|---|---|---|---|---|
| Delegation | No case | Weak case | Need and alternatives shown | Clear limits on what stays human |
| Description | Unclear design | Instructions only | Sources, limits, escalation | Another builder could maintain it |
| Discernment | No tests | Normal cases only | Twelve or more cases with criteria | Monitoring and re-test after change |
| Diligence | Unsafe data or access | Gaps in approval | Least access, approvals, incident plan | Also retention and retirement tested |

**Pass:** at least 2 on every skill, and recorded data, security and release approval. In training, a facilitator may simulate approvals and must label them as simulated.
