---
description: "Open your Vela run history to see each question you asked, its outcome, the tools it called, the records it cited and its token cost."
tags: [Vela, Run history, Audit]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Review your Vela runs

The Control Plane records every question you ask Vela as a run: answered, failed, or cancelled when you stop it. Your run history shows those records, which last longer than a deleted conversation and include what the browser never sees, such as the tools offered and the limits that applied.

## Before you begin

* You are signed in with a realm selected. Reading your own runs needs no other permission and is not gated by the license. See [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md).
* You can open the Ask Vela page. See [Quickstart](../quickstart.md).

## Open your run history

1. Open the **Ask Vela** page.
2. Select **Run history**. The **Your Vela runs** sheet lists every question you asked Vela in this realm, newest first.


| Column | Shows |
| --- | --- |
| **Asked** | When you asked. Select the header to switch between newest first and oldest first. |
| **Question** | The question you sent |
| **Outcome** | **Answered**, **Failed** or **Cancelled** |
| **Tool calls** | How many tool calls the run made or had refused |
| **Tokens** | Prompt plus completion tokens across every turn |
| **Model** | The model the provider reported, or **None** when no model answered |

**Cancelled** means you selected **Stop response**, or your connection closed, before Vela answered. Its tooltip reads **The person stopped this question or their connection closed before Vela answered.**

## Find a run

* Type in **Search your questions** to list runs whose question contains the text, ignoring case. The search holds up to 200 characters.
* Select the **Asked** column header to reverse the order. Sorting starts a new server page.
* Choose 25, 50 or 100 in **Rows per page**, and move with **First page**, **Previous page** and **Next page**. The list has no total count: each page comes from the Control Plane in order.

When the search matches nothing, the sheet shows **No runs match this search**. Select **Clear search** to list every run again. Closing the sheet clears the search and returns the list to the first page, newest first.

## Read one run

Select a row. The run details show:

* The outcome, the error code of a failed or cancelled run, and the budget that ended or narrowed it: **Ran out of reasoning steps**, **Tool-call budget reached**, **Token budget reached** or **Ran out of time**.
* When you asked and how long the run took.
* **Question** and **Answer**.
* **Model**, **Prompt version**, **Steps**, **Tools offered**, **Prompt tokens** and **Completion tokens**.
* **Tool calls**: each call's model turn, tool, status, error code, argument digest, duration and whether its result was cut.
* **Citations** and **Staged proposals**.
* **Run limits**: the budgets the run ran under.

A cancelled run shows what it did before it stopped: its steps, tool calls and tokens so far.

The sheet's footer holds **Back to all runs**, which returns to the list, and **Close**. For the meaning of each field, see [Run record fields](../reference/run-record.md).

{% hint style="info" %}
Runs are kept for the realm's retention period, 90 days by default. A run past retention, or beyond the realm's newest 50,000 runs, is removed.
{% endhint %}

## Related

* [Run record fields](../reference/run-record.md)
* [Audit Vela runs in a realm](../administration/audit-vela-runs.md)
* [Troubleshoot Vela](../troubleshooting.md)
* [Troubleshoot answers, proposals and history](../troubleshoot-answers.md)
