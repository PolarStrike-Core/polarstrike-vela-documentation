---
description: "Ask Vela a question, give it the page you are on or other pages to read, build a guided question, change a question you asked, and see what Vela reads from the conversation."
tags: [Vela, Conversations]
publishedAt: "2026-12-05"
updatedAt: "2026-12-05"
---

# Ask a question

You ask Vela in plain words, from the Vela panel or the Ask Vela page. Vela can also read the page you are on, other pages you choose and the earlier turns of the conversation, so a short question is often enough.

| You want to | Read |
| --- | --- |
| Ask about the page you are on | [Ask from the page you are on](#ask-from-the-page-you-are-on) |
| Let Vela read other pages first | [Add pages for Vela to read](#add-pages-for-vela-to-read) |
| Put a question together step by step | [Build a guided question](#build-a-guided-question) |
| Change a question you already asked | [Edit a question](#edit-a-question) |
| Know what Vela remembers of a long conversation | [What Vela reads from the conversation](#what-vela-reads-from-the-conversation) |

## Ask from the page you are on

<figure><picture><source srcset="../.gitbook/assets/vela-panel-ask-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-panel-ask.webp" alt="The Vela panel over the Alerts page with a question typed, the page offered to Vela and the Send message button"></picture><figcaption><p>Ask about the page you are on</p></figcaption></figure>

1. **Alerts page** is the page chip: under the question box, Vela offers the page you are on. On a page that shows one record, such as an Atlas case, the chip names the record instead. While the chip is pressed, your question goes with the page, so you can ask about "this case" or "these alerts". Select it to leave the page out.
2. **Ask Vela** is the question box. Type your question, up to 4,000 characters. Press Shift and Enter for a new line.
3. **Send message** sends the question. Enter does the same. While Vela answers, the button becomes **Stop response**.

The page tells Vela where you are, not what you may see: Vela still reads every record with your own permissions.

Each conversation answers one question at a time, but other conversations can answer at the same time. A conversation that is answering shows a pulsing dot in the conversation list.

## Add pages for Vela to read

<figure><picture><source srcset="../.gitbook/assets/vela-add-pages-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-add-pages.webp" alt="The Pages for Vela to read list open under the question box, searched for source, with one page chosen"></picture><figcaption><p>Choose pages for Vela to read</p></figcaption></figure>

1. **Add pages for Vela to read** opens **Pages for Vela to read**. It lists the pages your navigation shows you, and only those.
2. **Search pages** narrows the list by page name.
3. **Sources | Collection | Forecast** is one page in the list, here chosen. Select a page to add it, and again to remove it. Vela reads up to three pages with one question; once three are chosen, the others are unavailable until you remove one.

Each chosen page shows as a chip under the question box with the page's name, here **Sources | Collection | Forecast**. Select a chip to remove the page. Vela reads what each page shows, with your permissions, before it answers, and your question shows the pages it was sent with.

Every page you add gives the question more room to work, because reading a page takes time and model steps. See [Limits](../reference/limits.md).

## Build a guided question

<figure><picture><source srcset="../.gitbook/assets/vela-guided-question-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-guided-question.webp" alt="The Build a question dialog at its first question, What would you like help with, with its topics"></picture><figcaption><p>Build a guided question</p></figcaption></figure>

Select **Build a guided question** beside the question box.

1. **Question 1 of 3.** The dialog asks three short questions, one at a time.
2. **What would you like help with?** The topic of your question.
3. **Understand a finding**, **Plan a workflow** or **Work through a problem.** Choose one.
4. **Describe what you need help with.** Or write your own topic here.
5. **Next** goes to **How much detail would help?** (**Quick overview**, **Step-by-step walkthrough** or **Detailed analysis**), then to **What should the answer give you?** (**Clear explanation**, **Recommended next steps** or **Evidence-based summary**).

On the last question, **Use question** puts the finished question in the question box. Read it, change it if you like, and send it. **Previous** goes back a question.

## Edit a question

Point at a question you asked to show its buttons:

- **Copy question** copies its text.
- **Edit analyst message** opens the question for editing. Change the text and select **Send edited message**, or **Cancel message edit** to keep it.

Vela answers the edited question as a new version of the same turn. When a turn has more than one version, **Previous turn version** and **Next turn version** move between them. The version you show is the one Vela reads in later questions and the one an export holds.

Editing and regenerating each send a new question, with its own run.

## What Vela reads from the conversation

<figure><picture><source srcset="../.gitbook/assets/vela-memory-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-memory.webp" alt="A long conversation with the Summary + 3 turns chip under the question box and the list of what Vela reads from this conversation open"></picture><figcaption><p>What Vela reads from the conversation</p></figcaption></figure>

Each question carries the earlier turns of the conversation, so a follow-up such as "and which of those came first?" works without repeating yourself.

1. **Summary + 3 turns** is the memory chip under the question box. It says what goes with your next question; in a shorter conversation it reads, for example, **2 earlier turns**. Select it to send the next question without them.
2. **Summary of the first 3 turns** is the summary Vela reads in place of the oldest turns. Open this list with **Show what Vela remembers**, the arrow beside the chip.
3. **Then word for word** lists the newer questions Vela reads in full.

Vela reads at most the 10 newest turns, up to 12,000 bytes of questions and answers. When a conversation grows past that, Vela first folds the turns that no longer fit into a summary, keeping the newest four word for word, and the conversation shows **Vela reads a summary of the 3 turns above** where the summary ends. You can also fold the conversation yourself with **Summarize earlier turns** in **Conversation options**; it keeps the newest two turns word for word.

A summary is written by the model, counts against the same per-minute limits as a question, and is not a run. Failed and stopped answers are never sent as earlier turns, and Vela never treats an earlier answer as proof: when a follow-up needs a record, it reads the record again.

## Who can do what

| To | You need |
| --- | --- |
| Ask, edit a question or summarize a conversation | `vela:use` |
| Attach a page | The permission that opens the page; it must show in your navigation |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **You asked Vela 20 questions this minute, the most this realm allows per person. Ask again in 34 seconds.** | You reached your questions per minute. The numbers are your realm's. | Wait for the time the message gives, then ask again |
| **You already have 2 Vela questions running, the most this realm allows at once. Wait for one to finish, then ask again.** | Too many of your questions are running, in any tab | Wait for an answer, or stop one |
| **Everyone in this realm together asked Vela 120 questions this minute, the realm's limit. Ask again in 34 seconds.** | The whole realm reached its questions per minute | Ask again when the message says |
| **Vela could not summarize the earlier turns. Vela read the newest turns that fit instead.** | The summary could not be written | Your question still went. Start a **New chat** if the oldest turns matter. |
| **Nothing to summarize yet: Vela reads every turn of this conversation word for word.** | The conversation is still short | Nothing to do |
| A page is missing from **Pages for Vela to read** | The page is not in your navigation | Ask for the permission that opens it |

## Next steps

- [Read an answer](read-an-answer.md)
- [Approve a change Vela staged](approve-a-change.md)
- [Manage your conversations](manage-conversations.md)
