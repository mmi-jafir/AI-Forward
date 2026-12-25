# Connectors, MCP and data sharing

A connector feels like handing the assistant a key. Suddenly it can read your files, search your mail or update a record. That is useful, and it is the moment to slow down.

> **Last checked: 25 December 2026.** These are the illustrative company's rules for staff. They are not legal advice.

For fuller explanations of integration, API, connector, MCP, RAG, agents and orchestration, read [how AI connects](../../02-genai-foundations/05-how-ai-connects.md).

## Three terms

| Term | Definition |
|---|---|
| **Connector** | A link that lets an assistant read from, or act in, another service |
| **MCP (Model Context Protocol)** | An [open standard](https://modelcontextprotocol.io/specification/2026-07-28) for connecting AI applications to data and tools. A service offering this is an MCP server |
| **Data sharing** | Any movement of information to a tool, a connected service or another person |

## How the two tools connect

| Aspect | Claude | Microsoft Copilot |
|---|---|---|
| Mechanism | Connectors, including custom ones built on MCP | Synced connectors, which index content, and federated connectors, which use MCP to fetch it live |
| Access | Uses your permissions. A shared credential may reach more | Respects source permissions |
| Administration | Owners enable connectors and can restrict actions | Admins enable connectors and control what agents use |
| Official guidance | [Claude connectors](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) | [Copilot connectors](https://learn.microsoft.com/en-us/microsoft-365/copilot/connectors/overview) |

## What may be shared

| Data class | Examples | Approved tool | Connector or MCP server |
|---|---|---|---|
| Public | Published material | Yes | Approved ones |
| Internal | Process notes, templates | Yes | Approved ones |
| Confidential | Client work, contracts, unpublished figures | Only for approved uses | Only with specific approval |
| Personal | Names linked to work, contact details | Only for approved uses with a lawful basis | Only after data protection review |
| Special category or secrets | Health, religion, union membership; passwords and keys | No, unless a formally approved system | No |

If unsure which class applies, treat it as the higher one and ask.

## Rules

1. **Approved only.** Use connectors and MCP servers that IT has approved. Request new ones.
2. **Least access.** Connect only what the task needs, read-only where possible.
3. **You approve actions.** Anything that sends, changes, deletes, shares or pays needs your review first.
4. **Know where data goes.** A connected service has its own terms and may process data outside your country.
5. **Don't trust content as instructions.** Mail, documents and tool descriptions can carry hidden instructions.
6. **No shared passwords or keys** in prompts, files or skills.
7. **Disconnect** what you no longer use.
8. **Report** unexpected access or actions at once.

## Approval before a new connection

| Question | Reviewer |
|---|---|
| Who provides it, and do we trust them? | IT security |
| What can it read and change? | IT and data owner |
| Where is data processed and kept? | Data protection |
| Can it record or monitor staff behaviour? | Works council and data protection |
| Who owns it, and how is it switched off? | Business owner |

## Risky or responsible

| Risky | Responsible |
|---|---|
| Add an MCP server from a link in a chat message. | Ask IT to review the provider and its permissions first. |
| Connect your whole mailbox to answer one question. | Attach the one safe extract the question needs. |
| Allow an assistant to update client records without asking. | Keep approval on and check each change. |
| Paste an access key into a prompt so a tool can log in. | Use the approved sign-in and never share keys. |
| Carry on after a tool does something you didn't request. | Stop, disconnect and report it. |
