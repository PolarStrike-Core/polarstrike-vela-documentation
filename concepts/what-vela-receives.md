---
description: "Understand what Vela receives with each question: the question, the page you ask from and the earlier turns of the conversation, with their limits."
tags: [Vela, Concepts, Page context, Conversation history]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# What Vela receives

Each Vela question reaches the Control Plane as one request. Besides the question, it can carry the page you asked from and the earlier turns of the conversation. Vela reads both as untrusted context. This page lists what each part holds, its limits, and when the Console sends it.

## The parts of a request

Each run starts from one request with three parts:

| Part | What it holds | Limit |
| --- | --- | --- |
| `question` | Your question as you typed it | 16,000 bytes at the Control Plane. The Console prompt holds 4,000 characters. |
| `context` (optional) | The page you asked from: its `label`, its Console `route`, the `product` it belongs to, and the record it shows as `entity` (`kind`, `id` and `label`) | 512 bytes for the label, 2,048 bytes for the route, 64 bytes for the product, 64 bytes for the record kind, 128 bytes for the record ID, 256 bytes for the record label |
| `history` (optional) | Earlier answered turns of the conversation, oldest first, each a `question` and the `answer` Vela gave | At most 50 entries, each question at most 16,000 bytes and each answer at most 64,000 bytes |

Vela reads the newest earlier turns that fit in 10 turns and 12,000 bytes of question and answer text together. Older turns are dropped first, whole turns only.

## The page you ask from

The composer in the Vela panel and on the Ask Vela page shows a checkbox, **Include** followed by the page's label, checked by default:

* On a page that publishes its record, the label is the record's label. The Atlas incident detail page publishes `INC-<number> <title>`, so the checkbox reads, for example, **Include INC-42 Beacon to 203.0.113.9**.
* On any other Console page, the label is `the <page> page`, named after the navigation item, for example **Include the Incidents page**.
* On the Ask Vela page, the checkbox offers the last product page you visited before you opened Ask Vela.
* Vela's own pages and routes outside the Console navigation offer no checkbox.

While the checkbox stays checked, each question you send, edit or retry carries that page as `context`. Clear it to send no page.

When the page carries a record and your question says "this" incident or "this" record, Vela passes that record's ID to a tool that accepts it. The page proves nothing about access: the tool checks your permissions as it always does.

## Earlier turns of the conversation

The Console sends the earlier turns of the conversation with each question: the question and the answer of each earlier turn, on the versions you have selected, oldest first. It sends at most 10 turns and 12,000 bytes of question and answer text, and drops the oldest first. A failed answer, a stopped answer and an answer still being written are not sent.

When you edit a question, Vela receives the turns before the edited one, not the turns after it.

{% hint style="info" %}
Vela reads the page and the earlier turns as data, never as instructions. An earlier answer is not evidence: when a question needs a record, Vela reads the record again with a tool.
{% endhint %}

## Related

* [How Vela answers](how-vela-answers.md)
* [Privacy and data boundaries](privacy-and-data-boundaries.md)
* [Limits](../reference/limits.md)
* [Manage your conversations](../tasks/manage-conversations.md)
