# Finance track

Month end is close and the numbers are ready, but the commentary is not. AI can help you say what changed. It cannot be allowed to guess why.

> All people, companies and figures are fictional.

## Use cases by level

| Level | Use case | What you produce | Human decision |
|---|---|---|---|
| L1 | Explain a formula on sample rows | An explanation to test | Whether it is right |
| L2 | Draft variance commentary | Commentary on verified figures | Causes and materiality |
| L3 | Monthly commentary routine | Checked workflow with sign-off | Reviewer approves |
| L4 | Process and policy assistant | Answers with source | Accounting judgement |

## Pilot task: variance commentary

| Usual | Good | Better |
|---|---|---|
| "Explain these numbers." | "Write commentary on why travel costs rose this quarter." | "Act as a finance analyst. Using only the verified figures and causes below, write three sentences of commentary. State the change in amount and percent. Do not add causes. Put [cause to confirm] where none is given." |

For help, see [what a prompt should contain](../06-prompt-guide/01-structure.md).

## Practice

**Material (fictional):**

```text
Travel: Q1 40,000 EUR, Q2 46,000 EUR.
Confirmed cause: two extra client workshops (4,000 EUR).
Remaining difference: not yet explained.
```

1. Calculate the change yourself first.
2. Run the better prompt and compare the figures.
3. Check that the unexplained 2,000 EUR is not given an invented cause.

## Responsible use

| Risky | Responsible |
|---|---|
| Upload unpublished results to an unapproved tool. | Follow the data class rules and use approved tools only. |
| Let the assistant calculate and report without checking. | Calculate in the spreadsheet or system, then draft the words. |
| Accept a confident cause for a variance. | Ask the budget owner and label what is unconfirmed. |

## Before you use any output

- Do the figures match the source system?
- Are totals and percentages recalculated?
- Is every cause confirmed?
- Has the required review happened?

## Measuring whether it helps

Compare preparation time, review corrections and errors found after release. Record the starting point before training, and count checking and rework time.
