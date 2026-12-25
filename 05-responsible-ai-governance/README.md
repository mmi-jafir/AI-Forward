# 05 Responsible AI and governance

Trust is slow to build and quick to lose. A single careless paste or an unchecked answer can undo months of good work. This folder sets out how we use AI so that colleagues, clients and applicants can rely on us.

> Part of an illustrative programme for a fictional medium to large German company. It is not legal advice.

## What's inside

| Document | Guiding question | Primary audience |
|---|---|---|
| [01-policy.md](01-policy.md) | What are the rules? | All colleagues |
| [02-risky-vs-responsible.md](02-risky-vs-responsible.md) | What do the rules look like in daily work? | All colleagues |
| [03-legal-overview.md](03-legal-overview.md) | Which laws matter in the EU and Germany? | Leaders, legal, works council |
| [04-approval-checklist.md](04-approval-checklist.md) | How is a new AI use approved? | Anyone proposing one |

## How to use it

```mermaid
flowchart TD
    A[New idea for AI use] --> B{Already an approved use?}
    B -- Yes --> C[Follow the policy]
    B -- No --> D[Complete the checklist]
    D --> E{Risk level}
    E -- Low --> F[Manager agrees]
    E -- Medium --> G[IT and data protection review]
    E -- High --> H[Legal, data protection, works council and leadership]
    E -- Prohibited --> I[Stop]
```

Tool-specific rules are in the [tool guides](../04-curriculum-and-assessment/07-tool-guides/README.md), including [connectors and data sharing](../04-curriculum-and-assessment/07-tool-guides/03-connectors-and-data.md).
