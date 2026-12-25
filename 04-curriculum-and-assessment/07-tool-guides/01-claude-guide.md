# Using Claude

> **Last checked: 25 December 2026.** Use only the company account.

## What you can use

| Feature | What it does | Level |
|---|---|---|
| Chat | Ask, draft, analyse, with files you attach | L1 |
| Project | Keeps instructions and knowledge files for related chats | L2 |
| Skill | Packages instructions, and optional files or scripts, for a repeated task | L3 |
| Connector | Lets Claude read from, or act in, another service | L3 and L4 |

## Projects

Choose **New project**, add instructions (role, audience, format, limits) and upload reference files to the project knowledge. On Team and Enterprise plans, some project types can be shared with "Can view" or "Can edit" access. See [What are projects?](https://support.claude.com/en/articles/9517075-what-are-projects)

## Skills

A skill is a folder with a `SKILL.md` file. It needs code execution to be switched on, and in a company an owner controls this. See [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) and [Create custom skills](https://claude.com/docs/skills/how-to).

## Connectors

Claude reaches what you can reach in the connected service. An owner can restrict which actions are allowed. See [Use connectors](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities).

## Responsible use

Before connecting anything, read the [rules for connectors, MCP and data sharing](03-connectors-and-data.md).

| Area | Guideline |
|---|---|
| Account | Work only in the company account, never a personal one |
| Data | For business plans, Anthropic states that [inputs and outputs are not used for training by default](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training). That is not permission to add restricted data |
| Feedback buttons | Rating a chat can send the whole conversation to Anthropic, where it may be used for training. Don't rate chats with sensitive content |
| Project knowledge | Add only approved, current files that everyone with access may see |
| Skills | Install only from trusted sources. Read the files first, especially scripts |
| Connectors | Connect only what you need. Require approval before actions that send or change anything |
| Output | Verify before use. You remain accountable |

| Risky | Responsible |
|---|---|
| Upload the whole team drive to a project "so it knows everything". | Upload the template, style guide and approved notes the task needs. |
| Install a skill a stranger posted online and run it on work files. | Ask IT to review it, read every file and test on fictional data. |
| Let a connector send emails without asking. | Set sending to require approval and read each message first. |

## Before you rely on it

Upload limits and features change and depend on your plan, so check the current help pages. For long files, share the part that matters and ask for supporting quotations. The words connector, MCP, skill and agent are explained in [how AI connects](../../02-genai-foundations/05-how-ai-connects.md).
