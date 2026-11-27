---
description: "Review an incident change that Vela staged, then approve and apply it or reject it with a reason, on the Atlas Vela Proposals page."
tags: [Vela, Atlas, Incidents, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Approve or reject a Vela proposal

An incident change that Vela staged waits on the Atlas **Vela Proposals** page until an operator decides it or it expires. Approving it runs the ordinary incident command as you. Rejecting it leaves the incident unchanged and keeps your reason with the proposal.

## Before you begin

* You hold `incidents:read` to open **Vela Proposals**. See [Permissions](../reference/permissions.md).
* To approve, or to reject someone else's proposal, you hold `incidents:update`. You can always reject a proposal your own question staged. See [Permissions](../reference/permissions.md).
* A proposal is awaiting a decision. See [Ask Vela to propose an incident change](propose-an-incident-change.md).

## Open the proposal

{% tabs %}
{% tab title="From the answer" %}
Select **Review and approve** under the proposal in Vela's answer. Atlas opens **Vela Proposals** with the proposal selected.
{% endtab %}
{% tab title="From Atlas" %}
1. In Atlas, open **Vela Proposals** in the **Security Operations** navigation group. **Learn more**, in the page header, opens this page in a new tab.
2. In **Staged proposals**, the **Status** filter starts on **Awaiting decision**. Choose **Applied**, **Rejected** or **Expired** to see decided proposals. Changing the filter starts again from the first page.
3. The table shows one page at a time, newest first, with **Incident**, **Proposed change**, **Rationale**, **Proposed (newest first)** and **State**. Choose 25, 50 or 100 in **Rows per page**, and move with **First page**, **Previous page** and **Next page**.
4. Select a row.
{% endtab %}
{% tab title="From Approvals" %}
1. Open **Approvals** in the **Account** navigation group. Vela proposals appear with the kind **Incident change proposed by Vela**.
2. Select the request, then select **Open where it was raised** to open the proposal on **Vela Proposals**.

You can also decide the request in **Approvals**. Both places decide through the same approvals engine and write the same audit record.
{% endtab %}
{% endtabs %}

The info icon beside **Staged proposals** explains that undecided proposals expire after the proposal lifetime set in the Atlas **AI assistance** settings.

## Review the change

The proposal sheet is titled with the incident number and the change, for example `INC-<number>: <change>`. It has three sections:

| Section | What to check |
| --- | --- |
| **Exact change** | Each field with its value before and after, the **Incident**, **Based on revision**, **Proposed** and **Expires** |
| **Rationale and cited claims** | Vela's rationale and the citations it supplied. Its info icon reads **These citations came with the proposal. Check them against the incident evidence now.** |
| **Incident evidence now** | A fresh incident summary, with **Partial evidence** notes and **Open questions** when they apply |

The sheet's footer holds **Reject**, **Close** and **Approve and apply** while the proposal awaits a decision. A decided proposal's footer holds **Close** only.

## Approve and apply

1. Select **Approve and apply**.
2. Read the confirmation, titled `Apply to INC-<number>`. It names the change and the revision it runs at.
3. Select **Approve and apply**.

Atlas runs the incident command as you at the proposal's revision and shows `Applied to INC-<number>` with the change. The proposal moves to **Applied** and shows **Resulting revision**. The incident's audit trail records `incident.vela_proposal.approved`.

{% hint style="warning" %}
Approval changes the incident. If the incident changed after the proposal was staged, approval fails with `the incident changed (revision <revision>); reload it and review the latest revision before submitting` and nothing is applied. Ask Vela for a new proposal from the current incident.
{% endhint %}

Without `incidents:update`, **Approve and apply** is disabled with the reason **Applying this change requires incidents:update.**

## Reject

1. Select **Reject**.
2. In the sheet titled `Reject proposal for INC-<number>`, enter the **Reason**, up to 2,000 bytes.
3. Select **Reject proposal**.

The incident is not changed. The proposal moves to **Rejected** with your reason as **Decision reason**, and the incident's audit trail records `incident.vela_proposal.rejected`. When you reject a proposal your own question staged, Atlas records it as withdrawn: `incident.vela_proposal.withdrawn`.

Without `incidents:update`, **Reject** is disabled with the reason **Rejecting this proposal requires incidents:update.**, except on a proposal your own question staged.

## When a proposal cannot be decided

A proposal that was already decided or has expired returns **VELA_PROPOSAL_NOT_PENDING: the proposal was decided or has expired**. Undecided proposals expire after the proposal lifetime in the realm's Atlas **AI assistance** settings, 24 hours by default.

## Related

* [Atlas tools for Vela](vela-in-atlas.md)
* [Control what Vela may do in Atlas](control-atlas-tools.md)
* [Error codes](../reference/error-codes.md)
* [Troubleshoot answers, proposals and history](../troubleshoot-answers.md#a-proposal-cannot-be-decided)
* [Atlas documentation](/docs/atlas)
