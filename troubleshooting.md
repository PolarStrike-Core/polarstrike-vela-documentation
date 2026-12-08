---
description: "Find what you see when Vela does not work as expected, why it happens and what to do, from a missing Vela button to an answer without records."
tags: [Vela, Troubleshooting]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Troubleshoot Vela

Find the message or the behavior you see, then follow the fix. Vela explains a refusal or a failure in words under your question; the same words are in the tables below. To read what happened to a question after the fact, open **Run history** on the Ask Vela page. See [Review your Vela runs](tasks/review-your-runs.md).

| You want to fix | Read |
| --- | --- |
| Vela missing or unavailable | [Vela cannot be opened](#vela-cannot-be-opened) |
| A question refused before Vela starts | [A question is refused](#a-question-is-refused) |
| An answer that fails | [An answer fails](#an-answer-fails) |
| An answer that is not what you expected | [An answer is not what you expected](#an-answer-is-not-what-you-expected) |
| A staged change or a case proposal | [Changes and proposals](#changes-and-proposals) |
| Missing conversations or runs | [Conversations and runs](#conversations-and-runs) |

## Vela cannot be opened

| You see | Why | What to do |
| --- | --- | --- |
| No Vela button and no **Ask Vela** in the top bar | The License does not include Vela | Import a License that includes Vela. See [Before you begin](before-you-begin.md). |
| The Vela button is dimmed with **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.** | You lack `vela:use` in this realm | See [Give people access to Vela](administration/give-access.md) |
| The Vela button is not on the page | You are on the Ask Vela page, which is Vela itself | Ask on the page itself |
| The Vela button moved | It steps aside while a sheet or a dialog is open, or you dragged it | Press Home with the button focused to put it back in its corner |
| **Ask Vela** is missing from the **Account** navigation | You lack `vela:use` | Ask for a role that holds it |

## A question is refused

| You see | Why | What to do |
| --- | --- | --- |
| **You already have 2 Vela questions running, the most this realm allows at once. Wait for one to finish, then ask again.** | You have as many questions running as the realm allows | Wait for one to finish, or stop one |
| **You asked Vela 20 questions this minute, the most this realm allows per person. Ask again in 42 seconds.** | You reached your per-minute limit | Wait the seconds it names |
| **Everyone in this realm together asked Vela 120 questions this minute, the realm's limit. Ask again in 42 seconds.** | The realm reached its per-minute limit | Wait the seconds it names. An administrator can raise the limit. See [Change Vela limits](administration/change-ask-limits.md). |
| **Vela is not included in this deployment's License.** | The License does not include Vela | Import a License that includes Vela |
| **Vela cannot confirm this deployment's License yet. The Control Plane has not read its License state; ask again in a minute.** | The Control Plane has just started | Ask again in a minute |
| A message ending **Asking Vela needs the Vela use permission in this realm.** | You lack `vela:use` | Ask for a role that holds it |

The numbers in the limit messages are your realm's values and the seconds left in the minute.

## An answer fails

A failed answer ends with **You can retry this turn.** and a **Retry turn** button. Fix the cause, then retry.

| You see | Why | What to do |
| --- | --- | --- |
| **Vela has no model pool. Assign a published pool in Infrastructure, Smart LLM Pools, Assignments.** | The realm has no pool assigned to Vela | See [Assign a model pool to Vela](administration/assign-a-model-pool.md) |
| A message ending **Check the pool assigned to Vela in Infrastructure, Smart LLM Pools, Assignments.** | The assigned pool is disabled, archived or has no published version | Enable or publish the pool, or assign another |
| **Vela's assigned pool has no model it can use right now. Check provider health and pool members in Infrastructure, Smart LLM Pools.** | Every model in the assigned role is down, or does not meet the role's requirements | Check provider health and the pool's members in **Smart LLM Pools** |
| **The model provider did not answer. Check that the provider host is running and reachable.** | The model host stopped answering during the question | Check the provider host, then retry |
| **Vela used all of its reasoning steps without reaching an answer. Ask a narrower question.** | The question needed more steps than one question allows | Ask about one record or one part at a time |
| **This question needed more tokens than one conversation may spend. Ask a narrower question, or compact the conversation.** | The question, its records and the earlier turns were too large | Ask for less, or use **Summarize earlier turns** |
| **Vela ran out of time before answering. Try again, or ask a narrower question.** | The question took longer than 180 seconds | Retry; if it repeats, ask a narrower question |
| **Vela received an empty response from the configured provider.** | The model returned no text | Retry; if it repeats, check the model in **Smart LLM Pools** |
| **Stopped** beside the answer | You stopped it, or your connection closed | Ask again |

## An answer is not what you expected

| You see | Why | What to do |
| --- | --- | --- |
| **No record behind it** under the answer | Vela read no record and answered from the model alone | Name the record, for example by its case number, or ask **Show the evidence** |
| Vela does not know which page you mean | The page chip was off, or the page is not in the Console navigation | Press the page chip, or attach the page with **Add pages for Vela to read** |
| Vela says it cannot find a case | The number is wrong, or the case is in another realm | Check the number, or choose the case's realm in the top bar |
| A part of the Atlas health summary reads **Withheld** | You lack that part's permission | Ask for the permission it names |
| Vela forgets something said early in a long conversation | It reads the newest turns and a summary of older ones | Open **Show what Vela remembers**, and repeat what matters. See [Ask a question](tasks/ask-a-question.md#what-vela-reads-from-the-conversation). |
| Vela says it changed something, but nothing was staged | Vela only stages changes, it never makes them | Ask again and name exactly what to change |
| A record from an answer opens a page that says it is not found | The record changed or was removed after Vela read it | Ask again for a fresh answer |

## Changes and proposals

| You see | Why | What to do |
| --- | --- | --- |
| **Approve** is disabled with **You cannot decide this request.** | The change was staged for someone else, or you lack the permission to decide it | Ask the person it was staged for |
| **Approve** is disabled with **Approving needs details entered where this request was raised. Open it there to approve.** | The change needs details only its own page can collect | Select **Review and approve** |
| **Expired** in place of the buttons | Nobody decided it in time | Ask Vela to stage it again |
| A case change is refused because the case changed | The case moved on after Vela proposed | Reject it and ask Vela to propose again. See [Decide a case change Vela proposed](atlas/decide-a-proposal.md). |
| Vela says it may not propose case changes | Proposals are turned off in Atlas **AI assistance** | See [Control what Vela may do in Atlas](atlas/control-atlas-tools.md) |

## Conversations and runs

| You see | Why | What to do |
| --- | --- | --- |
| A line ending **Chats you start now stay in this tab only.** | Vela could not read your saved conversations | Reload the page. New chats are not saved until your history can be read. |
| Your conversations are not there | You are in another realm | Choose the realm in the top bar |
| **Import earlier browser history** in the conversation list | This browser holds conversations from before they were saved to accounts | Select it only if they are yours. See [Manage your conversations](tasks/manage-conversations.md#earlier-browser-history). |
| **No Vela runs yet** in **Run history** | You have not asked in this realm, or your runs are past retention | Ask a question; its run appears |
| **Vela run history does not match this search, order and page. Start again from the first page.** | The list changed while you moved between pages | Close the sheet and open it again |
| A question you were refused is not in **Run history** | Questions refused by an ask limit leave no run | Nothing to do |

## Next steps

- [Error codes](reference/error-codes.md)
- [Limits](reference/limits.md)
- [How Vela answers](concepts/how-vela-answers.md)
