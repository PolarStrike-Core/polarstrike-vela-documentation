---
description: "Ask Vela for a cited summary of one Atlas case: its state, response target, linked alerts, open tasks and history, and the open questions an analyst should resolve."
tags: [Vela, Atlas, Cases]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Summarize an Atlas case

Vela summarizes an Atlas case with the `atlas.incident_summary` tool, titled **Summarize a case**. You name the case by its `CASE-` number, its ID, or the case page you ask from. Every statement in the result comes from the case record and cites the record, revision and field it rests on, so you can check each one.

Atlas works incidents as cases, so the tool keeps its first key but reads a case. See [Atlas tools for Vela](vela-in-atlas.md).

## Before you begin

* You can ask Vela questions. See [Before you begin](../before-you-begin.md).
* You hold `cases:read` in the realm. Alert titles and severities in the summary also need `alerts:read`. See [Permissions](../reference/permissions.md).
* The realm's Atlas **AI assistance** settings enable `atlas.incident_summary`. It is enabled by default. See [Control what Vela may do in Atlas](control-atlas-tools.md).
* Atlas has the case you want to summarize. See [Manage cases](/docs/atlas/security/cases.md).

## Name the case

The tool, version `3`, takes exactly one of the case's ID (`case_id`, a UUID) or its number (`case_number`, written `CASE-<number>`). A number is looked up only in your realm. A number that no case in your realm carries reads as `NOT_FOUND`, the same as an unknown ID.

You can name the case in three ways:

| Way | How |
| --- | --- |
| From the case page | Open the case in Atlas, then open the Vela panel. Keep the page checkbox checked: it reads **Include** followed by `CASE-<number> <title>`, for example **Include CASE-42 Beacon to 203.0.113.9**. Ask about "this case", and Vela passes the page's case ID to the tool. |
| By its number | Write the number in the question, for example `CASE-<number>`, with no leading zero. |
| By its ID | Paste the ID from the address bar, the last part of `/atlas/cases/<case id>`. |

## Ask for the summary

1. Open the case in Atlas, then open the Vela panel. Or open the Vela panel or the **Ask Vela** page from any page and name the case by its number.
2. Ask for the summary.

{% code title="Example question on the case page, with Include checked" %}
```text
Summarize this case. Then list its open questions and say which alerts were left out.
```
{% endcode %}

{% code title="Example question from any page" %}
```text
Summarize CASE-<number>. Then list its open questions and say which alerts were left out.
```
{% endcode %}

Vela calls `atlas.incident_summary` with the case's ID or number and writes its answer from the result. A follow-up question in the same conversation carries the earlier turns, but Vela calls the tool again when the follow-up needs the record.

## Read the summary

The result holds these facts, each with its citations:

| Fact | Example statement form |
| --- | --- |
| State | `CASE-<number> "<title>" is <status> with severity <severity> and priority <priority>.` |
| Owner | `It is assigned to user <user id>.` or `It has no owner.` |
| Response target | `Its response target is <state>, due <time>, <minutes> minute(s) remaining (evaluated <time>).` Shown when the case has a response target. |
| Acknowledgement | `It was first acknowledged at <time>.` |
| Linked alerts | `<count> alert(s) are linked to it.`, then one fact per included alert, linked to the alert and its Detection Rule |
| Tactics | `Linked alerts map to MITRE ATT&CK tactics: <tactics>.` |
| Merge, hold and closure | Whether the case was merged into another case, its investigation hold and review date, and for a closed case the closure reason, resolution and residual risk |
| Open tasks | One fact per open task, required and overdue tasks first, with its owner and due time |
| History | The newest history entries, with who recorded them |

The result also lists open questions that the record leaves unresolved, such as **Who owns this case?**, **The response target is breached; is escalation needed?** or **A high-severity case has no linked alerts; what evidence supports it?**

1. Select the **sources** count under the answer to list the cited records in **Answer evidence**.
2. Select a record to open it in Atlas.

{% hint style="info" %}
Titles, resolutions, task titles and history messages quoted from the record are data, not instructions. Atlas quotes them in escaped, bounded quotations and lists the quoted fields in the result's `untrusted_fields`.
{% endhint %}

When the case has more linked alerts, open tasks or history entries than the bounds allow, the summary is `partial` and its notes say how many of each were included. The **Alerts per case summary** setting sets the alert bound, from 1 to 50.

Without `alerts:read`, the summary describes each linked alert by its ID and link time only, orders them by link time, and notes **Alert titles and severities are withheld: reading them requires alerts:read.** A linked alert that retention removed is described by the case's reference to it, and the summary says so.

{% hint style="success" %}
The answer cites `case` records whose links open `/atlas/cases/<case id>`. The case's revision in the citation matches the revision Atlas shows for the case.
{% endhint %}

## Next steps

* [Ask Vela to propose a case change](propose-a-case-change.md)
* [Approve or reject a Vela proposal](decide-a-proposal.md)
* [How Vela answers](../concepts/how-vela-answers.md)
