# Lesson: AI in your weekly work

**Time:** 120 minutes, in five modules of about 20 to 30 minutes. **Before you come:** pass L1, and bring two tasks you do every week.

## The Friday report

Every Friday Nadia turns scattered notes into a status report. It takes most of the morning. One week Nadia types "write my status report", pastes the notes and gets something smooth, general and partly wrong. The next week Nadia tries again with a plan. Same tool, same notes, a very different result.

This lesson is about that plan.

## What you will be able to do

By the end, you can decide which tasks are worth handing to AI, give the tool the right material in the right amount, choose a way of prompting, repair a weak answer, check the result and save what works.

| Module | Minutes | Question |
|---|---|---|
| 1. Choose | 20 | Which of my tasks are worth it? |
| 2. Give it the right material | 30 | How much should I share, and in what form? |
| 3. Ask well | 30 | Which way of prompting suits the task? |
| 4. Repair and check | 25 | What do I do with a weak or doubtful answer? |
| 5. Keep what works | 15 | How do I make this repeatable? |

## Module 1. Choose the task

Not every task repays the effort. A good candidate comes round often, takes real time and produces something you can check. Nadia lists a week's work and scores each item.

| Task | How often | Time | Easy to check? | Harm if wrong | Verdict |
|---|---|---|---|---|---|
| Status report | Weekly | High | Yes, against notes | Moderate | Start here |
| Reply to routine supplier questions | Daily | Low each, high together | Yes | Moderate | Good second choice |
| Rating a colleague's performance | Twice a year | High | No | Serious | Not for this |

**When not to use it.** If explaining the task takes longer than doing it, or if nobody can check the result, do it yourself.

## Module 2. Give it the right material

### What the tool can hold

Everything the model can work with at once is its **context**: your prompt, the conversation so far and any files. The **context window** is the limit on that amount. Limits differ between tools and change over time. Well before a limit is reached, very large material can be covered unevenly, so more is not automatically better.

### Grounding

**Grounding** means basing the answer on a source you name, so that it can be checked. "Write about our travel rules" invites guesswork. "Answer from the section below only, and quote the sentence you used" gives you something to verify.

### Long documents: work in sections

Sharing a large PDF and asking a broad question is tempting. Sharing the part that matters is usually better, and working in sections has a name: **chunking**.

| Step | What to do | Why |
|---|---|---|
| 1. Check the file | Make sure the text can be selected. A scanned page may be read badly or not at all | The tool can only use what it can read |
| 2. Cut it down | Copy the relevant pages, or split by chapter | Less is overlooked |
| 3. Ask for quotations first | "List the sentences about notice periods, with page numbers." | You see the evidence before the summary |
| 4. Set the boundary | "Use only this section. Write 'not found' if it is not there." | Gaps stay visible |
| 5. Combine | Summarise each section the same way, then combine | Consistent parts |
| 6. Look across sections | Ask yourself what one section says that changes another | Splitting can hide exceptions that sit elsewhere |

| Usual | Good | Better |
|---|---|---|
| Upload a 90-page policy and ask "What should I know?" | Upload it and ask about booking training | Share the training section and the definitions it refers to: "Act as a policy assistant. From this text only, list the steps to book training, with the sentence behind each. Say what the text does not cover." |

### Spreadsheets and figures

A model is good at explaining a formula or describing a pattern. It can be wrong at arithmetic, especially when no calculation tool is used. Let the spreadsheet calculate, and let the assistant explain.

> "Act as a finance assistant. Here are the column names and three fictional rows. Give me a formula for the change from Q1 to Q2 in percent, and explain it."

Then test the formula on figures you can work out by hand.

### Messy notes

Notes written for yourself are full of shorthand. Before asking for a finished text, ask for an organised list: "Sort these notes into done, open and unclear. Do not add anything." You can correct the list in a minute, which is far easier than finding the same errors inside polished prose.

## Module 3. Ask well

### The complete prompt

Use **role, goal, context, source, limits and format**, plus an example where style matters and an instruction for gaps. See [what a prompt should contain](../06-prompt-guide/01-structure.md).

