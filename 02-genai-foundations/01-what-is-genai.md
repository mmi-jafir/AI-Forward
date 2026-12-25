# What is generative AI?

Imagine asking a new colleague for a first draft. They have read an enormous amount, write quickly and never complain. But they joined this morning, know nothing about our company unless you tell them, and sometimes state a guess as if it were a fact. Keep that picture in mind as you read.

**Generative AI** creates new content, such as text, images or computer code, in response to a request written in everyday language. That request is called a **prompt**. The word "generative" matters: the tool does not look up a finished answer. It builds a new one each time.

## Where generative AI sits

People often use "AI", "machine learning" and "generative AI" as if they meant the same thing. They are better understood as circles inside one another.

**Artificial intelligence (AI)** is the widest term. It covers computer systems that carry out tasks we associate with human judgement, such as recognising speech, recommending a product or planning a route. **Machine learning** is one way of building AI: instead of writing every rule by hand, people give a system many examples and let it find the patterns. Most generative AI today is built with a kind of machine learning called deep learning.

| Term | What it includes | Everyday example at work |
|---|---|---|
| AI | The whole field | A rule-based chatbot, a route planner, a spam filter, a writing assistant |
| Machine learning (part of AI) | Systems that learn patterns from examples | A spam filter that learns from messages people have marked |
| Generative AI (mostly built with machine learning) | Models that produce new content | An assistant that drafts a reply to a client |

## AI and machine learning compared

Machine learning is not a rival to AI. It is a part of it. The useful comparison is between AI built on hand-written rules and AI that has learned from examples.

| Question | AI built on written rules | Machine learning |
|---|---|---|
| Where does its behaviour come from? | People write the rules | The system learns patterns from data |
| Example | "If an invoice is over 10,000 EUR, send it for second approval" | A system that flags unusual invoices after seeing many past ones |
| Strength | Predictable and easy to explain | Copes with cases nobody wrote a rule for |
| Weakness | Fails when a case does not fit the rules | Depends on the data, including its gaps and biases |

## Traditional, generative and agentic AI compared

You will hear three names side by side. "Traditional AI" is an informal name for the systems many companies used before writing assistants arrived, built on rules or on machine learning that predicts. **Generative AI** creates new content. **Agentic AI** describes systems that work towards a goal in several steps and can use tools along the way.

The third is not a separate family. Agentic systems are usually built **on** generative models, with tools, permissions and instructions added around them.

| Question | Traditional AI | Generative AI | Agentic AI |
|---|---|---|---|
| What is its main job? | Sort, score, forecast or apply rules | Produce text, images, audio or code | Plan and carry out a task with several steps |
| Where does its goal come from? | One specific goal, set when the system is built | General-purpose. It takes its goal from your prompt | A goal you or a process gives it, which it pursues step by step |
| How much does it do on its own? | It runs a fixed job | Usually it waits for a request and replies | From a little to a lot, depending on the permissions it is given and where a person must approve |
| Can it reason? | It applies the rules or learned patterns for its one job | Many newer models can work through a problem in steps. Not all do, and the reasoning can still be wrong | It can plan and adjust as it goes, with the same limits as the model underneath |
| What does it usually work from? | Structured data such as tables and logs, and written rules | Your prompt, documents and other context | A goal, instructions and whatever it is allowed to reach, such as apps and databases |
| What is the main risk? | Unfair or inaccurate scores, and failure when conditions change | Fluent content that is false or biased | A wrong action, or a chain of actions that is hard to trace |
| How do you check it? | Measure how often it is right on known cases | Read and verify each output that matters | Test it, limit its access, keep a record of actions and approve important ones |
| Example | "Is this payment unusual?" | "Draft a note explaining why this payment was held." | "Review today's held payments, collect the missing details and prepare the follow-ups for my approval." |

**Goal and reasoning, in practice.** When you ask a generative assistant to "plan the onboarding week", the goal lives in your request, so a vague request gives it a vague goal. If it shows its steps, read them as a draft of the thinking, and check them as you would the result. An agent keeps going towards the goal and may act along the way, so it matters what it is allowed to do. The page on [how AI connects](05-how-ai-connects.md) explains agents and orchestration.

The three often work together. A traditional model may flag an unusual payment, a generative model may draft the question to the supplier and an agentic process may gather the documents and place the draft in front of a colleague. A person still decides what happens.

## How it produces an answer

Most writing assistants rest on a **large language model (LLM)**. What happens between your request and the reply?

1. **Training, long before you arrive.** The model learns patterns in language from very large amounts of material. This ends at a certain date, called the **training cut-off**.
2. **Your request.** The model reads your prompt and everything else it has been given, such as earlier messages or an attached file. Together this is its **context**.
3. **Writing, piece by piece.** It produces the answer in small units called **tokens**, which are words or parts of words. Each one is chosen because it is likely to fit what came before.

This explains two things that surprise people. The same question can produce two different answers, because there is usually more than one likely way to continue. And a sentence can read perfectly and still be untrue, because the model is aiming for what fits, and what fits is not always what happened.

## What it does not automatically know

| It does not automatically know | Why | What you can do |
|---|---|---|
| Recent events | Training stopped at a cut-off date | Use a tool with search, or supply the information, and check the source |
| Your company's rules and files | They were not part of what it can see | Attach the approved document, if the data rules allow it |
| What you meant | It only has what you wrote and shared | State the role, goal, context, limits and format |
| Your earlier chats | This depends on the tool and its settings | Do not assume it remembers. Say what matters again |

## How it differs from software you know

| Conventional software | Generative AI |
|---|---|
| Follows rules people wrote | Generates output from learned patterns |
| The same input gives the same result | The same prompt may give a different reply |
| A failure often shows as an error message | A failure may look exactly like success |

## Easily confused

| Pair | The difference |
|---|---|
| Generative AI and agentic AI | **Generative AI** produces content when asked. **Agentic AI** uses such a model to take several steps towards a goal, and may act |
| Model and assistant | The **model** is the engine that generates output. The **assistant** (Claude or Microsoft Copilot) is the product around it, with its screen, settings, search and access to files |
| Training and context | **Training** happened before you arrived and shaped the model. **Context** is what you give it now. Attaching a file adds to the context, which is not the same as training the model |
| Search and generation | **Search** finds pages that exist. **Generation** writes something new. An assistant may do both, so look for the source link and open it |

## Common misunderstandings

| You may hear | What is closer to the truth |
|---|---|
| "It learns from every chat." | A model does not normally change while you talk to it. Whether chats are stored, remembered or used for later training depends on the product, account and settings, so follow the company rule |
| "It searches the internet every time." | Only when search is available and used. Otherwise it answers from training and your context |
| "If it sounds sure, it is right." | Confident wording says nothing about accuracy |
| "If it explains its reasoning, the answer must be right." | A tidy explanation can rest on a wrong fact or a wrong step |
| "A longer prompt is always better." | Relevant detail helps. Irrelevant detail can distract |

## Try it

Ask an approved tool to explain your job to a new colleague using only your job title. Note what it guessed. Then add three facts about your work and compare. The difference between the two answers shows you what context does.

Next: [what to expect](02-expect-and-not.md).
