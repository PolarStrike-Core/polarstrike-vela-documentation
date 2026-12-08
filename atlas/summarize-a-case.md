---
description: "Ask Vela for a summary of one Atlas case: its state, response target, linked alerts, open tasks and history, the questions it leaves open, and the records behind each statement."
tags: [Vela, Atlas, Cases]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Summarize an Atlas case

Ask Vela about a case and it reads the case with the Atlas tool **Summarize a case**. Every statement in the answer comes from the case and its linked records, and **Answer details** lists those records, so you can check each statement before you act on it.

## Ask for the summary

1. Open the case in Atlas, then open the Vela panel with the Vela button. The page chip under the question box names the case.
2. Ask, for example:

   > Summarize this case and tell me what is still open.

   From any other page, name the case by its number instead, for example "Summarize CASE-12".
3. Read the answer. Ask a follow-up in the same conversation, such as **What should I do next?**, and Vela reads the case again when it needs to.

See [Ask a question](../tasks/ask-a-question.md) for the panel and the question box.

## What the summary covers

| Part | What it says |
| --- | --- |
| State | The case number and title, its status, severity and priority |
| Owner | Who the case is assigned to, or that it has no owner |
| Response target | Whether the target is met or breached, when it is due and how long is left |
| Acknowledgement | When the case was first acknowledged |
| Linked alerts | How many alerts are linked, then each included alert with its severity and Detection Rule |
| Tactics | The MITRE ATT&CK tactics the linked alerts map to |
| Merge, hold and closure | Whether the case was merged, put on hold, or closed, with the closure reason and the risk that remains |
| Open tasks | Each open task, required and overdue tasks first, with its owner and due time |
| History | The newest history entries and who recorded them |
| Open questions | What the case leaves unresolved, such as who owns it or whether a breached target needs escalation |

A long case is summarized within bounds: up to 10 linked alerts by default, most severe first, 10 open tasks and the 5 newest history entries. The answer says when it left records out. An administrator can change the number of alerts in **AI assistance**. See [Control what Vela may do in Atlas](control-atlas-tools.md).

## Check the records behind it

<figure><picture><source srcset="../.gitbook/assets/vela-answer-details-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-answer-details.webp" alt="The Answer details panel with the model, when it answered, how long it took, what it was asked with and the six records behind the answer"></picture><figcaption><p>Answer details</p></figcaption></figure>

1. **6 records behind it** counts the records the summary rests on: the case, its alerts, its task and the Detection Rule.
2. **Asked with** shows that the case page went with the question.
3. **case**, at the start of a record, is its kind. After it come the case, the version Vela read and the field the statement rests on. Select a record to open it in Atlas.
4. **Hide answer details** closes the panel.

The version Vela read is the case's revision at that moment. If the case changed since, ask again for a fresh summary.

## Who can do what

| To | You need |
| --- | --- |
| Ask for a case summary | `vela:use` and `cases:read` (**Cases Read**) |
| See alert titles and severities in it | `alerts:read` (**Alerts Read**) as well |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The summary says alert titles and severities are withheld | You lack `alerts:read` | Ask for it, or open the alerts in Atlas if you can |
| Vela says it cannot find the case | The number is wrong or belongs to another realm | Check the number, or choose the case's realm in the top bar |
| **No record behind it** under the answer | Vela did not read the case, for example because the chip was off and no number was given | Name the case by its number and ask again |
| The summary leaves alerts out | The case has more linked alerts than the summary bound | Ask about the remaining alerts, or ask an administrator to raise **Alerts per case summary** |

## Next steps

- [Decide a case change Vela proposed](decide-a-proposal.md)
- [Read an answer](../tasks/read-an-answer.md)
- [Cases in Atlas](/docs/atlas/security/cases.md)
