# How AI connects to our work

On its own, an assistant only knows its training and what you type. It becomes more useful, and needs more care, when it can reach documents, calendars and business systems. This page explains the words you will meet when that happens.

## One example, step by step

Mira wants help preparing for a client meeting.

1. **Chat only.** She pastes her notes and asks for an agenda. The assistant sees what she pasted.
2. **With a connector.** The assistant can read the approved client folder, so she does not have to copy files across.
3. **As an agent.** She asks it to find the last three meeting notes, list open promises and draft an agenda. It works out the steps and carries them out.
4. **With orchestration.** A wider process runs each week: one part gathers notes, another drafts, a check flags missing information and Mira approves before anything is sent.

At each stage the tool can do more. So the questions about access and approval matter more too.

## The words, one at a time

### Integration

**Integration** means two systems are set up to work together, so information can pass between them without someone copying it by hand. It is the general idea. The next two entries are ways of doing it.

*Example:* meeting notes saved in one system appear automatically in the customer record.

### API

An **API** (application programming interface) is a defined way for one piece of software to ask another for information or to request an action. Developers use it. Most colleagues never see it.

*Example:* a company website asks a delivery firm's system for the status of a parcel.

### Connector

A **connector** is a ready-made link that lets an assistant reach a particular service, such as a document store or a calendar. Someone with the right authority switches it on and decides what it may access. Behind it there is usually an API or MCP.

*Example:* an approved connector lets the assistant search your team's project folder.

### MCP

**MCP** (Model Context Protocol) is an open standard for connecting AI applications to external systems, including data sources and tools. Without a common standard, each assistant and each system may need its own custom link. With it, a service built to the standard can be used by any assistant that supports it. See the [MCP introduction](https://modelcontextprotocol.io/docs/getting-started/intro) (checked 25 December 2026).

*Example:* IT sets up one MCP server for the ticket system, and approved assistants use it to look up tickets.

A standard way to connect does not make a connection safe. Who may use it, what it may read and what it may change still have to be decided.

### RAG

**RAG** (retrieval-augmented generation) means the system first **retrieves** relevant passages from a chosen collection of documents, and the model then **generates** an answer using them. The model itself is not retrained.

*Example:* a policy assistant finds the travel policy section and answers from it, with a link to the page.

The answer can still be wrong if the wrong passage is found, the document is out of date or the model misreads it.

### Tool use and agents

A **tool**, in this sense, is something the model can call on, such as search, a calculator or "create a calendar entry". An **agent** is a system that works towards a goal in several steps, choosing which tools to use along the way.

*Example:* "Find a time next week when the three of us are free and draft the invitation." The agent reads calendars, compares them and writes a draft.

### Orchestration

**Orchestration** means coordinating several steps, tools or agents so that work happens in the right order, with the right information passed along. It includes what happens when something fails and where a person must approve.

*Example:* a new starter is confirmed, and a process creates a task list, drafts the welcome message, requests equipment and waits for the manager's approval before sending.

## Who decides what gets connected?

| Question before connecting | Who usually answers |
|---|---|
| What data can it reach, and is that needed? | Data owner and data protection officer |
| Can it only read, or can it also change and send? | IT and security |
| Which actions need a person's approval? | Process owner |
| How do we see what it did, and how do we switch it off? | IT |
| Does it affect how employees are monitored or assessed? | Works council is involved early |

Colleagues should not connect a system on their own. The [data sharing rules](../04-curriculum-and-assessment/07-tool-guides/03-connectors-and-data.md) say how to ask.

## Easily confused

| Pair | The difference |
|---|---|
| Assistant and agent | An **assistant** mainly answers your requests, one at a time. An **agent** pursues a goal through several steps and may act. Many products now do both |
| Connector and API | An **API** is the technical doorway a system offers. A **connector** is the ready-made link a user or administrator switches on |
| API and MCP | An **API** is specific to the system that offers it. **MCP** is a shared standard for connecting AI applications, and an MCP server often calls APIs behind it |
| RAG and training | **RAG** looks up documents at the time of the question. **Training** changes the model beforehand |
| Automation and orchestration | **Automation** carries out a set task. **Orchestration** coordinates several tasks, tools or agents and the handovers between them |

## Common misunderstandings

| You may hear | What is closer to the truth |
|---|---|
| "Once connected, it has read everything." | It usually fetches only what a request calls for, and may miss things |
| "It can only see what I ask about." | What it **can** reach is set by its permissions, which may be wider than your question |
| "With RAG, answers are guaranteed correct." | Retrieval helps. It does not remove errors |
| "An agent knows when to stop and ask." | Stopping points must be designed and tested |

## Try it

Pick one task that needs information from two places. Write down where the information lives, whether an assistant should be able to read it, what it must never change and who approves the result.
