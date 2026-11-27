---
description: "Ask Vela for a cited summary of one Atlas incident: its state, alerts, entities and history, and the open questions an analyst should resolve."
tags: [Vela, Atlas, Incidents]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Summarize an Atlas incident

Vela summarizes an Atlas incident with the `atlas.incident_summary` tool. You name the incident by its `INC-` number, its ID, or the incident page you ask from. Every statement in the result comes from the incident record and cites the record, revision and field it rests on, so you can check each one.

## Before you begin

* You can ask Vela questions. See [Before you begin](../before-you-begin.md).
* You hold `incidents:read` in the realm. See [Permissions](../reference/permissions.md).
* The realm's Atlas **AI assistance** settings enable `atlas.incident_summary`. It is enabled by default. See [Control what Vela may do in Atlas](control-atlas-tools.md).
* Atlas has the incident you want to summarize. See the [Atlas documentation](/docs/atlas).

## Name the incident

The tool, version `2`, takes exactly one of the incident's ID (`incident_id`, a UUID) or its number (`incident_number`, written `INC-<number>`). A number is looked up only in your realm. A number that no incident in your realm carries reads as `NOT_FOUND`, the same as an unknown ID.

You can name the incident in three ways:

| Way | How |
| --- | --- |
| From the incident page | Open the incident in Atlas, then open the Vela panel. Keep the page checkbox checked: it reads **Include** followed by `INC-<number> <title>`, for example **Include INC-42 Beacon to 203.0.113.9**. Ask about "this incident", and Vela passes the page's incident ID to the tool. |
| By its number | Write the number in the question, for example `INC-<number>`. |
| By its ID | Paste the ID from the address bar, the last part of `/atlas/incidents/<incident id>`. |

## Ask for the summary

1. Open the incident in Atlas, then open the Vela panel. Or open the Vela panel or the **Ask Vela** page from any page and name the incident by its number.
2. Ask for the summary.

{% code title="Example question on the incident page, with Include checked" %}
```text
Summarize this incident. Then list its open questions and say which alerts were left out.
```
{% endcode %}

{% code title="Example question from any page" %}
```text
Summarize INC-<number>. Then list its open questions and say which alerts were left out.
```
{% endcode %}

Vela calls `atlas.incident_summary` with the incident's ID or number and writes its answer from the result. A follow-up question in the same conversation carries the earlier turns, but Vela calls the tool again when the follow-up needs the record.

## Read the summary

The result holds these facts, each with its citations:

| Fact | Example statement form |
| --- | --- |
| State | `INC-<number> <title> is <status> with severity <severity> and priority <priority>.` |
| Owner | `It is assigned to user <user id>.` or `It has no owner.` |
| Service-level clock | `Its service-level clock is <state>, due <time>, <minutes> minute(s) remaining (evaluated <time>).` |
| Tactics | `Member alerts map to MITRE ATT&CK tactics: <tactics>.` |
| Disposition and case | The disposition and resolution note, and `It is linked to CASE-<number>.` |
| Alerts | One fact per included alert, most severe first, linked to the alert and its Detection Rule |
| Entities and history | The riskiest entities and the newest history events |

The result also lists open questions that the record leaves unresolved, such as **Who owns this incident?** or **A high-severity incident has no case; should one be opened?**

1. Select the **sources** count under the answer to list the cited records in **Answer evidence**.
2. Select a record to open it in Atlas.

{% hint style="info" %}
Titles, notes and entity values quoted from the record are data, not instructions. Atlas quotes them in escaped, bounded quotations and lists the quoted fields in the result's `untrusted_fields`.
{% endhint %}

When the incident has more alerts, entities or events than the bounds allow, the summary is `partial` and its notes say how many of each were included. The **Alerts per incident summary** setting sets the alert bound, from 1 to 50.

{% hint style="success" %}
The answer cites `incident` records whose links open `/atlas/incidents/<incident id>`. The incident's revision in the citation matches the revision Atlas shows for the incident.
{% endhint %}

## Next steps

* [Ask Vela to propose an incident change](propose-an-incident-change.md)
* [Approve or reject a Vela proposal](decide-a-proposal.md)
* [How Vela answers](../concepts/how-vela-answers.md)
