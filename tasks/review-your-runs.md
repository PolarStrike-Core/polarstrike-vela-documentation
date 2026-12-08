---
description: "See every question you asked Vela in this realm, how it ended, what Vela read and what it cost, in Run history on the Ask Vela page."
tags: [Vela, Runs, History]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Review your Vela runs

Every question you send Vela is recorded on the Control Plane as a run, whether it was answered, failed or stopped. **Run history** shows your own runs in this realm. A run lasts longer than the conversation it came from and shows what a conversation does not: the tools Vela called, the records it cited, the limits it ran under and the tokens it used.

## Open your run history

<figure><picture><source srcset="../.gitbook/assets/vela-your-runs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-your-runs.webp" alt="The Your Vela runs sheet with the search field and the table of runs with Asked, Question, Outcome, Tool calls, Tokens and Model"></picture><figcaption><p>Your Vela runs</p></figcaption></figure>

On the Ask Vela page, select **Run history** at the top of the conversation. The **Your Vela runs** sheet opens, newest first. **Run history** is on the Ask Vela page only, not in the Vela panel.

1. **Search your questions** finds runs whose question contains your words, up to 200 characters, ignoring case.
2. **Failed** in **Outcome** marks a question that ended without an answer. The other outcomes are **Answered** and **Cancelled**. Select a row to open the run and read why.
3. **Tool calls** and **Tokens** show how much work each answer took.

| Column | Shows |
| --- | --- |
| **Asked** | When you asked. Select the header to switch between newest first and oldest first. |
| **Question** | The question as you sent it |
| **Outcome** | **Answered**, **Failed** or **Cancelled**. Choose outcomes in the column's filter to see only those. |
| **Tool calls** | How many times Vela called a tool, including calls that were refused |
| **Tokens** | The tokens the question used across every model step, sent and written |
| **Model** | The model that answered, or **None** when no model was reached |

**Cancelled** means you stopped the question, or your connection closed, before Vela answered. Point at the word to read the same.

The table moves a page at a time, with the page size and the page buttons under it. Closing the sheet clears the search and starts again at the newest run.

## Read one run

<figure><picture><source srcset="../.gitbook/assets/vela-your-run-detail-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-your-run-detail.webp" alt="One run in Your Vela runs with its outcome, when it was asked and completed, its duration and model, the question and the answer"></picture><figcaption><p>One run</p></figcaption></figure>

1. **Run** says how it ended (**Outcome**), when you asked and when it completed, how long it took and which **Model** answered.
2. **Question** is what you sent.
3. **Answer** is what Vela answered, as the model wrote it, Markdown marks included.
4. **Back to all runs** returns to the list.

A run that failed, was cancelled or reached a limit also shows **Error and limits**: the code of the failure, and the limit it reached, such as **Ran out of reasoning steps**, **Tool-call budget reached**, **Token budget reached** or **Ran out of time**. Look the code up in [Error codes](../reference/error-codes.md). A run can reach a limit and still answer: Vela then answers with what it found so far.

## See what Vela did

<figure><picture><source srcset="../.gitbook/assets/vela-your-run-trace-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-your-run-trace.webp" alt="The lower part of a run with the tool calls Vela made and the records it cited"></picture><figcaption><p>What Vela did in a run</p></figcaption></figure>

1. **Tool calls** lists each call Vela made: the tool, its risk, the model step that asked for it, whether it worked, how long it took and whether its result was cut short. The call's own content is not kept, because it can hold record content.
2. **Citations** lists the records the answer rests on, the same records **Answer details** showed.

Below them, **Staged proposals** lists the changes the run staged for approval, with the permission an approver needs; a run that staged nothing shows **None**. **Usage** gives the tokens sent and written, the model steps, the number of tools Vela was offered and the version of Vela's instructions, and **Run limits** gives the limits this run ran under. See [Limits](../reference/limits.md).

A cancelled run keeps what it did before it stopped.

## How long runs are kept

Runs are kept for the realm's retention period, 90 days unless your administrator changed it, and a realm keeps at most its newest 50,000 runs. Deleting a conversation does not delete its runs. See [Change Vela limits](../administration/change-ask-limits.md).

## Who can do what

| To | You need |
| --- | --- |
| Read your own runs | Nothing more than a session in the realm. It works even when the License no longer includes Vela. |
| Read everyone's runs in the realm | `vela:runs:read`. See [Audit Vela runs](../administration/audit-vela-runs.md). |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No Vela runs yet** | You have not asked Vela anything in this realm, or your runs are past retention | Ask a question; its run appears here |
| **No runs match this search** | No question you asked contains these words | Select **Clear search** |
| **Vela run history does not match this search, order and page. Start again from the first page.** | The list changed while you moved between pages | Close the sheet and open it again |
| Your runs from another realm are missing | Run history shows the realm you work in | Choose that realm in the top bar |

## Next steps

- [Audit Vela runs](../administration/audit-vela-runs.md)
- [Limits](../reference/limits.md)
- [Error codes](../reference/error-codes.md)