| Usual | Good | Better |
|---|---|---|
| "Write my status report." | "Write a status report from these notes for my manager." | "Act as a project coordinator. From the notes below only, write a status report for my manager: progress, risks, decisions needed. Under 200 words. Mark missing facts in [brackets]." |

### Choose a way of prompting

| Way | Use it when | Example | Watch for |
|---|---|---|---|
| One complete prompt | The task is short and clear | A meeting invitation | Hidden assumptions |
| Step by step | There are stages, or mistakes would matter | List facts, check them, then draft | Skipping your check between steps |
| Examples | A house style matters | Two earlier replies with client details removed | Details copied from the examples |
| Questions first | You are not sure what you need | "Ask me up to five questions before you start." | Answering with data that should not be shared |

### Reasoning

Many newer models can work through a problem in steps, and some tools offer a setting for longer thinking. This can help with comparisons, planning and multi-part questions. It takes longer, and a neat chain of steps can still start from a wrong fact. Ask for what you can check: "List your assumptions and the figures you used."

More in [ways of prompting](../06-prompt-guide/03-techniques.md).

## Module 4. Repair and check

### When the answer is weak

Say what is wrong and what you want instead. "Make it better" gives the tool nothing to work with.

| What you see | Likely cause | What to say |
|---|---|---|
| Bland and general | Too little context | "The reader is the head of operations and already knows the background. Focus on the two risks." |
| Misses the point | The goal was unclear | "The aim is approval by Friday. Open with that request." |
| Adds things | No boundary | "Use only the notes. Remove the reviewer's name, which is not in them." |
| Too long | No format | "Five bullet points, each under 15 words." |
| Agrees with you too readily | A leading question | Ask again without your view, with criteria, and ask for the case against |

### Long chats that drift

In a long conversation, earlier instructions can lose weight, old facts can reappear and two topics can blend. When the task changes, or the answers start to wander, start a new chat. Carry over a short summary that you have checked.

### Check before you use it

| Check | Question | Method |
|---|---|---|
| Facts | Is each claim in the source? | Trace it back |
| Completeness | What is missing? | Compare with your own list |
| Numbers | Are totals and changes right? | Recalculate |
| Fairness | Who could this disadvantage? | Read it from their side |
| Fit | Would I put my name to it? | Read it aloud once |

| Risky | Responsible |
|---|---|
| "Here are all my team's notes, including who was off sick. Write the report." | "Act as a project coordinator. These notes contain project facts only. Write the report from them and add no names." |

## Module 5. Keep what works

A prompt that works is worth keeping, with its instructions for safe use. A **prompt card** records the purpose, the prompt, what may be pasted, what must never be pasted and what to check. Many tools also let you save standing instructions and reference files in a project, notebook or workspace. The [hands-on lab](03-hands-on-lab.md) builds one.

Measure whether it helps. Time the whole task, checking included, for a few weeks and compare it with before. Look at quality too.

## Back to Friday

Nadia now asks for an organised list first, corrects it, then asks for the draft and checks it line by line. Part of the morning goes on drafting and part on checking. Whether that saves time is something to measure, not assume.

## Easily confused

| Pair | The difference |
|---|---|
| Context and context window | **Context** is the material the model has. The **context window** is how much it can take in |
| Grounding and training | **Grounding** points to a source for this answer. **Training** shaped the model beforehand |
| Chunking and summarising | **Chunking** is splitting the input. **Summarising** is shortening the output |
| Saved instructions and memory | **Saved instructions** are text you wrote and can read. **Memory** is something a product may keep from earlier use, so check what it holds |

## Common misunderstandings

| You may hear | What is closer to the truth |
|---|---|
| "If the file uploaded, it was all read properly." | Acceptance is not proof of full or even coverage |
| "A longer chat means it understands me better." | It can also carry old or mistaken details forward |
| "There is one perfect prompt." | A good prompt fits the task, and is improved by trying it |
| "It showed its reasoning, so it is right." | Check the facts the reasoning rests on |

## Check your understanding

1. You need one rule from a long handbook. What do you share and what do you ask for?
2. Why organise messy notes before asking for a report?

<details>
<summary>Answers</summary>

1. The relevant section and anything it refers to. Ask for the rule with the supporting sentence, then check it in the handbook.
2. Errors are easier to see in a plain list than inside polished text.

</details>
