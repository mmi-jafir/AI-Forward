# Hallucinations: when AI sounds right and is wrong

A colleague asks an assistant for the source of a figure. Back comes a report title, an author and a page number. It all looks in order. Then they search for the report, and it does not exist.

A **hallucination** is output that is presented as fact but is false or has no basis in the source. It is not a lie, because the tool does not intend anything. It is a result of how the answer is built: piece by piece, from what is likely to fit.

## What it looks like

| Type | Example | How to catch it |
|---|---|---|
| Fabricated fact | A date or figure that appears nowhere | Find it in a trusted source |
| Fabricated source | A report, web link or court case that does not exist | Open the link and confirm the title and author |
| Changed detail | "18 of 24" becomes "all 24" | Compare numbers, names and dates with the original |
| Added claim | A summary says the project "was a success", but the source does not | Ask which sentence in the source says so |
| Wrong attribution | A real quotation given to the wrong person | Search the document for the exact words |
| False account of its own work | "I have checked all the files" when some were not read | Ask what it opened, and check a sample yourself |

## Why it happens

| Cause | What it looks like in practice |
|---|---|
| The information was never there | You ask about an internal rule the tool cannot see, and it fills the gap with a typical rule |
| The information is newer than the training | It describes last year's version as current |
| The question assumes something false | "Why did sales fall in May?" when they did not fall. It may explain the fall anyway |
| Too much material at once | A very long file, where parts receive less attention |
| Pressure to answer | A request that leaves no room for "I don't know" |

## How to reduce it

These habits lower the risk. None of them removes it.

| Habit | What to write | Why it helps |
|---|---|---|
| Give the source | "Use the text below." | The tool has something to work from |
| Set the boundary | "Use only this document. If the answer is not in it, say so." | It discourages gap filling |
| Allow uncertainty | "If you are unsure, tell me which point and why." | "I don't know" becomes an acceptable answer |
| Ask for quotations first | "List the exact sentences that answer this, then summarise them." | You can see what the answer rests on |
| Ask neutral questions | "What happened to sales in May?" | It does not build in an assumption |
| Work in smaller pieces | Share one section at a time | Less is overlooked |

Anthropic recommends several of these, including letting the model say it does not know and grounding answers in direct quotations. See [reducing hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations) (checked 25 December 2026).

## Long documents: share the part that matters

Uploading a large PDF and asking "what does it say?" feels efficient. It is often the weaker choice. Microsoft notes that with long documents Copilot may concentrate on the beginning and miss later parts, and suggests splitting them, especially for summaries. See [how document length affects Copilot responses](https://support.microsoft.com/en-us/microsoft-365-copilot/how-reference-and-document-lengths-affect-copilot-responses) (checked 25 December 2026). Limits differ between tools and change over time, so a long file is not always a problem. It is a reason to check more carefully.

| Usual | Good | Better |
|---|---|---|
| Upload the whole 80-page handbook and ask about parental leave | Upload the handbook and ask it to find the parental leave section | Copy in the parental leave section only, ask your question, request the supporting sentence and check it in the handbook |

For a summary of a whole long document: split it by chapter, summarise each part with the same instructions, then combine the summaries and check the key points against the original.

## How to check, in proportion

1. **Mark** every name, number, date, quotation and source.
2. **Trace** each one to something you trust.
3. **Look for what is missing**, not only for what is wrong.
4. **Ask a person who knows** when the stakes are high.

## Easily confused

| Pair | The difference |
|---|---|
| Hallucination and outdated information | A **hallucination** has no sound basis. **Outdated** information was once correct. Both need a current source |
| Hallucination and bias | A **hallucination** is false content. **Bias** is a slanted pattern, which can appear even when every fact is true |
| Citation and verification | A **citation** says where something should be found. **Verification** is going there and reading it |

## Common misunderstandings

| You may hear | What is closer to the truth |
|---|---|
| "Newer tools don't hallucinate." | Better tools can make fewer errors. They still make them |
| "It gave a link, so it is checked." | A link can be wrong or can point to a page that does not support the claim |
| "I can ask it whether it made that up." | It may apologise or insist, and neither proves anything. Check the source |
| "A good prompt solves it." | A good prompt lowers the risk. Checking is still needed |

## Try it

Give an approved tool a short public text and ask a question the text cannot answer. First ask plainly. Then add "If the text does not say, tell me so." Compare the two replies.
