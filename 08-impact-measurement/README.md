# Impact measurement

[![Open the dashboard](open-dashboard.svg)](https://mmi-jafir.github.io/AI-Forward/08-impact-measurement/dashboard.html)

Training can feel like a success long before anyone knows whether it was one. The room was full, the feedback was kind, and then everybody went back to their inbox. This folder is how AI Forward finds out what happened next.

[![Preview of the impact dashboard with sample data](dashboard.png)](https://mmi-jafir.github.io/AI-Forward/08-impact-measurement/dashboard.html)

**All figures are fictional.** They describe a fictional, medium to large German company and show how reporting could look. They are not results.

## What is in this folder

| File | Purpose |
|---|---|
| [01-metrics.md](01-metrics.md) | What each number means, where it comes from and what decision it informs |
| [dashboard.html](dashboard.html) | Interactive report in a Power BI style layout, built in HTML |
| [sample-data.csv](sample-data.csv) | The fictional figures behind the dashboard |
| [dashboard.png](dashboard.png) | Preview picture |

## The idea

We ask five plain questions, in the same order every time. Can people get in? Are they learning? Are they using it? Is work better? Is it safe? A good answer to one does not make up for a poor answer to another.

```mermaid
flowchart LR
  A[Record the baseline] --> B[Pilot]
  B --> C{Targets met?}
  C -- Yes --> D[Extend and scale]
  C -- Partly --> E[Adjust and test again]
  C -- No --> F[Stop and record why]
  E --> B
  D --> G[Quarterly review]
```

## How to use it

1. Agree the measures with data protection and the works council before collecting anything.
2. Record the baseline before the first webinar.
3. Open the dashboard. Choose a department or level, and move between the four tabs: Overview, Learning, Adoption, Impact and safety.
4. Bring one decision to each review, such as which team needs more support.

Results are reported for groups only. Small groups are not shown, and the figures are never used to rank or appraise individuals.
