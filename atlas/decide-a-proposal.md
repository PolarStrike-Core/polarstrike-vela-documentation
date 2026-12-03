---
description: "Review a case change that Vela staged, then approve and apply it or reject it with a reason, in the shared Approvals inbox."
tags: [Vela, Atlas, Cases, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Approve or reject a Vela proposal

A case change that Vela staged waits in the shared **Approvals** inbox until an operator decides it or it expires. Approving it runs the ordinary case command as you. Rejecting it leaves the case unchanged and keeps your reason with the request.

## Before you begin

* You hold `cases:read` to see Vela's case proposals in **Approvals**. You always see a request your own question staged. See [Permissions](../reference/permissions.md).
* To approve, or to reject someone else's proposal, you hold `cases:update`. A note change also needs `cases:comment` when it is applied. See [Permissions](../reference/permissions.md).
* A proposal is awaiting a decision. See [Ask Vela to propose a case change](propose-a-case-change.md).

## Open the proposal

1. Select **Review and approve** under the proposal in Vela's answer, or open **Approvals** in the **Account** navigation group.
2. The inbox opens on **Needs my decision**, with the number of requests you can decide. The other views are **Pending**, **My requests**, **Closed** and **All**.
3. In **Request kind**, choose **Case change proposed by Vela**, or type the case number in **Search requests**.
4. Select the request. Its **Request** column reads **Vela proposes to** followed by the change and the case number, for example **Vela proposes to set the status to contained on CASE-42**.

The table shows **Request**, **Subject**, **State**, **Approvals**, **Raised by**, **Raised** and **Expires**, one page at a time, with **First page**, **Previous page**, **Next page** and **Last page**.

## Review the change

The request sheet is titled **Case change proposed by Vela**, with the request's summary under the title.

| Section | What to check |
| --- | --- |
| **Request** | **State**, **Kind**, **Raised by**, **Subject** (`CASE-<number> <title>`), **Subject reference**, **Raised**, **Expires**, **Who decides** (**Anyone with the decide permission**) and **Approvals** (`0 of 1`) |
| **What approving runs** | **Command arguments**, the exact proposal: the case, the `expected_revision`, the `change`, the field changes Atlas computed (`preview`, each field before and after), Vela's `rationale` and its `citations`. They cannot change after the request is raised. |
| **Decisions** | Each decision recorded so far |

{% hint style="warning" %}
The citations come from Vela's call. They are claims to verify, not evidence. Open the case in Atlas, or ask Vela for a fresh summary of it, before you approve. See [Summarize an Atlas case](summarize-a-case.md).
{% endhint %}

## Approve and apply

1. Select **Approve** in the sheet's footer.
2. Read the confirmation, titled **Approve: Case change proposed by Vela**. It repeats the change and says that this is the last approval it needs, so its command runs now, as you, with your permissions checked again.
3. Select **Approve**.

Atlas runs the case command as you at the proposal's revision. The request moves to **Approved and applied**, and its **Result** section shows when it was applied, who it ran as, and **What the command returned**: the `case_id` and the `result_revision`. The audit trail records `case.vela_proposal.approved` for the case.

{% hint style="warning" %}
Approval changes the case. If the case changed after the proposal was staged, the command refuses with `case changed; reload it and review the latest revision before submitting` and nothing is applied. The request stays **Pending** and its sheet shows **The command refused** with the message. Reject it and ask Vela for a new proposal from the current case.
{% endhint %}

When you cannot decide the request, **Approve** is disabled with the reason, for example **You do not hold the permission that decides this request.**

## Reject or withdraw

1. Open **More actions** in the sheet's footer and select **Reject**.
2. In **Reject this request**, enter the **Reason**, up to 2,000 characters.
3. Select **Reject request**.

The case is not changed. One rejection closes the request, and the requester sees your reason. The audit trail records `case.vela_proposal.rejected`.

To decline a proposal your own question staged, select **Withdraw** in **More actions** instead and confirm **Withdraw request**. The audit trail records `case.vela_proposal.withdrawn`.

{% hint style="info" %}
A proposal Vela staged against an incident, before incidents were folded into cases, still appears in the inbox. It can only be rejected or withdrawn: approving it refuses with `VELA_PROPOSAL_INVALID` and names the fix, to reject it and ask Vela to propose the change on the case.
{% endhint %}

## When a proposal cannot be decided

A proposal that was already decided or has expired cannot be decided again. Its state reads **Approved and applied**, **Rejected**, **Withdrawn** or **Expired**, and the Atlas proposal endpoints return **VELA_PROPOSAL_NOT_PENDING: the proposal was decided or has expired**. Undecided proposals expire after the proposal lifetime in the realm's Atlas **AI assistance** settings, 24 hours by default.

## Related

* [Atlas tools for Vela](vela-in-atlas.md)
* [Control what Vela may do in Atlas](control-atlas-tools.md)
* [Error codes](../reference/error-codes.md)
* [Troubleshoot answers, proposals and history](../troubleshoot-answers.md#a-proposal-cannot-be-decided)
* [Atlas documentation](/docs/atlas)
