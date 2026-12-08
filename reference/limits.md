---
description: "Every limit Vela works within, in one place: per question, what goes with a question, ask limits, conversations, run history and the Atlas tools."
tags: [Vela, Reference, Limits]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Limits

Vela's limits are fixed unless the table names a setting. A setting can raise or lower a limit within its range, but never turn it off. Each run shows the limits it ran under, in **Run limits**. See [Review your Vela runs](../tasks/review-your-runs.md).

| You want to know | Read |
| --- | --- |
| How far one question may go | [Each question](#each-question) |
| What may go with a question | [What goes with a question](#what-goes-with-a-question) |
| How often people may ask | [Ask limits](#ask-limits) |
| How many conversations you may keep | [Conversations](#conversations) |
| How long runs are kept | [Run history](#run-history) |
| What the Atlas tools return | [Atlas tools](#atlas-tools) |

## Each question

| Limit | Value | When it is reached |
| --- | --- | --- |
| Model steps, the answering step included | 8 | **Vela used all of its reasoning steps without reaching an answer. Ask a narrower question.** |
| Tool calls | 6 | Vela answers with what it found, and the run notes **Tool-call budget reached** |
| Tokens sent and written, across every step | 60,000 | **This question needed more tokens than one conversation may spend. Ask a narrower question, or compact the conversation.** |
| Tokens in one model reply | 4,096 | The reply stops at that length |
| One tool call | 30 seconds | The model is told the call took too long |
| The whole question | 180 seconds | **Vela ran out of time before answering. Try again, or ask a narrower question.** |
| One tool result the model sees | 12,000 bytes | The result is cut and the model is told |
| Tools offered | 24 | Further tools are not offered |
| Records listed with the answer | 40 | Further records are left out |

Each page you attach adds 2 model steps, 2 tool calls, 20,000 tokens and 60 seconds to these limits.

## What goes with a question

| Limit | Value |
| --- | --- |
| Question | 4,000 characters, the same for an edited question |
| Pages you attach | 3 |
| Earlier turns Vela reads word for word | The newest 10 that fit in 12,000 bytes of question and answer text; older turns are left out whole |
| Summary of earlier turns | 8,000 bytes |
| Turns kept word for word after a summary | The newest 4 when Vela summarizes on its own, the newest 2 when you choose **Summarize earlier turns** |

A summary counts against your ask limits like a question, but it is not a run.

## Ask limits

| Setting in **Vela limits** | Default | Range |
| --- | --- | --- |
| **Vela asks in flight per person** | 2 | 1 to 16 |
| **Vela asks per person per minute** | 20 | 1 to 600 |
| **Vela asks per realm per minute** | 120 | 1 to 10,000 |

Minutes are clock minutes. The counts hold across every Control Plane in the deployment. See [Model pools and admission](../concepts/model-pools-and-admission.md#the-ask-limits) and [Change Vela limits](../administration/change-ask-limits.md).

## Conversations

| Limit | Value |
| --- | --- |
| Conversations per person in a realm | 500 |
| Messages in one conversation | 1,500 |
| Size of one conversation | 4 MB |
| Title made from the first question | 72 characters |

## Run history

| Limit | Value |
| --- | --- |
| How long runs are kept, setting **Vela run history retention (days)** | 90 days by default, 7 to 3,650 |
| Runs kept per realm | 50,000, the newest |
| Search text | 200 characters |

## Atlas tools

| Limit | Value |
| --- | --- |
| Linked alerts in a case summary | **Alerts per case summary**, 10 by default, 1 to 50 |
| Open tasks in a case summary | 10, required and overdue first |
| History entries in a case summary | 5, newest first |
| Items in each part of the health summary | 10, with the total |
| Vela's reason for a proposal | 4,000 bytes |
| Records cited in a proposal | 50 |
| How long a proposal waits | **Proposal lifetime**, 24 hours by default, 1 to 168 |
| A reason for rejecting | 2,000 characters |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The question box accepts no more text | The question reached 4,000 characters | Shorten it, or attach a page instead of pasting its content |
| You cannot attach another page | Three pages are attached | Remove one first |
| A conversation cannot be saved | It reached 1,500 messages or 4 MB, or you have 500 conversations | Start a new chat, or delete conversations you no longer need |

## Next steps

- [How Vela answers](../concepts/how-vela-answers.md)
- [Change Vela limits](../administration/change-ask-limits.md)
- [Error codes](error-codes.md)
