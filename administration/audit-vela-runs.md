---
description: "Review every question asked of Vela in a realm on the Vela Audit page: who asked, what Vela answered, the tools it called, the records it cited and what it cost."
tags: [Vela, Audit, Runs, Administration]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Audit Vela runs

**Vela Audit** lists every question anyone asked Vela in the realm, as the Control Plane recorded it: who asked, the question and the answer, the tools Vela called, the records it cited, the changes it staged and the tokens it used. Use it to check how Vela is used, to follow up an answer someone acted on, or to see why questions fail.

## Open Vela Audit

<figure><picture><source srcset="../.gitbook/assets/vela-audit-runs-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-audit-runs.webp" alt="The Vela Audit page with the search field, the Asked by filter and every run in the realm with who asked, the question, the outcome, tool calls, tokens and model"></picture><figcaption><p>Vela Audit</p></figcaption></figure>

Open **Vela Audit** under **Administration** in **Management**. The runs are newest first.

1. **Search questions** finds runs whose question contains your words, ignoring case.
2. **Asked by** shows only the runs of the people you choose.
3. **Take me to the Indexers page.** is one person's question. Each row shows when it was asked, who asked, the question, how it ended, the tool calls, the tokens and the model. Select a row to open the run.
4. **Failed** marks a run that ended without an answer. Open it to read why in **Error and limits**. A failed run that never reached a model shows no tokens and **None** as its model.

**Outcome** reads **Answered**, **Failed** or **Cancelled**; choose outcomes in the column's filter to see only those. Select **Asked** to switch between newest first and oldest first. The table moves a page at a time.

## Read one run

<figure><picture><source srcset="../.gitbook/assets/vela-audit-run-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-audit-run.webp" alt="One run in Vela Audit with who asked it, when, the outcome, the question and the answer, and the button to show only this person's runs"></picture><figcaption><p>One run in Vela Audit</p></figcaption></figure>

1. **Asked by** names the person who asked, beside the outcome, when it was asked and completed, how long it took and the model.
2. **Question** and **Answer** are what the person sent and what Vela answered. Below them are the tool calls, the records cited, the staged changes, the tokens and the limits, as in the person's own run history. See [Review your Vela runs](../tasks/review-your-runs.md#see-what-vela-did).
3. **Show only this person's runs** closes the run and filters the table to the person who asked it. It works even when you cannot list the realm's people.

## What a run tells you

| You want to know | Look at |
| --- | --- |
| Whether Vela answered from records or from the model alone | **Citations**: a run with no citation answered as general guidance |
| What Vela read to answer | **Tool calls**: which tools ran, in which step, and whether any were refused or cut short |
| Whether a change was staged | **Staged proposals**, then the request in **Approvals** |
| Why a question failed | **Error and limits** on the run. See [Error codes](../reference/error-codes.md). |
| What a realm spends | **Tokens** on each row, and **Usage** on the run |

A run never shows what the tools returned or what a tool call asked for, only that the call happened and how it went. Conversations are not part of Vela Audit: they belong to the person who had them.

## How long runs are kept

Runs are kept for the realm's retention, 90 days unless changed, and a realm keeps at most its newest 50,000 runs. A person deleting a conversation does not remove its runs. See [Change Vela limits](change-ask-limits.md).

## Who can do what

| To | You need |
| --- | --- |
| Read every run in the realm | `vela:runs:read` (**Vela: read run history**) |
| See names in **Asked by** and use the **Asked by** filter | `users:read` (**Users Read**) as well |
| Read your own runs only | Nothing more. See [Review your Vela runs](../tasks/review-your-runs.md). |

{% hint style="warning" %}
Runs hold the questions people asked and Vela's answers, which can quote record content. Grant `vela:runs:read` only to people who audit Vela.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Reading Vela runs requires the vela:runs:read permission in this realm.** | You do not hold `vela:runs:read` here | Ask for a role that holds it. See [Give people access to Vela](give-access.md). |
| **Another user** in **Asked by**, and the filter says **Listing people requires users:read. Open a run to show only its person's runs.** | You do not hold `users:read` | Open a run and select **Show only this person's runs**, or ask for `users:read` |
| **No Vela runs in this realm yet** | Nobody asked Vela in this realm within the retention | Nothing to do |
| **No runs by this person** | The person asked nothing within the retention | Select **Show everyone** |
| **No runs match this search** | No question contains these words | Select **Clear search** |
| Runs of another realm are missing | Vela Audit shows the realm you work in | Choose that realm in the top bar |

## Next steps

- [Give people access to Vela](give-access.md)
- [Error codes](../reference/error-codes.md)
- [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md)
