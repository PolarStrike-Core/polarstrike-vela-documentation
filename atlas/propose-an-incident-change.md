---
description: "Ask Vela to stage a status, priority or note change on an Atlas incident, which waits for an operator's approval before anything changes."
tags: [Vela, Atlas, Incidents, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Ask Vela to propose an incident change

Vela can stage a change to an Atlas incident with the `atlas.propose_incident_change` tool. The tool never changes the incident. It stages a proposal that an operator with `incidents:update` approves or rejects, and approval runs the ordinary incident command as that operator.

## Before you begin

* You can ask Vela questions. See [Before you begin](../before-you-begin.md).
* You hold `incidents:read`. Approving the change later needs `incidents:update`. See [Permissions](../reference/permissions.md).
* The realm's Atlas **AI assistance** settings enable `atlas.propose_incident_change` and have **Allow staged incident proposals** on. Both are on by default. See [Control what Vela may do in Atlas](control-atlas-tools.md).
* You know which incident: you ask from its page with **Include** checked, or you name its `INC-` number or ID. See [Summarize an Atlas incident](summarize-an-incident.md#name-the-incident).

## What Vela can propose

| Change | Values | Rules |
| --- | --- | --- |
| Status | `open`, `investigating`, `contained`, `resolved`, `closed` | Resolving or closing needs a disposition the realm offers. Reopening needs a note. The new status must differ from the current one. |
| Priority | `low`, `medium`, `high`, `critical` | The new priority must differ from the current one. |
| Note | Text up to 16,384 bytes | The note must not be empty. |

Each proposal carries a rationale of up to 4,000 bytes, up to 50 citations, and the incident revision it was reasoned from.

## Ask for the proposal

1. Open the incident in Atlas and open the Vela panel, or open the Vela panel or the **Ask Vela** page from any page.
2. Ask Vela to read the incident first and then propose the change, with your reason.

{% code title="Example question" %}
```text
Summarize INC-<number>. If its alerts show the activity is contained, propose setting its status to contained, with the alerts that support it as citations.
```
{% endcode %}

Vela reads the incident with `atlas.incident_summary`, takes the incident's ID and current revision from the result, and calls `atlas.propose_incident_change`, which takes the ID. Atlas computes the exact field changes from the incident as it is now and stages the proposal.

## Check the staged proposal

The answer shows **Staged for approval. Nothing has been changed yet.** For each proposal it lists the title **Propose an incident change**, its status `pending`, **Approver needs incidents:update**, and **Review and approve**.

1. Select **Review and approve**. Atlas opens **Vela Proposals** with the proposal selected.
2. Check **Exact change**, **Rationale and cited claims** and **Incident evidence now**.

{% hint style="warning" %}
The citations in a proposal come from Vela's call. They are claims to verify, not evidence. Compare them with **Incident evidence now** before you approve.
{% endhint %}

## When Atlas refuses the proposal

Atlas returns the refusal to Vela, which can correct the call or explain the refusal in its answer.

| Refusal | Cause |
| --- | --- |
| `VELA_PROPOSALS_DISABLED: the AI assistance policy does not allow incident proposals` | **Allow staged incident proposals** is off |
| `INCIDENT_CHANGED: the incident is at revision <revision>; restate the proposal from the current incident` | The incident changed after Vela read it |
| `the incident is already <status>` or `the incident priority is already <priority>` | The change would do nothing |
| `VELA_PROPOSAL_ID_IN_USE: choose a new proposal_id` | A different proposal already uses this ID |
| `VELA_PROPOSAL_REPEATED` | Vela sent this exact proposal earlier in the same run |

## Next steps

* [Approve or reject a Vela proposal](decide-a-proposal.md)
* [Atlas tools for Vela](vela-in-atlas.md)
* [Control what Vela may do in Atlas](control-atlas-tools.md)
