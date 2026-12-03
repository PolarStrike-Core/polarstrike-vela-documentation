---
description: "Ask Vela to stage a status, priority or note change on an Atlas case, which waits in the Approvals inbox for an operator's decision before anything changes."
tags: [Vela, Atlas, Cases, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Ask Vela to propose a case change

Vela can stage a change to an Atlas case with the `atlas.propose_incident_change` tool, titled **Propose a case change**. The tool never changes the case. It stages a proposal that an operator with `cases:update` approves or rejects in the shared **Approvals** inbox, and approval runs the ordinary case command as that operator.

Atlas works incidents as cases, so the tool keeps its first key but changes a case. See [Atlas tools for Vela](vela-in-atlas.md).

## Before you begin

* You can ask Vela questions. See [Before you begin](../before-you-begin.md).
* You hold `cases:read`. Approving the change later needs `cases:update`. See [Permissions](../reference/permissions.md).
* The realm's Atlas **AI assistance** settings enable `atlas.propose_incident_change` and have **Allow staged case proposals** on. Both are on by default. See [Control what Vela may do in Atlas](control-atlas-tools.md).
* You know which case: you ask from its page with **Include** checked, or you name its `CASE-` number or ID. See [Summarize an Atlas case](summarize-a-case.md#name-the-case).

## What Vela can propose

| Change | Values | Rules |
| --- | --- | --- |
| Status | `open`, `investigating`, `contained`, `closed` | Closing needs a closure reason the realm offers and the resolution, plus the residual risk when the realm's case policy requires it. Reopening a closed case needs a note with the reason. The new status must differ from the current one. |
| Priority | `low`, `medium`, `high`, `critical` | The new priority must differ from the current one. |
| Note | Text up to 16,384 bytes | The note must not be empty. |

Each proposal carries a rationale of up to 4,000 bytes, up to 50 citations, and the case revision it was reasoned from. An archived case, or a case merged into another, cannot be changed.

## Ask for the proposal

1. Open the case in Atlas and open the Vela panel, or open the Vela panel or the **Ask Vela** page from any page.
2. Ask Vela to read the case first and then propose the change, with your reason.

{% code title="Example question" %}
```text
Summarize CASE-<number>. If its alerts show the activity is contained, propose setting its status to contained, with the alerts that support it as citations.
```
{% endcode %}

Vela reads the case with `atlas.incident_summary`, takes the case's ID and current revision from the result, and calls `atlas.propose_incident_change`, which takes the ID. Atlas computes the exact field changes from the case as it is now and stages the proposal.

## Check the staged proposal

The answer shows **Staged for approval. Nothing has been changed yet.** For each proposal it lists the title **Propose a case change**, its status `pending`, **Approver needs cases:update**, and **Review and approve**.

1. Select **Review and approve**. The Console opens the **Approvals** inbox.
2. Open the request **Vela proposes to** followed by the change and the case number, for example **Vela proposes to set the status to contained on CASE-42**, and check it. See [Approve or reject a Vela proposal](decide-a-proposal.md).

{% hint style="warning" %}
The citations in a proposal come from Vela's call. They are claims to verify, not evidence. Open the case and compare them with its current record before you approve.
{% endhint %}

## When Atlas refuses the proposal

Atlas returns the refusal to Vela, which can correct the call or explain the refusal in its answer.

| Refusal | Cause |
| --- | --- |
| `VELA_PROPOSALS_DISABLED: the AI assistance policy does not allow case proposals` | **Allow staged case proposals** is off |
| `CASE_CHANGED: the case is at revision <revision>; restate the proposal from the current case` | The case changed after Vela read it |
| `CASE_NOT_EDITABLE: archived or merged cases keep their history and cannot change` | The case is archived or merged |
| `the case is already <status>` or `the case priority is already <priority>` | The change would do nothing |
| `closing a case needs the resolution` or `reopening a closed case needs a note with the reason` | A required value is missing |
| `VELA_PROPOSAL_ID_IN_USE: choose a new proposal_id` | A different proposal already uses this ID |
| `VELA_PROPOSAL_REPEATED` | Vela sent this exact proposal earlier in the same run |

## Next steps

* [Approve or reject a Vela proposal](decide-a-proposal.md)
* [Atlas tools for Vela](vela-in-atlas.md)
* [Control what Vela may do in Atlas](control-atlas-tools.md)
