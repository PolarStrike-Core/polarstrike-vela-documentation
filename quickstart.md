---
description: "Open Vela, ask your first question, check what the answer rests on and find the run it left."
tags: [Vela, Quickstart]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Quickstart

This quickstart takes you from any Console page to a checked Vela answer in about five minutes. You open Vela, ask a question, look at the records behind the answer and find the run Vela recorded.

Before you start, check [Before you begin](before-you-begin.md): Vela needs a License that includes it, a model pool in your realm and the `vela:use` permission.

## Step 1: Open Vela and start a chat

<figure><picture><source srcset=".gitbook/assets/vela-home-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/vela-home.webp" alt="A new chat on the Ask Vela page with the greeting, the Ask Vela question box and the four starter questions"></picture><figcaption><p>A new chat</p></figcaption></figure>

Select **Ask Vela** in the top bar. The Ask Vela page opens on your most recent conversation.

1. **New chat** starts an empty conversation. Vela greets you by your first name and asks **What would you like to understand?**
2. **Ask Vela** is the question box. Type your question in plain words.
3. **Prioritize my next move** and the other starters fill the question box with a ready question that you can change. They do not send it.
4. **Build a guided question** helps you put a question together in three steps.
5. **Add pages for Vela to read** lets Vela read up to three pages before it answers.

## Step 2: Ask your question

1. Type a question in **Ask Vela**, for example:

   ```text
   Summarize CASE-12 and tell me what is still open.
   ```

2. Press Enter, or select **Send message**. Press Shift and Enter for a new line.
3. While Vela works, the answer area tells you what it is doing: **Reading your question**, **Looking up the records you may read**, **Weighing what they show**, then **Writing the answer**. Select **Stop response** if you change your mind.

{% hint style="info" %}
Each question you send is a run: it uses model time and is recorded. Ask about one thing at a time for the clearest answers.
{% endhint %}

## Step 3: Read the answer and its records

<figure><picture><source srcset=".gitbook/assets/vela-answer-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/vela-answer.webp" alt="An answer about CASE-12 with its Copy answer, Regenerate answer and 6 records buttons, the model that answered and the follow-up questions"></picture><figcaption><p>An answer and its actions</p></figcaption></figure>

1. **Copy answer** copies the answer as text. **Regenerate answer**, beside it, asks the same question again for a fresh answer.
2. **6 records** shows the records the answer rests on in **Answer details**. Open each one to check it before you act.
3. **qwen3:14b** is the model that answered, with the time of the answer.
4. **Explain it simply**, **What should I do next?**, **Show the evidence** and **Write a search for it** ask a follow-up at once, with the answer in mind.

## Step 4: Find the run Vela recorded

<figure><picture><source srcset=".gitbook/assets/vela-your-runs-dark.webp" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/vela-your-runs.webp" alt="The Your Vela runs sheet with the search field and the table of runs with Asked, Question, Outcome, Tool calls, Tokens and Model"></picture><figcaption><p>Your Vela runs</p></figcaption></figure>

Select **Run history** at the top of the conversation.

1. **Search your questions** finds a run by the words you asked.
2. **Failed** in **Outcome** marks a question that got no answer; the others read **Answered** or **Cancelled**. Your newest question is the first row.
3. **Tool calls** and **Tokens** show how much work the answer took.

{% hint style="success" %}
A run that reads **Answered**, with a model name, means the License, the model pool and your permission all work.
{% endhint %}

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Ask Vela** is disabled | You do not hold `vela:use` in this realm | [Give people access to Vela](administration/give-access.md) |
| **Vela has no model pool. Assign a published pool in Infrastructure, Smart LLM Pools, Assignments.** | No pool is assigned to Vela in this realm | [Assign a model pool to Vela](administration/assign-a-model-pool.md) |
| **The model provider did not answer. Check that the provider host is running and reachable.** | The model behind the pool did not answer | See [Troubleshooting](troubleshooting.md) |

## Next steps

- [Ask a question](tasks/ask-a-question.md)
- [Read an answer](tasks/read-an-answer.md)
- [How Vela answers](concepts/how-vela-answers.md)
- [Summarize an Atlas case](atlas/summarize-a-case.md)
