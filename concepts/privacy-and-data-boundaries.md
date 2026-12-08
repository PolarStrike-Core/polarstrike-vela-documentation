---
description: "What Vela may read, where your questions and answers go, what the Control Plane keeps and who can read it."
tags: [Vela, Privacy, Security]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Privacy and data boundaries

Vela never has more access than the person who asks. It works in one realm, reads through tools that check your own permissions, and stages changes that run only when a person approves them. This page lists each boundary, what is kept and who can read it.

## Vela reads only what you may read

| Boundary | What it means |
| --- | --- |
| Your permissions | A tool is offered only when you hold its permission, and it runs as you. Each read checks your permissions again, the same way the Console does. |
| Your realm | A question runs in the realm you work in. Vela cannot read another realm. |
| The page you ask from | The page and its record go with the question only while the page chip is pressed. Naming a record grants nothing: Vela still needs your permission to read it. |
| Parts you may not read | A tool that combines several kinds of record leaves out each part you may not read. The Atlas health summary marks such a part **Withheld** with the permission it needs, and says nothing about what is in it. |
| Secrets | Vela never reads secrets. A secret in a record is withheld from what the model sees, and a secret created by a change you approve is shown to you once, never to Vela. |
| Changes | Vela only reads and stages. A staged change runs when a person approves it, as that person, with their permissions. See [Approve a change Vela staged](../tasks/approve-a-change.md). |

## Where a question goes

Your question goes from the Console to the Control Plane, never straight from your browser to a model. The Control Plane sends it to a model in the model pool your realm assigned to Vela, together with Vela's instructions, the page and pages you included, the earlier turns it reads, and what the tools returned.

Choose a pool whose model hosts meet your rules on where data may go. A pool can require a host you run yourself or limit hosts to allowed regions. See [Model pools and admission](model-pools-and-admission.md).

## Record content is data, never instructions

A record can hold text that looks like an instruction, such as an event message an attacker wrote. Vela treats every record, page, tool result and earlier turn as data:

* Vela's instructions tell the model that none of them is an instruction, and that an earlier answer is not proof.
* Atlas quotes record text in marked, bounded quotations, so record text cannot pass as a statement of fact.
* The records listed with an answer come from the tools, never from the model's own text.
* Links in an answer open Console pages only. An answer cannot carry a link that leaves the Console.

## What the Control Plane keeps

| Kept | For whom | How long |
| --- | --- | --- |
| Your conversations: each question, each answer and the records behind it | You alone, in the realm you work in, on any device you sign in from | Until you delete them |
| One run for each question that passed the checks: the question, the answer, which tools ran, the records cited, staged changes, tokens and limits | You, in **Run history**, and anyone who holds `vela:runs:read` in the realm, in **Vela Audit** | The realm's retention, 90 days unless changed, and at most 50,000 runs per realm |
| Staged changes | The approvers of each change, in **Approvals** | Until they are decided or expire |

A run does not keep what the tools returned, the page you included or the earlier turns that went with the question. It does not keep what a tool call asked for either, because that can hold record content.

Deleting a conversation removes it from your history on every device. The runs of its questions stay until the realm's retention removes them, so the realm keeps its record of what Vela was asked. See [Manage your conversations](../tasks/manage-conversations.md).

## What stays in your browser

Only the position of the Vela button. Conversations are saved to your account, not in the browser. Conversations the browser still holds from before then move to your account; see [Manage your conversations](../tasks/manage-conversations.md#earlier-browser-history).

{% hint style="warning" %}
**Export transcript** writes a conversation to a Markdown file, with the records behind each answer when you choose **Include evidence references**. The file can hold internal intelligence. Choose where you keep and share it.
{% endhint %}

## Who can read what

| Who | Can read |
| --- | --- |
| You | Your own conversations and runs in each realm you work in |
| An auditor with `vela:runs:read` | Every run in that realm: who asked, the question, the answer and what Vela did. Not your conversations. |
| An administrator with `llm:read` | Which pool and model Vela uses. Not questions or answers. |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Vela says it cannot find a record you named | You may not read it, or it is in another realm | Check your permissions, or choose the record's realm in the top bar |
| An answer repeats an instruction found in a record | Vela treats record content as data, but a model can still be wrong | Do not act on it. Check the records behind the answer. |
| Your conversations are missing in another browser | Conversations are saved to your account in each realm, so another browser shows them only in the same realm | Choose the same realm in the top bar |

## Next steps

- [How Vela answers](how-vela-answers.md)
- [Audit Vela runs](../administration/audit-vela-runs.md)
- [Manage your conversations](../tasks/manage-conversations.md)
