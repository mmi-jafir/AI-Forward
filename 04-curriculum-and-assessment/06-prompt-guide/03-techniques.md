# Ways of prompting

There is no single correct way to ask. A quick rewrite and a quarterly report deserve different approaches.

## Choosing an approach

| Technique | What you do | Best for | Watch out |
|---|---|---|---|
| One complete prompt | Give everything at once | Clear, contained tasks | Long requests can bury the key point |
| Step by step (chaining) | One prompt per stage, checking between | Complex or high-stakes work | Takes longer |
| Conversation | Draft, then refine with feedback | Writing and ideas | Long chats can drift; restart with a clean summary |
| Examples | Show one or two samples | Fixed style or format | The tool may copy the example too closely |
| Ask me first | Let the tool question you | Vague or unfamiliar tasks | Answer without restricted data |
| Reasoning in steps | Ask it to work through stages | Comparisons and planning | A tidy explanation can still be wrong |
| Reader's view | Ask it to react as your audience | Testing a draft on an audience | A role does not create real expertise |

## One complete prompt

> "Write an agenda for a 45-minute team meeting. Eight people, one decision on holiday cover, two short updates. Table with time, topic and owner. Owners in [brackets]."

## Step by step

For a monthly report:

1. "List the figures in this table with their row names." **Check them.**
2. "Name the three largest changes. Don't explain causes." **Check the calculations.**
3. "Draft commentary using these changes and my notes on causes." **Check every claim.**

Checking between steps stops an early error from travelling to the end.

## Conversation

> "Too formal. Cut it by half and lead with the new date."

Say what is wrong and what you want. "Make it better" gives the tool nothing to work with.

## Examples

> "Here are two case summaries in our style. Write a third from the notes below in the same structure."

## Ask me first

> "I need to plan onboarding for a new team member. Before drafting, ask me up to five questions."

## Reasoning in steps

> "Compare these two workshop formats. First list the criteria, then assess each, then recommend one and say what would change your view."

Some assistants already reason through hard questions. Ask for stages when you want to check the route.

## Reader's view

> "Read this announcement as a colleague who is worried about job changes. What is unclear or unsettling?"

## Working with long files

A broad question on a very long file invites a thin or uneven answer. Share the part that matters, or work through it section by section.

| Usual | Good | Better |
|---|---|---|
| "Summarise this PDF." | "Summarise chapter 3 of this PDF for a new starter." | "Act as an onboarding guide. From chapter 3 only, list what a new starter must do in week one, with the sentence behind each point. Write 'not found' where the chapter is silent." |

For a whole document, summarise each section with the same instruction, combine the summaries and then look for places where one section changes another. See [hallucinations and long documents](../../02-genai-foundations/04-hallucinations.md) and the [L2 lesson](../02-L2-adopter/01-lesson.md).
