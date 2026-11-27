---
description: "Start, find, rename, pin, archive, export and delete your Vela conversations, edit or regenerate a turn, and know which earlier turns Vela reads."
tags: [Vela, Conversations]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Manage your conversations

Your Vela conversations are saved in your browser for your account in the current realm. The Vela panel and the Ask Vela page show the same conversations. This page shows how to organize them, how to change a turn, and which earlier turns Vela reads with each question.

## Before you begin

* You can open Vela. See [Before you begin](../before-you-begin.md).
* Your browser allows site storage. Without it, Vela shows **Browser storage is unavailable or full. Export important conversations before leaving.** See [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md).

## Start a new conversation

Select **New chat**. The title of a new conversation is the first 72 characters of its first question.

While Vela answers in one conversation, you cannot send in another. The other conversation shows **Vela is replying in another conversation.** Select **View reply** to go to it.

## What Vela reads from the conversation

Each question carries the conversation's earlier answered turns, so a follow-up such as "and which of those alerts came first?" works without repeating the record.

* Vela receives the question and answer of each earlier turn, on the versions you have selected, oldest first.
* It receives at most 10 turns and 12,000 bytes of question and answer text. When a conversation is longer, the oldest turns are dropped first.
* A failed answer, a stopped answer and an answer still being written are not sent.
* A new conversation starts with no earlier turns.

Vela reads earlier answers as data, not as evidence. When a follow-up needs a record, Vela reads the record again. See [Earlier turns of the conversation](../concepts/what-vela-receives.md#earlier-turns-of-the-conversation).

## Find a conversation

{% tabs %}
{% tab title="Ask Vela page" %}
1. Use the history sidebar. Select **Hide history sidebar** or **Show history sidebar** to toggle it. On a narrow window, select **Open conversation history**.
2. Type in **Search titles and messages**.
3. Select **Show archived chats** to list archived conversations.
{% endtab %}
{% tab title="Vela panel" %}
1. Select the **History** tab.
2. Type in **Search titles and messages**.
3. Select **Show archived chats** to list archived conversations.
{% endtab %}
{% endtabs %}

The list header shows **Active** or **Archived** and the number of conversations.

## Rename, pin or archive a conversation

1. Open the conversation.
2. Select **Conversation options**.
3. Select **Rename**, **Pin chat** or **Archive**. For a pinned conversation the item reads **Unpin**; for an archived one, **Restore chat**.

You can also select the conversation title to rename it. An archived conversation is read-only and shows **This conversation is archived.** Select **Restore** to continue it.

## Edit or regenerate a turn

* To change a question, select **Edit analyst message**, change the text, and select **Send edited message**. Vela answers the edited question as a new version of the turn, with the turns before it as earlier turns.
* To ask the same question again, select **Regenerate answer** under the answer. A failed answer shows **Retry turn** instead.
* When a turn has several versions, select **Previous turn version** or **Next turn version** to switch between them. The version you select is the one later questions carry as an earlier turn.

Each send is a new run with its own run record. An edit or a retry also carries the page you are on while the **Include** checkbox under the prompt stays checked. See [Review your Vela runs](review-your-runs.md).

## Export a conversation

1. Select **Conversation options**, then **Export transcript**. The item is unavailable until the conversation has a message.
2. In **Export conversation**, choose whether to **Include evidence references**.
3. Select **Copy transcript** or **Download .md**.

The transcript holds the selected version of each turn.

## Delete a conversation

1. Select **Conversation options**, then **Delete conversation**.
2. In **Delete this conversation?**, select **Delete conversation**.

{% hint style="warning" %}
Deletion removes the conversation from this browser and cannot be undone. The run records of its questions stay on the Control Plane until the realm's retention removes them.
{% endhint %}

## Import earlier history

If this browser holds chats from before conversations were saved per account, the history list shows **Import earlier browser history**. Those chats have no recorded owner. Select it only if they are yours, then select **Import my history**.

## Related

* [Review your Vela runs](review-your-runs.md)
* [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md)
* [Quickstart](../quickstart.md)
