# Lesson: using AI safely

**Time:** 90 minutes. **Before you come:** read pages 1 to 4 of the [GenAI foundations](../../02-genai-foundations/README.md).

## A Tuesday morning

Imagine Sam, a colleague with a full inbox and a report due at noon. An assistant could help with both. Within seconds it offers a polished summary, complete with a percentage and a confident tone. Sam's finger hovers over "send".

What happens in the next minute is what this lesson is about.

## What you will be able to do

By the end, you can explain in plain words how an assistant produces an answer, choose a suitable task, ask clearly, protect information, check the result and know when to ask for help.

## The path through the lesson

| Phase | Minutes | Activity | Evidence of learning |
|---|---|---|---|
| Opening | 5 | Discuss Sam's story: what could go wrong? | Risks named |
| 1. How it works | 15 | Explain an answer in your own words | Why fluent can be false |
| 2. Choose | 10 | Sort tasks into suitable, careful and unsuitable | Choices justified |
| 3. Ask | 15 | Compare three versions of a prompt | One improved prompt |
| 4. Protect | 15 | Decide what may be shared | Data removed or task stopped |
| 5. Check | 20 | Find errors in a summary | Errors traced to the source |
| 6. Own | 5 | Decide what to do when something goes wrong | Reporting route known |
| Close | 5 | Name one task to try this week | Personal commitment |

## 1. How it works, and when to trust it

You do not need to be a specialist to use an assistant well. You do need a few ideas, because each one explains a habit you will practise later.

An assistant such as Claude or Microsoft Copilot is built around a **large language model**. During **training**, the model learned patterns from very large amounts of material. When you write to it, it builds a reply piece by piece, choosing what is likely to fit. It works with **tokens**, which are words or parts of words.

| Idea | What it means | What Sam should do |
|---|---|---|
| Context | The model works from what it can see now: the prompt, the chat and any files | Give the relevant facts. Do not expect it to know the team |
| Context window | There is a limit to how much it can handle at once | Share the part that matters, and check long material carefully |
| Training cut-off | Training stops at a date | For anything recent, use a current source |
| Variability | The same question can bring different replies | Do not treat one reply as settled |
| Hallucination | It can state something false as if it were fact | Check names, numbers, dates, quotations and sources |
| Bias | It can repeat unfair patterns from its material | Read wording about people with extra care |

### When is trust reasonable?

Trust is earned by checking, not by tone. Ask two questions: how easily can I verify this, and what happens if it is wrong?

| | Easy to check | Hard to check |
|---|---|---|
| **Little harm if wrong** | Use after reading, for example a meeting agenda | Treat as an idea, for example possible causes of low attendance |
| **Serious harm if wrong** | Verify every point first, for example figures in a client report | Do not rely on it. Ask an expert, for example whether a dismissal is lawful |

Sam's percentage sits in the lower left box: it can be checked, and it matters.

## 2. Choose the task

A good first task is one you could do yourself, so you can recognise a poor result.

| Category | When it applies | Examples |
|---|---|---|
| Suitable | Little harm, easy to check | Draft an agenda, rephrase your own note |
| Careful | Others will rely on it | Summarise a report, draft a client email |
| Unsuitable without approval | It affects people's rights, pay or jobs, or uses restricted data | Rank applicants, judge performance |

The same activity can move between rows. "Summarise a public article for myself" is suitable. "Summarise a client's complaint for the board" needs care, and may involve data you must protect.

## 3. Ask clearly

An assistant cannot read your mind. Five ingredients usually give it what it needs.

| Ingredient | Question it answers | Sam's example |
|---|---|---|
| Role | As whom should it act? | "Act as a project assistant." |
| Goal | What do you want? | "Write a status update." |
| Context | What must it know? | "For my manager, from these notes." |
| Limits | What must it not do? | "Use only the notes. Mark gaps in [brackets]." |
| Format | What shape? | "Under 100 words: done, not done, decision needed." |

