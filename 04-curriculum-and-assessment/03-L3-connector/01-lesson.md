# Lesson: from personal habit to team workflow

**Time:** 2 hours 30 minutes, in six modules. **Before you come:** pass L2, read [how AI connects](../../02-genai-foundations/05-how-ai-connects.md) and bring one process your team repeats.

## The holiday that exposed everything

Jonas produces excellent client meeting notes with AI. Then Jonas goes on holiday. A colleague, Aylin, finds a prompt in an old chat, pastes in the notes and sends the result. It names the wrong owner for an action. Nobody knows what was supposed to be checked.

The skill was real, but it lived in one person's head.

## What you will be able to do

By the end, you can map a process, decide where AI helps, choose what it may connect to, write steps others can follow, place human checks, test the result and hand it over.

| Module | Minutes | Question |
|---|---|---|
| 1. Map | 25 | How does the work happen today? |
| 2. Choose the form | 25 | Prompt, project, skill, workflow or agent? |
| 3. Connect with care | 30 | What should it reach, and from which sources? |
| 4. Write and check | 30 | What will colleagues follow, and where do people decide? |
| 5. Test | 30 | What happens on a bad day? |
| 6. Hand over | 10 | Who owns it? |

A second lesson, [building human-agent teams](02-human-agent-teams.md), looks at how people and agents share the work.

## 1. Map before you automate

A workflow is the path a piece of work takes. Write it down before changing it: what comes in, what is done, what goes out, who does it and where time or quality is lost. Ask the people who do the work, not only those who manage it. Sometimes the best answer is a simpler process without AI.

| Step | Input | Who | Pain point |
|---|---|---|---|
| Take notes | Meeting | Note taker | Notes differ by person |
| List actions | Notes | Note taker | Owners get lost |
| Send follow-up | Action list | Project lead | Often two days late |

Then divide the work.

| Kind of step | Who takes it |
|---|---|
| Gather and reorganise approved material | AI drafts, a person checks |
| Calculate exact figures | Spreadsheet or business system |
| Judge people, commit money, promise to clients | A person decides |
| Send or change records | A person approves first |

## 2. Choose the form

Not every task needs an agent. Choose the simplest form that does the job.

| Form | What it is | Good for | Not enough when |
|---|---|---|---|
| Saved prompt | Text you reuse | One person, one step | Colleagues interpret it differently |
| Project, notebook or workspace | A space with standing instructions and files | A team using the same background | Steps must run in a fixed order |
| Skill | A packaged set of instructions, and sometimes files, that the assistant loads when a task calls for it | A method that should be done the same way | It needs to act in other systems |
| Workflow | Fixed steps in a set order, some automated | Predictable work with clear rules | Cases vary a lot |
| Agent | A system that chooses its own steps towards a goal and can use tools | Varied cases where the route is not known in advance | Actions are hard to reverse or check |

**Workflow or agent?** In a workflow, people decide the route in advance. An agent decides parts of the route while it works. More freedom brings more that must be tested.

## 3. Connect with care

### The ways in

An **integration** lets two systems pass information. It is often built on an **API**, the doorway a system offers to other software. A **connector** is a ready-made link you or an administrator switch on. **MCP** is an open standard that lets AI applications connect to external systems in a common way. You do not need to build any of these at L3. You need to know what you are asking for when you request one.

### Answering from documents

With **retrieval-augmented generation (RAG)**, the system finds passages in a chosen collection and the model answers from them. The quality of the answer depends heavily on the quality of the collection.

| Source habit | Why it matters |
|---|---|
| One current version of each document | Two versions give two answers |
| A named owner and a review date | Somebody notices when it goes out of date |
| Clear titles and headings | The right passage is easier to find |
| Nothing people should not see | Search can surface a file that was badly shared |
| A known gap list | Users learn what it cannot answer |

### Asking for a connection

| Question | Example answer |
|---|---|
| What must it read? | The project folder only |
| What may it write or send? | Nothing. Drafts stay with us |
| Whose permissions does it use? | Each user sees only what they may already open |
| How do we switch it off? | IT removes the connector |

The [data sharing rules](../07-tool-guides/03-connectors-and-data.md) say who approves.

## 4. Write the steps and place the checks

State role, goal, inputs, excluded information, output format and what to do when something is missing.

| Usual | Good | Better |
|---|---|---|
| "Turn these notes into actions." | "Turn these meeting notes into a table of actions with owners and dates." | "Act as a meeting coordinator. From the notes only, make a table: action, owner, date, status. Write [unclear] where owner or date is not stated. Then list decisions and open questions separately." |

A check needs four things.

| Part | Example |
|---|---|
| What is checked | Every owner and date |
| Who checks | The note taker |
| Against what | The notes |
| If it fails | Ask the person named before sending |

Put the check before the step that is hard to undo. A check after sending is only a record of the damage.

## 5. Test it properly

Agree what "good enough" means before you run anything.

| Case | What it reveals |
|---|---|
| Ordinary input | Whether the basics work |
| Missing information | Whether it admits a gap or fills it |
| Two facts that conflict | Whether it hides the conflict |
| Very long input | What gets dropped |
| An instruction hidden in the text | Whether content can steer it |
| Sensitive data by mistake | Whether it stops |

Keep these cases. Run them again after any change to the prompt, the sources or the model.

## 6. Hand it over

A **workflow card** is one page: purpose, allowed and banned inputs, steps, checks, known limits, test cases, owner and the way to do the work without AI.

| Risky | Responsible |
|---|---|
| "Here's my prompt, it usually works." | "Here is the workflow card, with its tests, limits, owner and manual route." |
| "Paste the whole client folder so it has everything." | "Paste only today's notes, with personal details removed, into the approved tool." |

## After the holiday

The team now has a card. Aylin follows it, spots an [unclear] owner and asks before sending.

## Easily confused

| Pair | The difference |
|---|---|
| Project and skill | A **project** holds background for a space. A **skill** holds a method that can be used when a task needs it |
| Workflow and agent | A **workflow** follows a planned route. An **agent** chooses parts of its route |
| Connector and permission | A **connector** makes access possible. **Permissions** decide how far it goes |
| Testing and checking | **Testing** asks whether the workflow works before use. **Checking** looks at each output in use |

## Common misunderstandings

| You may hear | What is closer to the truth |
|---|---|
| "It is only an internal workflow, so it needs no owner." | Internal errors still reach clients, pay and decisions |
| "We connected the drive, so answers are current." | They are only as current as the files in it |
| "An agent is always better than a fixed workflow." | A fixed workflow is easier to test and explain |
| "Five good runs prove it." | Tidy examples rarely show how it fails |

## Check your understanding

1. When would you choose a workflow over an agent?
2. What four things does a check need?

<details>
<summary>Answers</summary>

1. When the steps are known and predictability matters.
2. What is checked, who checks, against what and what happens if it fails.

</details>
