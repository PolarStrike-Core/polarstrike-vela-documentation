---
description: "Learn which tools Atlas contributes to Vela, what each one reads or stages, the permissions it needs, and where a staged case change is decided."
tags: [Vela, Atlas, Tools, Cases]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Atlas tools for Vela

Atlas contributes three tools to Vela: two read tools that return cited facts about a case and about Atlas health, and one propose tool that stages a case change for an operator to approve. Vela offers each tool only when the realm's Atlas **AI assistance** settings enable it and you hold its permission. Atlas keeps no assistant of its own; Vela is the Core assistant, and these tools are how it reads Atlas.

Atlas works incidents as cases: a correlated group of alerts is worked in a case. The tools read and change cases. Their keys still carry their first names, `atlas.incident_summary` and `atlas.propose_incident_change`, because realm AI assistance policies and approval rules refer to them by key. See [Manage cases](/docs/atlas/security/cases.md).

## The tools

| Tool | Title | Effect | You need | What it returns |
| --- | --- | --- | --- | --- |
| `atlas.incident_summary` | Summarize a case | `read` | `cases:read` | Facts about one case, named by exactly one of `case_id` or `case_number` (`CASE-<number>`), each citing the record, revision and field it rests on, plus open questions an analyst should resolve |
| `atlas.platform_health_summary` | Summarize Atlas health | `read` | `vela:use` | Open source health issues, Indexer heartbeats and detection coverage gaps, each section included only when you may read it |
| `atlas.propose_incident_change` | Propose a case change | `propose` | `cases:read`, and `cases:update` to approve | A staged status, priority or note change that waits for approval |

The case summary is version `3`; versions `1` and `2` summarized an incident. The propose tool is version `2`; version `1` changed an incident. The health tool is version `1`. Each result carries a `context_manifest` that lists the realm, the asker, every record the tool read, and the record fields it quoted verbatim (`untrusted_fields`).

A case number is resolved only inside your realm, after your `cases:read` is checked. A number that no case in your realm carries reads as `NOT_FOUND`. On a case page, the Vela panel offers the case as page context, and Vela passes its ID to the tool when you ask about "this case". See [Summarize an Atlas case](summarize-a-case.md#name-the-case).

## Output bounds

| Tool | Bound |
| --- | --- |
| `atlas.incident_summary` | Linked alerts up to the **Alerts per case summary** setting (default 10), most severe first; at most 10 open tasks, required and overdue first; at most 5 history entries, newest first |
| `atlas.platform_health_summary` | At most 10 items per section, with the total |
| `atlas.propose_incident_change` | One proposal per call; a rationale of at most 4,000 bytes and at most 50 citations |

When a summary leaves records out, its completeness is `partial` and its notes say how many were included, in the form `<included> of <total> linked alerts included, most severe first.`

## Citations from Atlas

Atlas facts cite these record types: `case`, `case_event`, `case_task`, `alert`, `entity`, `source_health_issue`, `indexer` and `detection_rule`. Where a record has a Console page, the citation links to it, for example `/atlas/cases/<case id>`, `/atlas/security/alerts/<alert id>` or `/atlas/security/detection-rules/<rule id>`.

## From proposal to change

<figure><picture><source srcset="../.gitbook/assets/vela-atlas-proposal-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-atlas-proposal-flow.svg" alt="Vela stages a status, priority or note change; it waits as pending; an operator reviews it in the shared Approvals inbox; approving runs the case command as the approver at the expected revision and writes an audit record for the case; rejecting keeps the reason and is audited"></picture><figcaption><p>A Vela proposal changes nothing until an operator with cases:update approves it.</p></figcaption></figure>

1. Vela stages the proposal on the approvals engine as the kind `atlas.vela.incident_change`, titled **Case change proposed by Vela**. The proposal names the case revision it was reasoned from.
2. The proposal waits as **Pending** in the shared **Approvals** inbox, in the **Account** navigation group. It expires undecided after the proposal lifetime, 24 hours by default and at most 168 hours.
3. An operator with `cases:update` approves it. Atlas applies the change through the ordinary case command, as the approver, at the named revision. If the case has changed since, the command refuses and nothing is applied.
4. Atlas writes an audit record for the case: `case.vela_proposal.approved`, `case.vela_proposal.rejected`, or `case.vela_proposal.withdrawn` when the proposer declines their own proposal.

Anyone who holds `cases:update` may decide a proposal, including the person whose question staged it. The person whose question staged a proposal may always withdraw it.

## Where Atlas shows Vela's work

Atlas has no page of its own for Vela. Staged case changes are decided in the shared **Approvals** inbox, and the Atlas health summary is read by asking Vela. See [Approve or reject a Vela proposal](decide-a-proposal.md) and [Check Atlas health with Vela](check-atlas-health.md).

## Related

* [Summarize an Atlas case](summarize-a-case.md)
* [Check Atlas health with Vela](check-atlas-health.md)
* [Approve or reject a Vela proposal](decide-a-proposal.md)
* [Control what Vela may do in Atlas](control-atlas-tools.md)
* [Atlas documentation](/docs/atlas)
