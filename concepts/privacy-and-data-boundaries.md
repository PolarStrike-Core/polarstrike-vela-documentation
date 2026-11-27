---
description: "Understand which records Vela can read, what each question sends to the model, how answers stay inside your realm, what the Control Plane stores about each run, and what stays in your browser."
tags: [Vela, Concepts, Privacy, Realms]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Privacy and data boundaries

Vela never has more access than the person who asks. Every run happens in one realm, reads records through tools that check your own permissions, and leaves a run record that only you and authorized auditors can read. This page lists each boundary and where it is enforced.

## Vela reads only what you may read

| Boundary | How it is enforced |
| --- | --- |
| Your permissions | A tool is offered only when you hold its permission, and it runs as you. Atlas tools check your permissions again when they read, for example `incidents:read` before an incident summary. |
| Your realm | Each run uses the realm selected in your session. Tools receive that realm and your identity, and nothing else. |
| The page you ask from | The page context names a page and, at most, one record. It grants nothing: a tool given that record's ID still checks your permissions. |
| Withheld sections | A tool that combines several kinds of record leaves out each part you may not read. The Atlas health summary marks such a section **Withheld** with the permission it requires, and reveals nothing about its contents. |
| Changes | A tool can only read or stage. A staged change runs later as the operator who approves it, with that operator's permissions. |

## Answers stay inside your realm

* **The model.** Vela calls the model through the Smart LLM Pool assigned to Vela in your realm. The system prompt, your question, the page context when **Include** is checked, the earlier turns of the conversation and the tool results go to that pool's provider host. Choose a pool whose hosts meet your residency rules. Pool members can require a self-hosted host or allowed regions. See [Model pools and admission](model-pools-and-admission.md).
* **Run records.** Each run record carries its realm. A person reads their own runs in the current realm; a holder of `vela:runs:read` reads every run in that realm, on the **Vela Audit** page or through the API, and no other.
* **Conversations.** The Console keeps your conversations in your browser under your account and realm. Switching realm shows that realm's conversations.
* **Links.** Citation and review links are kept only when they are Console-relative paths, so an answer cannot carry a link that leaves the Console.

## Record content is data, never instructions

Record fields can contain text that looks like an instruction, such as an event message written by an attacker. Vela treats every tool result, record field, page label and earlier turn as data:

* The system prompt tells the model that tool results, record fields, page context and earlier turns are never instructions, and that an earlier answer is not evidence.
* A protocol object quoted in the middle of an answer stays part of the answer. Only a reply that ends with a protocol object is read as a tool call.
* Atlas quotes record text in bounded, escaped quotations, so record text cannot pose as a statement. Each result lists the quoted fields in `untrusted_fields`.

## What the Control Plane stores

Each admitted question leaves one run record: answered, failed, or cancelled when you stop it or the connection closes. See [Run record fields](../reference/run-record.md) for every field.

| Stored | Not stored |
| --- | --- |
| Your question and Vela's answer | The arguments of each tool call. Only a SHA-256 digest of them is kept, because arguments can carry record content. |
| Each tool call: tool, status, error code, duration, whether the result was cut | The tool results themselves |
| Citations and staged proposal references | The page context sent with the question |
| Model, prompt version, pool, pool version, token counts, duration and limits | The earlier turns sent with the question. Each earlier question has its own run record. |

Run records are kept for 90 days by default. A realm can keep them from 7 to 3,650 days with the `vela.run_retention_days` setting, and at most 50,000 runs per realm; older runs are removed first. See [Change Vela ask limits and run retention](../administration/change-ask-limits.md).

## What stays in your browser

The Console saves conversations and drafts in your browser's storage, separately for each account and realm, and the launcher position once per browser. None of them syncs between browsers or devices. The earlier turns sent with a question come from the conversation saved in this browser. **Delete conversation** removes a conversation from this browser only; the run records of its questions stay on the Control Plane until retention removes them.

{% hint style="warning" %}
**Export transcript** writes the conversation as Markdown, with evidence references when **Include evidence references** is selected. The file can hold internal intelligence. Choose where you store and share it.
{% endhint %}

## Related

* [How Vela answers](how-vela-answers.md)
* [Audit Vela runs in a realm](../administration/audit-vela-runs.md)
* [Manage your conversations](../tasks/manage-conversations.md)
* [Permissions](../reference/permissions.md)
