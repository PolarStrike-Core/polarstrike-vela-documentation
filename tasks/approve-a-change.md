---
description: "Review a change Vela staged for you, approve it so it runs as you, or decline it, right under the answer in the chat."
tags: [Vela, Approvals, Changes]
publishedAt: "2026-12-05"
updatedAt: "2026-12-05"
---

# Approve a change Vela staged

Vela can prepare a change for you, such as renaming a Data View or creating an API key, when you ask for it in words. It never makes the change itself: it stages it, and nothing happens until you approve it. Approving runs the change as you, with your permissions checked again at that moment.

## Review the staged change

<figure><picture><source srcset="../.gitbook/assets/vela-staged-change-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-staged-change.webp" alt="An answer that staged a change to rename a Data View, with its risk, the permission the approver needs, and the Approve and Decline buttons"></picture><figcaption><p>A change Vela staged</p></figcaption></figure>

1. **High risk | Needs your approval. Nothing has changed yet.** Every staged change is marked high risk and waits for a person. Under this line, each change shows the sentence that says what it will do and its state, **Pending**.
2. **Approver needs vela:use** names the permission the approver must hold.
3. **Approve** runs the change. See [Approve the change](#approve-the-change).
4. **Decline** drops it. See [Decline the change](#decline-the-change).

Read the sentence carefully: it is exactly what will run. If it is not what you meant, decline it and ask again in other words.

## Approve the change

1. Select **Approve** under the change.
2. The confirmation **Approve: Change staged by Vela** repeats what the change does and says that this is the last approval it needs, so its command runs now, as you, with your permissions checked again.
3. Select **Approve** in the confirmation.

The change runs through the same path the Console uses for that action, so it is checked and recorded the same way. When it has run, the buttons give way to **Approved and applied**.

When the change creates a secret, for example a new API key, the chat shows it once under the change: **Shown once. Copy it now: it is not kept anywhere, and leaving this chat clears it.** Copy it, store it, and select **I stored it**. Vela itself never sees the secret.

## Decline the change

1. Select **Decline** under the change.
2. The confirmation **Decline this change** says that declining closes the request and nothing changes.
3. Select **Decline** in the confirmation.

The request is closed with the reason **Declined in the Vela chat.** Ask Vela again if you need the change later.

## What happens to a staged change

A change Vela staged is a request in **Approvals**, in the **Account** navigation, under **My requests**. Only the person it was staged for can approve or decline it, and it expires if nobody decides it within 24 hours.

| State under the change | Meaning |
| --- | --- |
| **Pending** | Waiting for your decision. **Approve** and **Decline** show. |
| **Approved and applied** | You approved it and it ran |
| **Approved, command not run** | You approved it but the change could not run. Open it in **Approvals** to see why. |
| **Withdrawn** | You declined it |
| **Expired** | Nobody decided it in time. Nothing changed. |

A change that another product stages, such as an Atlas case change, can be decided by other people too. When the chat cannot show that request, the change shows **Review and approve**, which opens the page where it is decided. See [Decide a case change Vela proposed](../atlas/decide-a-proposal.md).

## Who can do what

| To | You need |
| --- | --- |
| Ask Vela to stage a change | `vela:use`, and the permission the change itself needs |
| Approve or decline a change staged for you | `vela:use`; the change then runs only if you also hold its own permission |
| Decide an Atlas case change | `cases:update` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Approve** is disabled with **You cannot decide this request.** | The change was staged for someone else, or you lack the permission to decide it | Ask the person it was staged for |
| **Approve** is disabled with **Approving needs details entered where this request was raised. Open it there to approve.** | The change needs details only its own page can collect | Select **Review and approve** and approve it there |
| **Expired** shows in place of the buttons | Nobody decided it within 24 hours | Ask Vela to stage it again |
| The confirmation shows why the change was refused | The change was checked again when you approved, and it was refused, for example because you lack its permission or the record changed | Read the reason, fix it, and ask Vela again |
| Vela says it changed something, but no change is staged under the answer | Nothing was staged: Vela only stages changes, it never makes them | Ask again and name exactly what to change |

## Next steps

- [Read an answer](read-an-answer.md)
- [Review your Vela runs](review-your-runs.md)
- [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md)
