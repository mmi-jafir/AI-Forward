# What a prompt should contain

Think of briefing a capable colleague who joined this morning. They can do a lot, but only with what you tell them.

## The building blocks

| Element | Guiding question | Example | When needed |
|---|---|---|---|
| **Role** | As whom should it act? | "Act as a purchasing coordinator." | Recommended for most work tasks |
| **Goal** | What do you want done? | "Draft an email that asks for a new delivery date." | Always |
| **Context** | Why, and for whom? | "The order is two weeks late. We want to keep the relationship." | Almost always |
| **Source** | What material should it use? | "Use only the notes below." | When facts matter |
| **Limits** | What must it do or avoid? | "Under 150 words. Don't promise anything." | When there are boundaries |
| **Format** | What should the answer look like? | "A subject line and three short paragraphs." | When layout matters |
| **Example** | What does good look like? | "Match the tone of this earlier email: ..." | When style is hard to describe |
| **Uncertainty** | What if information is missing? | "Mark gaps in [brackets]. Don't guess." | For factual work |

**Choosing a role:** name a job that fits the task and, if useful, the reader: "Act as an HR adviser writing for new managers." A role shapes tone and focus. It does not give the tool real expertise or authority, and grand titles add little.

Microsoft describes four parts for Copilot: goal, context, source and expectations. We add a role, and our "limits", "format" and "example" are what it calls expectations. See the [comparisons](02-comparisons.md).

## A layout that works

Short labelled lines are easy to write, reuse and check.

```text
Role: Act as a purchasing coordinator writing to a long-term supplier.
Goal: Draft a reply to a supplier about a late order.
Context: The order is two weeks late. We want to keep a good relationship.
Source: Use only these notes: [paste notes that are safe to share]
Limits: Under 150 words. No promises or legal statements.
Format: Subject line, then three short paragraphs.
If unsure: Ask me, or mark the gap in [brackets].
```

Put long material between clear markers, such as `--- notes start ---` and `--- notes end ---`, so the tool can tell your instructions from the content.

## Short is fine

A simple task needs a simple prompt. "Suggest five titles for this newsletter" is enough. Add detail when the answer would otherwise miss.
