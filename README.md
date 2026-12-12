---
description: "What Vela is, where you open it in the Console, what it can do for you, and where to start reading."
tags: [Vela, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-12-12"
---

# Vela

Vela is the assistant built into the PolarStrike Security Platform. Ask it a question in plain words from any page: it reads what you may read in the product, answers with the records behind its answer, opens pages for you and prepares changes that you approve before anything happens.

| You want to | Read |
| --- | --- |
| Check that Vela can run for you | [Before you begin](before-you-begin.md) |
| Ask your first question | [Quickstart](quickstart.md) |
| Open Vela from a page or as a full page | [Open Vela](tasks/open-vela.md) |
| Give Vela the page you are on, other pages or a guided question | [Ask a question](tasks/ask-a-question.md) |
| Check what an answer rests on | [Read an answer](tasks/read-an-answer.md) |
| Approve or decline a change Vela prepared | [Approve a change Vela staged](tasks/approve-a-change.md) |
| Find, rename, pin, archive, export or delete a conversation | [Manage your conversations](tasks/manage-conversations.md) |
| See every question you asked and what it cost | [Review your Vela runs](tasks/review-your-runs.md) |
| Choose the model Vela uses, its limits and who may use it | [Administration](administration/assign-a-model-pool.md) |

## The Vela workspace

<figure><picture><source srcset=".gitbook/assets/vela-workspace-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/vela-workspace.webp" alt="The Ask Vela page with the conversation list, an answered question about a case, the question box and the Answer details panel"></picture><figcaption><p>The Ask Vela page</p></figcaption></figure>

Select **Ask Vela** in the top bar to open this page from anywhere in the Console.

1. **Today** and the groups below it list every conversation you had with Vela, saved to your account, newest first.
2. **Still open** is part of an answer. Vela answers in plain words, from the records it read.
3. **Ask Vela** is the question box. Type your question here.
4. **Answer details** shows the model that answered, what it was asked with, and the records the answer rests on.

## What Vela can do

| Vela can | How | Read |
| --- | --- | --- |
| Answer questions and explain findings | From the model your realm assigned to Vela | [How Vela answers](concepts/how-vela-answers.md) |
| Look things up in the product | It reads with your own permissions, the same way the Console does, and lists the records it used | [Read an answer](tasks/read-an-answer.md) |
| Read the pages you choose | You attach up to three pages to a question | [Ask a question](tasks/ask-a-question.md#add-pages-for-vela-to-read) |
| Open a page for you | Ask "take me to the Indexers page". It opens only pages your navigation shows you. | [Read an answer](tasks/read-an-answer.md#when-vela-opens-a-page) |
| Prepare a change | It stages the change. Nothing happens until you select **Approve**, and then it runs as you. | [Approve a change Vela staged](tasks/approve-a-change.md) |
| Write a StrikeQL search | It writes the search in the StrikeQL editor, ready to copy | [Read an answer](tasks/read-an-answer.md) |
| Summarize an Atlas case or Atlas health | Atlas gives Vela its own tools for these | [Atlas tools for Vela](atlas/vela-in-atlas.md) |
| Keep a record of every question | Each question is saved as a run, for you and for auditors | [Review your Vela runs](tasks/review-your-runs.md) |

Vela never has more access than you. It cannot read a record you may not read, cannot open a page you may not open, and cannot change anything without your approval. Vela and Polaris are the only parts of PolarStrike that use AI.

{% hint style="info" %}
Vela can be wrong. Check the records behind an answer before you act on it, the way the line under the question box reminds you.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| No **Ask Vela** in the top bar and no Vela button | The License does not include Vela | See [Before you begin](before-you-begin.md) |
| The Vela button is dimmed | You do not hold `vela:use` (**Vela: use**) in this realm | Ask an administrator. See [Give people access to Vela](administration/give-access.md). |
| Another message under your question | Vela explains each refusal and failure in words | Find the message in [Troubleshoot Vela](troubleshooting.md) |

## Next steps

- [Before you begin](before-you-begin.md)
- [Quickstart](quickstart.md)
- [Privacy and data boundaries](concepts/privacy-and-data-boundaries.md)
- [Vela across products](vela-across-products.md)
