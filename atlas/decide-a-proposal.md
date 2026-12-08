---
description: "Ask Vela to propose a status, priority or note on an Atlas case, then review the proposal and approve or reject it in the chat or in Approvals."
tags: [Vela, Atlas, Cases, Approvals]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Decide a case change Vela proposed

Vela can propose a change to an Atlas case: a new status, a new priority or a note. It never changes the case itself. The proposal waits as a request in **Approvals** until someone who may update cases approves it, rejects it, or it expires. Approving runs the ordinary case change as the approver.

| You want to | Read |
| --- | --- |
| Have Vela propose a change | [Ask for a proposal](#ask-for-a-proposal) |
| Decide it from the chat | [Decide it in the chat](#decide-it-in-the-chat) |
| Find and review it with the other requests | [Review it in Approvals](#review-it-in-approvals) |
| Know what happens after a decision | [What a decision does](#what-a-decision-does) |

## Ask for a proposal

Ask in words, on the case page or naming the case, for example:

> The beacon also reached a second host. Propose raising this case to critical priority.

Vela reads the case first, then proposes the change with its reason and the records it rests on. A proposal names the version of the case it was made from, so it can only apply to the case as Vela saw it.

## Decide it in the chat

<figure><picture><source srcset="../.gitbook/assets/vela-case-proposal-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-case-proposal.webp" alt="An answer that proposed raising CASE-12 to critical priority, with the permission an approver needs and the Approve and Decline buttons"></picture><figcaption><p>A case change Vela proposed</p></figcaption></figure>

1. **Propose a case change** is the proposal, with its state, **Pending**.
2. **Approver needs cases:update** names the permission the approver must hold.
3. **Approve** opens the confirmation **Approve: Case change proposed by Vela**, which repeats the change and says its command runs now, as you, with your permissions checked again. Confirm with **Approve**.
4. **Decline** closes the request without changing the case. When you asked for it, declining withdraws it; when someone else did, declining rejects it.

Read the proposal in **Approvals** before you approve it: it shows the exact change and Vela's reason. When the chat cannot show the request, it offers **Review and approve** instead, which opens **Approvals**.

## Review it in Approvals

<figure><picture><source srcset="../.gitbook/assets/vela-approvals-inbox-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-approvals-inbox.webp" alt="The Approvals inbox on Needs my decision with a case change proposed by Vela and a change staged by Vela waiting for a decision"></picture><figcaption><p>Vela's requests in Approvals</p></figcaption></figure>

Open **Approvals** in the **Account** navigation.

1. **Needs my decision (2)** lists the requests you can decide, here two. **Pending**, **My requests**, **Closed** and **All** show the others.
2. **Request kind** narrows the list to **Case change proposed by Vela**.
3. **Vela proposes to set the priority to critical on CASE-12** is the request. Every case change Vela proposes reads **Vela proposes to** followed by the change and the case. Select it to open it.

**Expires**, at the end of the row, says when the request expires undecided: 24 hours after it was raised unless the realm changed that.

The request opens in a sheet titled **Case change proposed by Vela**. Check:

* **Request**: the state, who raised it, the case, when it expires and who decides it.
* **What approving runs**: the case and the version Vela read, the change, each field before and after, Vela's reason and the records it cited. These cannot change after the request is raised.
* **Decisions**: the decisions recorded so far.

{% hint style="warning" %}
The records Vela cited are its claims. Open the case in Atlas, or ask Vela for a fresh summary, before you approve.
{% endhint %}

Select **Approve** in the sheet to approve, or open **More actions** and select **Reject**, give a **Reason**, and confirm. To drop a proposal your own question raised, select **Withdraw** instead. See [Decide a request](/docs/platform/approvals/decide-a-request.md) for the inbox itself.

## What a decision does

| Decision | What happens |
| --- | --- |
| **Approve** | Atlas makes the change as you, at the case version Vela read. The request reads **Approved and applied**, and the case's history records it. |
| **Reject** | Nothing changes. The request reads **Rejected**, and the person who asked sees your reason. |
| **Withdraw** | Nothing changes. The request reads **Withdrawn**. |
| Nobody decides | It reads **Expired** after its lifetime. Nothing changes. |

If the case changed after Vela proposed, approving is refused and nothing is applied: the request stays **Pending** and its sheet says the command was refused. Reject it and ask Vela to propose again from the case as it is now.

## Who can do what

| To | You need |
| --- | --- |
| Ask Vela to propose | `vela:use` and `cases:read` (**Cases Read**) |
| See Vela's case proposals in **Approvals** | `cases:read`. You always see a request your own question raised. |
| Approve, or reject someone else's proposal | `cases:update` (**Cases Update**). A note also needs the permission to comment on cases when it is applied. |
| Withdraw a proposal your question raised | Nothing more |

Anyone who holds `cases:update` may decide, including the person whose question raised it.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Approve** is disabled with **You do not hold the permission that decides this request.** | You lack `cases:update` | Ask someone who holds it |
| The sheet says the command was refused because the case changed | The case moved on after Vela proposed | Reject it and ask Vela again |
| The request reads **Expired** | Nobody decided it in time | Ask Vela to propose again if it still applies |
| An archived or merged case refuses the change | Such a case keeps its history and cannot change | Work on the case it was merged into |
| An old proposal against an incident cannot be approved | It was raised before incidents became cases | Reject it and ask Vela to propose the change on the case |
| Vela says it may not propose changes | Proposals are turned off in **AI assistance** | See [Control what Vela may do in Atlas](control-atlas-tools.md) |

## Next steps

- [Approve a change Vela staged](../tasks/approve-a-change.md)
- [Control what Vela may do in Atlas](control-atlas-tools.md)
- [Cases in Atlas](/docs/atlas/security/cases.md)
