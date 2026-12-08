---
description: "Open Vela from the floating button on any page or from Ask Vela in the top bar, move the button, and find your way around the Vela panel and the Ask Vela page."
tags: [Vela, Console]
publishedAt: "2026-12-05"
updatedAt: "2026-12-05"
---

# Open Vela

Vela is one click away on every Console page. The floating Vela button opens a small panel beside the page you are working on; **Ask Vela** in the top bar opens the full Ask Vela page with your conversation list and the details of each answer. Both show the same conversations.

| You want to | Read |
| --- | --- |
| Ask about the page you are on, without leaving it | [Open the Vela panel](#open-the-vela-panel) |
| Work in a full page with your conversations beside you | [Open the Ask Vela page](#open-the-ask-vela-page) |
| Move the floating button out of the way | [Move the Vela button](#move-the-vela-button) |
| Know what each control at the top of a conversation does | [The controls at the top of a conversation](#the-controls-at-the-top-of-a-conversation) |

## Open the Vela panel

<figure><picture><source srcset="../.gitbook/assets/vela-launcher-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-launcher.webp" alt="An Atlas page with the floating Vela button in the corner and the Ask Vela button in the top bar"></picture><figcaption><p>The Vela button on a Console page</p></figcaption></figure>

1. **Open Vela** is the floating Vela portrait in the corner of every page. Select it to open the Vela panel over the page you are on.
2. **Ask Vela** in the top bar opens the full Ask Vela page instead.

Now and then the Vela button shows a short hint beside it, such as a question you could ask. The hint goes away on its own.

<figure><picture><source srcset="../.gitbook/assets/vela-panel-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-panel.webp" alt="The Vela panel open over the Alerts page with a conversation, the page offered to Vela under the question box and the panel's buttons"></picture><figcaption><p>The Vela panel</p></figcaption></figure>

1. **Summarize CASE-12 and what is still open** is the conversation's title. Select it to switch to another recent conversation, start a **New chat** or open **All conversations**.
2. **New chat** starts an empty conversation.
3. **Conversations** lists every conversation you have, with a search.
4. **Open full conversation** opens the same conversation on the Ask Vela page.
5. **Close chat panel** closes the panel. The conversation stays as it is.
6. **Alerts page** is the chip under the question box that names the page you are on. While it is pressed, Vela is told which page you asked from. Select it to leave the page out.

In the panel, **Answer details** opens from **Conversation options** or from the records button under an answer, and **Back to the conversation** returns you to the chat.

## Open the Ask Vela page

Select **Ask Vela** in the top bar, or **Ask Vela** in the **Account** navigation, beside **Account**, **Approvals** and **Notifications**. The page shows your conversations on the left, the conversation in the middle and the **Answer details** of the selected answer on the right. On a narrow window the conversations and the answer details open in their own windows instead.

The floating Vela button is hidden on this page, because the page is Vela.

When you open Ask Vela from a product page, the question box offers that page, so you can still ask about it. Opened directly, it offers none.

## Move the Vela button

Drag the Vela button anywhere on the screen. With the button focused, the arrow keys move it, Shift with an arrow key moves it farther, and Home puts it back in its corner. The position is kept in this browser.

The Vela button steps aside while a sheet or a dialog is open, so it never covers their buttons.

## The controls at the top of a conversation

<figure><picture><source srcset="../.gitbook/assets/vela-page-header-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-page-header.webp" alt="The top of a conversation on the Ask Vela page with the history sidebar button, the conversation title, Run history, Model assignment and Conversation options"></picture><figcaption><p>The top of a conversation</p></figcaption></figure>

1. **Hide history sidebar** hides your conversation list to give the conversation more room. **Show history sidebar** brings it back.
2. **Summarize CASE-12 and what is still open** is the conversation's title. Select it to switch conversation: **New chat**, your **Recent** conversations and **All conversations**.
3. **Run history** opens **Your Vela runs**, every question you asked with what it read and what it cost. See [Review your Vela runs](review-your-runs.md).
4. **Model assignment** opens the model pool Vela uses in this realm. It shows only when you hold `llm:read`.
5. **Conversation options** renames, pins, archives, summarizes, exports or deletes the conversation. See [Manage your conversations](manage-conversations.md).

The last button, **Hide answer details**, closes the **Answer details** panel. **Show answer details** opens it again.

## Who can do what

| To | You need |
| --- | --- |
| Open Vela and ask | `vela:use` |
| See **Model assignment** | `llm:read` |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| No Vela button and no **Ask Vela** in the top bar | The License does not include Vela | Ask your administrator to check **Licensing** |
| The Vela button is dimmed and shows **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.** | You do not hold `vela:use` in this realm | [Give people access to Vela](../administration/give-access.md) |
| The question box offers no page | You opened Ask Vela directly, or the page is not in the Console navigation | Open Vela from the page itself, or attach it with **Add pages for Vela to read** |

## Next steps

- [Ask a question](ask-a-question.md)
- [Read an answer](read-an-answer.md)
- [Manage your conversations](manage-conversations.md)