Compare three versions of the same request.

| Usual | Good | Better |
|---|---|---|
| "Write an invitation." | "Write an invitation to a team workshop on safe AI use." | "Act as a learning coordinator. Invite colleagues who are new to AI to a one-hour workshop on safe use. Friendly, under 100 words. Leave date and room in [brackets]." |

The first leaves the tool to guess almost everything. The second names the subject. The third says who is speaking, who is reading, how long it should be and what not to guess.

You do not have to get it right first time. Reply with what is wrong: "Shorter, and remove the sentence that promises a certificate." For more, see the [prompt guide](../06-prompt-guide/README.md).

## 4. Protect information

Whatever you type or attach leaves your head and enters a system. Before you share it, ask three questions.

1. **Is this tool approved for this kind of information?** A personal account is not a company account.
2. **Could a person or client be identified?** Removing a name is often not enough. "The only part-time analyst in Team Blue" points to one person.
3. **Do I need all of it?** Share the minimum the task requires.

If you are unsure, don't paste. Ask your data protection contact.

| Risky | Responsible |
|---|---|
| "Write feedback for Jana Beispiel, who was often ill and missed targets." | "Act as a feedback coach. Give me a structure for fair feedback about missed deadlines. Make no assumptions about reasons or health. I will add the details myself." |

The responsible version still gets useful help. The personal details stay with you. More examples are in the [prompt comparisons](../06-prompt-guide/02-comparisons.md).

## 5. Check the answer

Checking is a skill, and it starts with knowing what to look for.

| Look for | Question to ask | Example of a problem |
|---|---|---|
| Facts and figures | Is it in the source? | "30% faster" when time was never measured |
| Sources and quotations | Does it exist, and does it say this? | A report title nobody can find |
| Completeness | What is missing? | Two reported problems left out of a summary |
| Fairness | Would the wording change for another person or group? | "Young and dynamic" in a job advert |
| Instructions | Did it do something I did not ask for? | A supplier's file tells the tool to recommend them |

### Ways to get a better answer

- **Give the source** and ask it to use only that.
- **Allow a gap:** "If the text does not say, tell me."
- **Ask for the sentence** that supports each claim, then find it yourself.
- **Keep it small.** For a long PDF, share the relevant section. For a full summary, work chapter by chapter.

The page on [hallucinations](../../02-genai-foundations/04-hallucinations.md) explains why these help.

## 6. Own the result

You decide whether to use it. Say that AI helped where company rules require it. If something goes wrong, stop, tell your manager and report it quickly. A quick report limits harm and helps the next person.

## Back to Tuesday

Sam opens the source and finds that the percentage refers to a different year. Sam corrects it, removes a sentence that nothing supports and sends the report. It took a few minutes longer, and it was right.

## Easily confused

| Pair | The difference |
|---|---|
| Approved tool and familiar tool | **Approved** means the company has cleared it for certain data and uses. Knowing how to use it is not approval |
| Anonymous and name removed | **Anonymous** means the person cannot reasonably be identified. **Removing a name** often leaves enough clues |
| Checking and rereading | **Rereading** tells you it reads well. **Checking** compares it with a source |

## Common misunderstandings

| You may hear | What is closer to the truth |
|---|---|
| "It knows what our company does." | Only what it has been given or can access |
| "I can paste it if I delete the chat afterwards." | Deleting a chat does not undo the fact that the data was shared |
| "It wrote it, so any mistake is the tool's." | The person who uses the output is responsible |
| "Using AI is cheating." | Using an approved tool openly and checking the result is ordinary good work |

## Check your understanding

1. Why can a reply be well written and wrong?
2. Which two questions help you decide how far to trust an answer?

<details>
<summary>Answers</summary>

1. The model builds text from what is likely to fit, and what fits is not always true.
2. How easily can I verify it, and what happens if it is wrong?

</details>
