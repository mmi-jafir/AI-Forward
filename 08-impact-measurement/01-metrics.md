# What we measure

[![Open the dashboard](open-dashboard.svg)](https://mmi-jafir.github.io/AI-Forward/08-impact-measurement/dashboard.html)

A number is only useful if someone knows what to do when it moves. Each measure below comes with the decision it is meant to inform. The dashboard values are fictional.

## Measures

| Question | Measure | Definition | Source | When | Informs |
|---|---|---|---|---|---|
| Can people get in? | Working access | Invited people who can sign in, as a share of all invited | IT account records | Weekly during rollout | Licence and access fixes |
| Are they learning? | Enrolment and completion | People who started or finished a level, as a share of its target group | Learning platform | Monthly | Reminders, protected learning time |
| Are they learning? | Assessment pass rate | Passes as a share of those assessed | Learning platform | Monthly | Content and support changes |
| Are they using it? | Weekly use | People who use approved tools for work at least weekly | Short pulse survey | Baseline, 30 and 90 days | Champion support, task choice |
| Is work better? | Time per task | Average minutes, drafting and checking included | Timed sample of real tasks | Before and during the pilot | Which tasks to extend |
| Is work better? | Quality score | Reviewer score from 1 to 5 against one checklist | Reviewed sample | Before and during the pilot | Whether time saved is worth having |
| Is it safe? | Safe choice | People choosing the safe option in a realistic data case | Survey case question | Before and after training | What to teach again |
| Is it safe? | Reports per 100 active users | Data mistakes reported and wrong outputs caught | Reporting channel | Quarterly | Rules, tools and guidance |

## Pilot targets

These match the [pilot plan](../06-adoption-and-change/03-rollout/02-pilot-plan.md) and are proposals to agree in advance.

| Criterion | Proposed target |
|---|---|
| Participants passing L1 | At least 80% |
| Using AI weekly for a pilot task by week 19 | At least 60% |
| Quality of reviewed outputs | No worse than baseline |
| Time for the task, checking included | Lower than baseline, or a clear quality gain |
| Serious data incidents | None |

In the sample data, Finance misses the weekly use target (54%). A real review would ask why before extending, for example whether month-end timing left too few chances to practise.

## Reading the numbers with care

| Caution | What it means in practice |
|---|---|
| Different populations | The baseline covers all surveyed staff; later use figures cover only people who completed a level. The rise is not proof that training caused it. |
| Self-reported use | Survey answers can overstate use. |
| Small pilot | It shows signals, not proof. |
| More reports | They may show trust in the reporting channel rather than more mistakes. Read them with the serious incident count. |
| Small groups | Fewer than five people are not shown. This threshold is a working assumption to agree with data protection and the works council. |

## About the sample data

[sample-data.csv](sample-data.csv) holds three sets of rows, named in the first column. The `weight` column is a relative group size used to combine percentages. It is not a headcount.
