# Using Microsoft Copilot

> **Last checked: 25 December 2026.** Sign in with your work account.

## Know your version

| Version | What it means for you |
|---|---|
| Copilot Chat (Basic) | Chat grounded mainly in web data. Paste or upload what it needs. No Copilot inside Word, Excel, PowerPoint or OneNote |
| Microsoft 365 Copilot (Basic) | Adds Copilot inside those four apps, without automatic access to organisational data |
| Microsoft 365 Copilot (Premium, add-on licence) | Full in-app experience and use of organisational data you have permission to see |

Source: [Microsoft Copilot overview](https://learn.microsoft.com/en-us/copilot/plan/copilot-overview). Ask IT which one you have.

## Where it helps

| Place | Typical use | What you check |
|---|---|---|
| Copilot Chat | Drafts, explanations, summaries of files you add | Facts and sources |
| Word | Draft and rewrite | Meaning, claims, tone |
| Excel | Explain formulas, explore data | Ranges, filters, totals |
| Outlook | Draft replies, summarise threads | Recipients, commitments |
| Teams | Summarise discussions and meetings where enabled | Who agreed what |
| PowerPoint | Draft slides from material | Story, numbers, images |

## Workspaces (formerly Notebooks)

A workspace gathers references for ongoing work, and members can share it. Microsoft began renaming Notebooks to Workspaces in late October 2026, in phases, so you may still see the old name. See [the change](https://support.microsoft.com/en-us/microsoft-365-copilot/copilot-notebooks-to-copilot-workspaces) and [getting started](https://support.microsoft.com/en-us/topic/get-started-with-microsoft-365-copilot-notebooks-0775e693-11c6-4d80-8aba-fcc81a737a06).

## Agents

In Agent Builder, choose **New agent**, then describe it or configure the name, description, instructions and knowledge. Available knowledge sources depend on your licence. See [Build agents](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-build-agents) and [Share and manage agents](https://learn.microsoft.com/en-us/microsoft-365/copilot/extensibility/agent-builder-share-manage-agents).

## Responsible use

Before connecting anything, read the [rules for connectors, MCP and data sharing](03-connectors-and-data.md).

| Area | Guideline |
|---|---|
| Account | Check for the green shield, which shows [enterprise data protection](https://learn.microsoft.com/en-us/copilot/plan/privacy-and-protections) in Copilot Chat |
| Data | Microsoft states prompts and responses are not used to train foundation models. Data rules still apply |
| Web search | Short search queries derived from your prompt may go to Bing, under different data terms and outside the EU Data Boundary. Keep names and secrets out |
| Permissions | Copilot can surface files you can already open. Report over-shared files |
| Sharing an agent | Uploaded files can inform answers for anyone with access to the agent. Review them first |
| Meetings | Tell participants before recording or transcribing and follow company and works council rules |
| Output | Verify before use. You remain accountable |

| Risky | Responsible |
|---|---|
| Ask Copilot to find "everything about" a named colleague. | Ask only for documents the task needs, and report access that looks wrong. |
| Upload a salary file to an agent and share it with the whole company. | Keep restricted files out, share with the smallest group and test what it reveals. |
| Send the meeting summary unread as the official record. | Check names, decisions and actions with the notes before sending. |

## Long documents

Microsoft advises splitting long documents, especially when you want a summary of the whole text. See [how document length affects Copilot responses](https://support.microsoft.com/en-us/microsoft-365-copilot/how-reference-and-document-lengths-affect-copilot-responses) (checked 25 December 2026) and the [habits that help](../../02-genai-foundations/04-hallucinations.md).
