---
description: "Learn which tools Atlas contributes to Vela, what each one reads or stages, the permissions it needs, and where its results appear in the Atlas console."
tags: [Vela, Atlas, Tools, Incidents]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Atlas tools for Vela

Atlas contributes three tools to Vela: two read tools that return cited facts about incidents and Atlas health, and one propose tool that stages incident changes for an operator to approve. Vela offers each tool only when the realm's Atlas **AI assistance** settings enable it and you hold its permission. Atlas keeps no assistant of its own; Vela is the Core assistant, and these tools are how it reads Atlas.

## The tools

| Tool | Title | Effect | You need | What it returns |
| --- | --- | --- | --- | --- |
| `atlas.incident_summary` | Summarize an incident | `read` | `incidents:read` | Facts about one incident, named by exactly one of `incident_id` or `incident_number` (`INC-<number>`), each citing the record, revision and field it rests on, plus open questions an analyst should resolve |
| `atlas.platform_health_summary` | Summarize Atlas health | `read` | `vela:use` | Open source health issues, Indexer heartbeats and detection coverage gaps, each section included only when you may read it |
| `atlas.propose_incident_change` | Propose an incident change | `propose` | `incidents:read`, and `incidents:update` to approve | A staged status, priority or note change that waits for approval |

`atlas.incident_summary` is version `2`, which added the incident number. The other two tools are version `1`. Each result carries a `context_manifest` that lists the realm, the asker, every record the tool read, and the record fields it quoted verbatim (`untrusted_fields`).

An incident number is resolved only inside your realm, after your `incidents:read` is checked. A number that no incident in your realm carries reads as `NOT_FOUND`. On an incident page, the Vela panel offers the incident as page context, and Vela passes its ID to the tool when you ask about "this incident". See [Summarize an Atlas incident](summarize-an-incident.md#name-the-incident).

## Output bounds

| Tool | Bound |
| --- | --- |
| `atlas.incident_summary` | Alerts up to the **Alerts per incident summary** setting (default 10), most severe first; at most 10 entities, riskiest first; at most 5 history events, newest first |
| `atlas.platform_health_summary` | At most 10 items per section, with the total |
| `atlas.propose_incident_change` | One proposal per call; a rationale of at most 4,000 bytes and at most 50 citations |

When a summary leaves records out, its completeness is `partial` and its notes say how many were included, in the form `<included> of <total> alerts included, most severe first.`

## Citations from Atlas

Atlas facts cite these record types: `incident`, `alert`, `entity`, `incident_event`, `case`, `source_health_issue`, `indexer` and `detection_rule`. Where a record has a Console page, the citation links to it, for example `/atlas/incidents/<incident id>`, `/atlas/cases/<case id>` or `/atlas/security/detection-rules/<rule id>`.

## From proposal to change

<figure><picture><source srcset="../.gitbook/assets/vela-atlas-proposal-flow-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-atlas-proposal-flow.svg" alt="Vela stages a status, priority or note change; it waits as pending; an operator reviews it on the Atlas Vela Proposals page or in Approvals; approving runs the incident command as the approver at the expected revision and writes an audit record on the incident; rejecting keeps the reason and is audited"></picture><figcaption><p>A Vela proposal changes nothing until an operator with incidents:update approves it.</p></figcaption></figure>

1. Vela stages the proposal on the approvals engine as the kind `atlas.vela.incident_change`, titled **Incident change proposed by Vela**. The proposal names the incident revision it was reasoned from.
2. The proposal waits as **Awaiting decision** on the Atlas **Vela Proposals** page and in the **Approvals** inbox. It expires undecided after the proposal lifetime, 24 hours by default and at most 168 hours.
3. An operator with `incidents:update` approves it. Atlas applies the change through the ordinary incident command, as the approver, at the named revision. If the incident has changed since, approval fails and nothing is applied.
4. Atlas writes an audit record on the incident: `incident.vela_proposal.approved`, `incident.vela_proposal.rejected`, or `incident.vela_proposal.withdrawn` when the proposer declines their own proposal.

Anyone who holds `incidents:update` may decide a proposal, including the person whose question staged it. The person whose question staged a proposal may always reject it, which withdraws it.

## Where Atlas shows Vela's work

The **Vela Proposals** page, in the **Security Operations** navigation group, shows **Atlas health as Vela reads it** and the **Staged proposals** list, one server page at a time. It needs `incidents:read`; the health panel also needs `vela:use`. Its **Learn more** link opens [Approve or reject a Vela proposal](decide-a-proposal.md).

## Related

* [Summarize an Atlas incident](summarize-an-incident.md)
* [Check Atlas health with Vela](check-atlas-health.md)
* [Approve or reject a Vela proposal](decide-a-proposal.md)
* [Control what Vela may do in Atlas](control-atlas-tools.md)
* [Atlas documentation](/docs/atlas)
