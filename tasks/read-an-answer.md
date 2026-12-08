---
description: "Read a Vela answer, check the records it rests on, use a search it wrote, go back to a page it opened, and retry an answer that failed."
tags: [Vela, Answers, Evidence]
publishedAt: "2026-12-05"
updatedAt: "2026-12-05"
---

# Read an answer

A Vela answer is plain text written by a model, together with the records Vela read to write it. Read the answer, then check the records before you act: Vela can be wrong, and the records are what it rests on.

| You want to | Read |
| --- | --- |
| Copy, regenerate or follow up on an answer | [The answer and its actions](#the-answer-and-its-actions) |
| See what an answer rests on | [Check the records behind an answer](#check-the-records-behind-an-answer) |
| Use a search Vela wrote | [Use a search Vela wrote](#use-a-search-vela-wrote) |
| Go back to a page Vela opened | [When Vela opens a page](#when-vela-opens-a-page) |
| Deal with an answer that failed | [When an answer fails](#when-an-answer-fails) |

## The answer and its actions

<figure><picture><source srcset="../.gitbook/assets/vela-answer-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-answer.webp" alt="An answer about CASE-12 with its Copy answer, Regenerate answer and 6 records buttons, the model that answered and the follow-up questions"></picture><figcaption><p>An answer and its actions</p></figcaption></figure>

1. **Copy answer** copies the answer's text.
2. **6 records** opens **Answer details** for this answer. An answer without records shows **Details** instead.
3. **qwen3:14b** is the model that wrote the answer, followed by when it answered.
4. **Explain it simply**, **What should I do next?**, **Show the evidence** and **Write a search for it** send a follow-up question at once. Point at one to see the full question it sends.

**Regenerate answer**, between **Copy answer** and the records button, asks the same question again. The new answer becomes a new version of the turn; move between versions with **Previous turn version** and **Next turn version** under the question.

Beside an answer, a small word shows how it went when it did not simply finish: **Replying** while Vela works, **Stopped** when you stopped it, and **Could not answer** when it failed.

## Check the records behind an answer

<figure><picture><source srcset="../.gitbook/assets/vela-answer-details-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-answer-details.webp" alt="The Answer details panel with the model, when it answered, how long it took, what it was asked with and the six records behind the answer"></picture><figcaption><p>Answer details</p></figcaption></figure>

On the Ask Vela page, **Answer details** stands beside the conversation and follows the answer you select. In the Vela panel, select the records button under an answer.

1. **6 records behind it** counts the records Vela read for this answer. **No record behind it** means Vela answered from the model alone: read it as general guidance.
2. **Asked with** says what went with the question: the page you asked from, the pages you attached, a summary of earlier turns and how many earlier turns. **Model**, **Answered** and **Took** above it say which model answered, when, and how long it took.
3. **case**, at the start of a record, is the kind of record. After it come the record itself, the version Vela read and the field the answer rests on, with when it was read underneath. Select a record to open it in the Console.
4. **Hide answer details** closes the panel. **Show answer details** opens it again.

Vela takes these records from what the product returned to it, never from the model's own words, so a record listed here really was read. An answer lists at most 40 records.

When an answer staged a change, **Staged for approval** in **Answer details** lists it too. See [Approve a change Vela staged](approve-a-change.md).

## Use a search Vela wrote

<figure><picture><source srcset="../.gitbook/assets/vela-search-answer-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-search-answer.webp" alt="A follow-up answer that writes a StrikeQL search to check whether other hosts reached the address"></picture><figcaption><p>A follow-up answer with a search</p></figcaption></figure>

1. **StrikeQL query** heads a search Vela wrote. Vela writes StrikeQL searches in the same read-only editor the Console uses everywhere, with the language's colors. **Expand query editor** opens it larger. Copy the search into Discover to run it.
2. **2 earlier turns** under the question box says your next question carries both turns above, so you can ask Vela to change the search without repeating it.

Vela does not run searches for you. Check a search before you rely on its result, and read [StrikeQL](/docs/strikeql) if you want to change it.

## When Vela opens a page

<figure><picture><source srcset="../.gitbook/assets/vela-opened-page-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-opened-page.webp" alt="An answer that opened the Indexers page, with the Open Indexers button to go back to it"></picture><figcaption><p>An answer that opened a page</p></figcaption></figure>

Ask Vela to take you somewhere, for example "take me to the Indexers page", and the Console opens that page when the answer arrives.

1. **Open Indexers | Infrastructure** goes back to the page later.

Vela opens only pages your navigation shows you. If the page you are leaving has unsaved changes, the Console asks before it leaves, as it does for any link.

## When an answer fails

<figure><picture><source srcset="../.gitbook/assets/vela-failed-answer-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-failed-answer.webp" alt="A question Vela could not answer, with the reason in words and the Retry turn button"></picture><figcaption><p>An answer that failed</p></figcaption></figure>

1. **Vela has no model pool.** begins the reason. A failed answer says what happened and what to do, in words, and ends with **You can retry this turn.**
2. **Retry turn** asks the same question again once the cause is fixed.

A failed or stopped answer is never sent to Vela as an earlier turn. The run it left is in **Run history** with the outcome **Failed** or **Cancelled**.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **No record behind it** | Vela read no record for this answer | Ask **Show the evidence**, or name the record, for example by its case number |
| **Vela used all of its reasoning steps without reaching an answer. Ask a narrower question.** | The question needed more steps than one run allows | Ask about one record or one part at a time |
| **This question needed more tokens than one conversation may spend. Ask a narrower question, or compact the conversation.** | The question and its records were too large | Ask for less, or use **Summarize earlier turns** |
| **Vela ran out of time before answering. Try again, or ask a narrower question.** | The run reached its time limit | Retry; if it repeats, ask a narrower question |
| **Vela received an empty response from the configured provider.** | The model returned no text | Retry; if it repeats, tell your administrator |
| A record opens a page that says it is not found | The record changed or was removed after Vela read it | Ask again for a fresh answer |

## Next steps

- [Approve a change Vela staged](approve-a-change.md)
- [Review your Vela runs](review-your-runs.md)
- [How Vela answers](../concepts/how-vela-answers.md)
