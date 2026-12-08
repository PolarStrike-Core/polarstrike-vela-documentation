---
description: "Find, rename, pin, archive, summarize, export and delete your Vela conversations, which are saved to your account on the Control Plane."
tags: [Vela, Conversations]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Manage your conversations

Your Vela conversations are saved to your account on the Control Plane, in the realm you work in. You see the same conversations in the Vela panel and on the Ask Vela page, on any device you sign in from.

| You want to | Read |
| --- | --- |
| Find an earlier conversation | [Find a conversation](#find-a-conversation) |
| Rename, pin or archive a conversation from the list | [Organize conversations from the list](#organize-conversations-from-the-list) |
| Work on the conversation you have open | [Conversation options](#conversation-options) |
| Keep a copy outside the Console | [Export a conversation](#export-a-conversation) |
| Remove a conversation | [Delete a conversation](#delete-a-conversation) |

## Find a conversation

<figure><picture><source srcset="../.gitbook/assets/vela-history-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-history.webp" alt="The conversation list on the Ask Vela page with New chat, Show archived chats, the search field, a pinned conversation, today's conversations and the count of saved conversations"></picture><figcaption><p>Your conversations</p></figcaption></figure>

1. **New chat** starts an empty conversation. It is saved once you ask its first question, and its first question, up to 72 characters, becomes its title.
2. **Show archived chats** lists your archived conversations instead. **Show active chats** goes back.
3. **Search conversations** finds a conversation by a word in its title or its messages, and shows the matching line under each title.
4. **Pinned** conversations stay at the top. The others are grouped by when they last changed: **Today**, **Yesterday**, **Previous 7 days**, **Previous 30 days** and **Older**.
5. **Chat options** on each row, shown when you point at it, pins, renames, archives or deletes that conversation.
6. **6 conversations, saved to your account** counts the conversations in the list.

In the Vela panel, select **Conversations** to see the same list. The conversation title at the top of a conversation also opens your **Recent** conversations and **All conversations**.

## Organize conversations from the list

<figure><picture><source srcset="../.gitbook/assets/vela-row-options-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-row-options.webp" alt="The Chat options menu of a conversation in the list with Pin chat, Rename, Archive and Delete"></picture><figcaption><p>Chat options</p></figcaption></figure>

1. **Pin chat** keeps the conversation at the top of the list. On a pinned conversation it reads **Unpin**.
2. **Rename** lets you type a new title in place. Press Enter to keep it, or Escape to cancel.
3. **Archive** moves the conversation out of the list without deleting it. On an archived conversation it reads **Restore chat**.
4. **Delete** removes the conversation after you confirm. See [Delete a conversation](#delete-a-conversation).

An archived conversation is read only. Its question box reads **This conversation is archived.** with a **Restore** button that brings it back to the list.

## Conversation options

<figure><picture><source srcset="../.gitbook/assets/vela-conversation-options-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-conversation-options.webp" alt="The Conversation options menu with Rename, Pin chat, Archive, Summarize earlier turns, Export transcript and Delete conversation"></picture><figcaption><p>Conversation options</p></figcaption></figure>

Select **Conversation options** at the top of the conversation you have open.

1. **Rename** lets you type a new title in place of the one at the top. **Pin chat** and **Archive**, below it, work as they do in the list.
2. **Summarize earlier turns** folds the older turns into a summary that Vela reads in their place, keeping the newest two word for word. In a short conversation it is unavailable and says **Nothing to summarize yet: Vela reads every turn of this conversation word for word.** See [What Vela reads from the conversation](ask-a-question.md#what-vela-reads-from-the-conversation).
3. **Export transcript** opens **Export conversation**. See [Export a conversation](#export-a-conversation).
4. **Delete conversation** removes the conversation after you confirm.

## Export a conversation

<figure><picture><source srcset="../.gitbook/assets/vela-export-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-export.webp" alt="The Export conversation dialog with Include evidence references, Copy transcript and Download .md"></picture><figcaption><p>Export conversation</p></figcaption></figure>

1. **Include evidence references** adds the records behind each answer to the transcript.
2. **Copy transcript** copies the conversation as Markdown.
3. **Download .md** saves it as a Markdown file.

The transcript holds the version of each turn that you show. The dialog reminds you that **The file may contain internal intelligence. Choose where you share it.** **Export transcript** is unavailable until the conversation has a message.

## Delete a conversation

1. Select **Delete conversation** in **Conversation options**, or **Delete** in a row's **Chat options**.
2. The confirmation **Delete this conversation?** says that the conversation and its messages will be deleted from your history on every device, that this cannot be undone, and that your realm keeps its record of what Vela was asked.
3. Select **Delete conversation** to delete it, or **Cancel** to keep it.

Deleting a conversation does not delete its runs. Each question stays in your run history, and in **Vela Audit**, until the realm's retention removes it. See [Review your Vela runs](review-your-runs.md).

## Earlier browser history

Before conversations were saved to accounts, the Console kept them in the browser. Conversations of yours from that time are moved to your account the first time you open Vela. If the browser holds older conversations that belong to no account, the list shows **Import earlier browser history**. Select it only if they are yours, then confirm **Import my history**: they are saved to your account and cleared from the browser.

## Limits

| Limit | Value |
| --- | --- |
| Conversations per person in a realm | 500 |
| Messages in one conversation | 1,500 |
| Size of one conversation | 4 MB |
| Title | 72 characters when it is made from the first question |

## Who can do what

| To | You need |
| --- | --- |
| Read your own conversations | A signed-in session in the realm |
| Save, rename, pin, archive or delete them | `vela:use` |

Your conversations are yours alone: the Console offers no way for anyone else to open them. What an auditor can read is your runs, each with its question and Vela's answer. See [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A line above the conversation ending **Chats you start now stay in this tab only.** | Vela could not read your saved conversations | Reload the page. New chats are not saved until your history can be read. |
| A message ending **Saving chats needs the Vela use permission in this realm.** | You no longer hold `vela:use` | Ask an administrator for a role that holds it |
| Your conversations are not there | You are in another realm | Choose the realm in the top bar |
| A conversation cannot be saved because it is too large or you have too many | The limits above | Delete or export conversations you no longer need |

## Next steps

- [Review your Vela runs](review-your-runs.md)
- [Ask a question](ask-a-question.md)
- [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md)
