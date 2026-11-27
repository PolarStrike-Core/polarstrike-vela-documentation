---
description: "Open Vela from any Console page, ask your first question, and check the answer, its evidence and its run record."
tags: [Vela, Quickstart]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Ask Vela your first question

This quickstart takes you from an open Console page to a recorded Vela answer. It takes about five minutes.

## Before you begin

* Your deployment licenses Vela. See [A license that includes Vela](before-you-begin.md#a-license-that-includes-vela).
* Your realm has a published Smart LLM Pool assigned to Vela. See [Assign a model pool to Vela](administration/assign-a-model-pool.md).
* You hold `vela:use`. See [Give people access to Vela](administration/give-access.md).
* A realm is selected in the scope selector. See [Privacy and data boundaries](concepts/privacy-and-data-boundaries.md).

## Open Vela

{% tabs %}
{% tab title="Vela panel" %}
1. On any Console page, select the Vela launcher, the floating Vela portrait labeled **Open Vela**.
2. The panel opens on the **Chat** tab.

If the launcher is disabled, its tooltip reads **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.** If it is missing, the license does not include Vela. See [Before you begin](before-you-begin.md).

You can drag the launcher to another place on the screen. With the launcher focused, the arrow keys move it, Shift moves it farther, and Home resets its position. The launcher steps aside while a sheet or dialog is open.
{% endtab %}
{% tab title="Ask Vela page" %}
1. Select **Ask Vela** in the top bar, or **Ask Vela** in the **Account** navigation group.
2. The page opens at `/ask-vela` with the line **Vela uses the shared model pool assigned to this realm. Every run is recorded.**

The floating launcher is hidden on this page. The top-bar **Ask Vela** button follows the same rules as the launcher: disabled with the same tooltip without `vela:use`, and hidden when the license does not include Vela.
{% endtab %}
{% endtabs %}

<figure><picture><source srcset=".gitbook/assets/vela-ask-vela-home-dark.png" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/vela-ask-vela-home.png" alt="The Ask Vela page with the heading What would you like to understand, three starter questions and the Ask Vela prompt"></picture><figcaption><p>The Ask Vela page before the first question.</p></figcaption></figure>

## Ask a question

1. Type your question in the **Ask Vela** prompt, or select a starter: **Prioritize my next move**, **Explain a finding** or **Work through a problem**. A starter fills the prompt; it does not send.
2. Check the page context above the prompt. **Include** followed by the page's label, for example **Include the Incidents page**, sends the page you asked from with the question. Clear the checkbox to send no page. See [The page you ask from](concepts/what-vela-receives.md#the-page-you-ask-from).
3. Press Enter or select **Send message**. Press Shift and Enter for a new line. A question holds up to 4,000 characters.
4. While Vela works, the reply reads **Retrieving evidence and composing an answer**. Select **Stop response** to cancel. The answer then reads **Response stopped.** and the run is recorded as cancelled.

On the Ask Vela page, the checkbox offers the last product page you visited before you opened Ask Vela. Opened directly, the page offers none.

To build a question step by step, select **Build a guided question**, answer the three prompts in **Build a question**, and select **Use question**.

{% code title="Example question in a realm where Atlas is installed" %}
```text
Summarize Atlas health: which sources have open issues, which Indexers have stopped reporting, and which Detection Rules need attention?
```
{% endcode %}

## Read the answer

Each answer shows **Vela**, the model that served it, and three actions: **Copy answer**, **Regenerate answer** and a **sources** count.

1. Select the **sources** count. The **Answer evidence** view lists each record that a tool returned, with its type, its ID and when it was observed. Select a record to open it in the Console.
2. If the answer staged a change, it shows **Staged for approval. Nothing has been changed yet.** with a **Review and approve** link. See [Approve or reject a Vela proposal](atlas/decide-a-proposal.md).
3. If the answer failed, it shows the error code and the Control Plane's message, then **You can retry this turn.** and **Retry turn**. See [Troubleshoot Vela](troubleshooting.md).

{% hint style="info" %}
Each question carries the conversation's earlier answered turns, up to 10 turns and 12,000 bytes, so a follow-up can refer to an earlier answer. A new conversation starts with none. See [What Vela reads from the conversation](tasks/manage-conversations.md#what-vela-reads-from-the-conversation).
{% endhint %}

## Confirm the run was recorded

1. Open the **Ask Vela** page and select **Run history**.
2. Your question is the first row of **Your Vela runs**, with its **Outcome**, **Tool calls**, **Tokens** and **Model**.

{% hint style="success" %}
A row with the outcome **Answered** and a model name means the license, the pool assignment and your permission all work.
{% endhint %}

## Next steps

* [How Vela answers](concepts/how-vela-answers.md)
* [Manage your conversations](tasks/manage-conversations.md)
* [Review your Vela runs](tasks/review-your-runs.md)
* [Summarize an Atlas incident](atlas/summarize-an-incident.md)
