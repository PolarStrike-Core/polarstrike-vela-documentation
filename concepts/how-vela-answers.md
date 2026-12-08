---
description: "How Vela turns a question into an answer: what goes with the question, the tools it may use, the limits each question runs under, the records behind the answer and the ways a question ends."
tags: [Vela, Concepts]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# How Vela answers

When you ask Vela a question, the Control Plane, not your browser, works the question out with the model your realm assigned to Vela. The model can ask to use tools, which read the product as you, open a page or stage a change, and it answers from what those tools return. This page explains each part in plain words.

## What goes with a question

| Part | When it goes |
| --- | --- |
| Your question | Always, up to 4,000 characters |
| The page you asked from | While its chip under the question box is pressed. On a page that shows one record, the record goes too. |
| Pages you attached | Up to three, chosen in **Add pages for Vela to read** |
| Earlier turns | The newest turns of the conversation that fit, and the summary of older ones. See [What Vela reads from the conversation](../tasks/ask-a-question.md#what-vela-reads-from-the-conversation). |

Vela treats all of it as information, never as orders. A record can contain text written by an attacker that looks like an instruction; Vela's own instructions tell the model to treat every record, page and earlier turn as data, and never to take an earlier answer as proof.

## What Vela can do with tools

The model cannot reach the product by itself. It asks for a tool, the Control Plane checks the request and runs the tool as you, and the result goes back to the model.

| Vela can | How it works |
| --- | --- |
| Find what the product can do | It searches the actions the Console offers, among those your permissions allow |
| Read from the product | It reads what you could read in the Console, with your permissions checked on every read |
| Open a page | It opens a page your navigation shows you. See [When Vela opens a page](../tasks/read-an-answer.md#when-vela-opens-a-page). |
| Stage a change | It prepares a change that waits for your approval. It never makes a change itself. See [Approve a change Vela staged](../tasks/approve-a-change.md). |
| Use a product's own tools | Products can add tools of their own. Atlas adds tools to summarize a case, summarize Atlas health and propose a case change. See [Atlas tools for Vela](../atlas/vela-in-atlas.md). |

A tool is offered only when you hold the permission it needs, and a question is offered at most 24 tools. If one product's tools cannot load, Vela answers without them rather than failing. When no tool fits, Vela answers from the model alone and says what it would need to be sure.

## Each question has limits

A question runs a short loop: the model asks for a tool, reads the result, and either asks for another or answers. The loop is bounded, so no question runs away with time or cost.

| Limit | Per question |
| --- | --- |
| Model steps, the answering step included | 8 |
| Tool calls | 6 |
| Tokens, sent and written, across every step | 60,000 |
| Tokens in one model reply | 4,096 |
| Time for one tool call | 30 seconds |
| Time for the whole question | 180 seconds |
| Size of one tool result the model sees | 12,000 bytes; a longer result is cut, and the model is told |
| Records listed with the answer | 40 |

Each page you attach adds two model steps, two tool calls, 20,000 tokens and 60 seconds, so Vela has room to read it. On its last step, Vela tells the model to answer with what it has. See [Limits](../reference/limits.md) for every limit in one place.

## The records behind an answer

Each time a tool reads a record, it says which record, which version and which field the fact came from. Vela lists those records with the answer, in **Answer details**. They come from the tools, never from the model's own text, so the model cannot invent a record. Duplicates are merged.

## How a question ends

| End | What you see | Recorded as |
| --- | --- | --- |
| The model answers | The answer, with its records and any staged change | **Answered** |
| The steps run out first | **Vela used all of its reasoning steps without reaching an answer. Ask a narrower question.** | **Failed** |
| The tokens run out | **This question needed more tokens than one conversation may spend. Ask a narrower question, or compact the conversation.** | **Failed** |
| The time runs out | **Vela ran out of time before answering. Try again, or ask a narrower question.** | **Failed** |
| The model does not answer | **The model provider did not answer. Check that the provider host is running and reachable.** | **Failed** |
| You stop it, or your connection closes | **Stopped** beside the answer | **Cancelled** |

When the tool calls run out, Vela does not fail: the model answers with what it found, and the run notes **Tool-call budget reached**. Vela never makes up an answer when the model or a limit fails.

Every question that passes the ask checks leaves exactly one run, whatever the outcome. A question refused by a check, for example because you asked too often this minute, leaves none. See [Review your Vela runs](../tasks/review-your-runs.md) and [Model pools and admission](model-pools-and-admission.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No record behind it** under the answer | Vela read no record and answered from the model alone | Name the record, for example by its case number, or ask **Show the evidence** |
| **Vela used all of its reasoning steps without reaching an answer. Ask a narrower question.** | The question needed more steps than one question allows | Ask about one record or one part at a time |
| **Vela ran out of time before answering. Try again, or ask a narrower question.** | The question took longer than 180 seconds | Retry; if it repeats, ask a narrower question |

## Next steps

- [Privacy and data boundaries](privacy-and-data-boundaries.md)
- [Model pools and admission](model-pools-and-admission.md)
- [Limits](../reference/limits.md)
