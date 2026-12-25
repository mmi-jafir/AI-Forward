# Hands-on lab: build a report project

**Time:** 45 minutes. You give the tool lasting background, so you stop repeating yourself. A **project**, **notebook** or **workspace** is a saved space holding instructions and reference files for one kind of work. Names and features differ by product and licence. Read the [Claude](../07-tool-guides/01-claude-guide.md) or [Copilot](../07-tool-guides/02-copilot-guide.md) guide first.

## What you are testing

A good setup behaves the same way each week, and admits when something is missing. That is why step 5 feeds it awkward notes on purpose: a missing owner and two dates that disagree. A draft that quietly picks one date has failed the test.

## Practice files (fictional)

Save each as a text file.

**template.txt**
```text
Status report: [week]
Progress | Risks (with owner) | Decisions needed (with date)
```

**style.txt**
```text
Under 200 words. Plain English. No praise words. Write [unclear] for missing facts.
```

**notes.txt**
```text
Guide draft finished. Review may slip: reviewer not named. Test planned for week 3, not confirmed.
```

## Steps

| Step | Claude: project | Copilot: workspace or notebook |
|---|---|---|
| 1. Create | **New project**, "Weekly report" | **Notebooks** or **Workspaces**, new, "Weekly report" |
| 2. Instruct | Add the instructions below | Add them as custom instructions if offered, otherwise paste them into your first prompt |
| 3. Add knowledge | Upload template and style files | Add them as references |
| 4. Run | New chat, attach notes | Ask a question with notes added |
| 5. Test | Try notes with a missing owner and conflicting dates | Same |
| 6. Tidy | Replace outdated files | Remove outdated references |

```text
Act as a project coordinator. Use the template and style file. Use only facts from the notes.
Never add names, dates or causes. Ask me if something important is unclear.
```

If you don't have this feature, keep the instructions and files in an approved folder and attach them each time.

## What belongs in the knowledge

| Include | Leave out |
|---|---|
| Current, approved templates and guides | Old versions and drafts |
| Material everyone with access may see | Personal, client or confidential files |
| Only what the task needs | "Just in case" uploads |

Before adding files or connections, follow the [data sharing rules](../07-tool-guides/03-connectors-and-data.md).

## Responsible check

| Risky | Responsible |
|---|---|
| Share the project without checking its files. | Review every file and instruction before inviting anyone. |

**Done when:** three test runs follow the template, and you have caught and recorded anything the tool added.
