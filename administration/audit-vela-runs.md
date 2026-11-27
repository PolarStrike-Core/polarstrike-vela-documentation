---
description: "Read every Vela run in a realm, one person's runs, or one run in full, on the Vela Audit page or through the Vela audit API, and find the related audit records."
tags: [Vela, Administration, Audit, API]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Audit Vela runs in a realm

Every admitted Vela question leaves a run record in its realm: the question, the answer or the error, each tool call, the citations, the staged proposals, the model and the cost. A holder of `vela:runs:read` reads every run in the realm on the Management **Vela Audit** page or through the Vela audit API. Each person also sees their own runs in **Run history** on the Ask Vela page.

## Before you begin

* You hold `vela:runs:read` (**Vela: read run history**) in the realm. The `auditor`, `realm_owner` and `super_admin` roles hold it. See [Give people access to Vela](give-access.md).
* To see names in **Asked by** and to filter by person, you also hold `users:read`. See [Permissions](../reference/permissions.md#identity-permission-that-vela-audit-uses).
* For the API, you can send authenticated requests to the Control Plane. See [API endpoints](../reference/api-endpoints.md).
* You know what a run record holds. See [Run record fields](../reference/run-record.md).

Reading runs is not gated by the license, so runs stay auditable after a license lapses.

## List the runs

{% tabs %}
{% tab title="Console" %}
1. In Management, open **Vela Audit** in the **Administration** navigation group. The page lists every question asked of Vela in this realm, newest first.
2. Narrow the list:
   * Type in **Search questions** to list runs whose question contains the text, ignoring case, up to 200 characters.
   * Choose a person in the **Asked by** filter to list only their runs.
   * Choose **Newest first** or **Oldest first** in the order selector.
3. Choose 25, 50 or 100 in **Rows per page**, and move with **First page**, **Previous page** and **Next page**. The list has no total count: each page comes from the Control Plane in order.

| Column | Shows |
| --- | --- |
| **Asked (newest first)** | When the question was asked. The header reads **Asked (oldest first)** in the other order. |
| **Asked by** | The person's name, or their user ID without `users:read` |
| **Question** | The first 240 characters of the question |
| **Outcome** | **Answered**, **Failed** or **Cancelled**. The tooltip on **Cancelled** reads **The person stopped this question or their connection closed before Vela answered.** |
| **Tool calls** | How many tool calls the run made or had refused |
| **Tokens** | Prompt plus completion tokens across every turn |
| **Model** | The model the provider reported, or **None** |

Without `vela:runs:read`, the page shows **Reading Vela runs requires the vela:runs:read permission in this realm.** Without `users:read`, the **Asked by** filter is disabled with **Listing people requires users:read. Open a run to show only its person's runs.**

<figure><picture><source srcset="../.gitbook/assets/vela-audit-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-audit.png" alt="The Vela Audit page with the Change Vela limits link, the Search questions field, the Asked by filter, the run order selector and the table of runs with Asked, Asked by, Question, Outcome, Tool calls, Tokens and Model columns"></picture><figcaption><p>Every Vela run in the current realm, newest first.</p></figcaption></figure>
{% endtab %}
{% tab title="API" %}
{% code title="Newest runs in your realm" %}
```http
GET /api/v1/vela/audit/runs?limit=50
```
{% endcode %}

| Parameter | Values |
| --- | --- |
| `limit` | 1 to 200. Default 50. |
| `sort` | `asked_desc` (newest first, the default) or `asked_asc` (oldest first) |
| `search` | Text to find in the question, ignoring case. At most 200 characters, no control characters. `%`, `_` and `\` match themselves. |
| `user_id` | One person's runs only |
| `cursor` | The `next_cursor` of the previous page, sent with the same `sort` |

Each item is a run summary: `id`, `user_id`, `status`, `question`, `error_code`, `limit_hit`, `model`, `steps`, `tool_call_count`, `proposal_count`, `prompt_tokens`, `completion_tokens`, `started_at` and `duration_ms`. The page's `next_cursor` is absent on the last page.

{% code title="One person's questions that mention an incident, oldest first" %}
```http
GET /api/v1/vela/audit/runs?user_id=<user id>&sort=asked_asc&search=incident
```
{% endcode %}
{% endtab %}
{% endtabs %}

## Read one run

{% tabs %}
{% tab title="Console" %}
1. Select a row. The **Vela run** sheet opens, with **Asked** and the time of the question under its title.
2. Read the run: the outcome, its error code and the budget that ended it, the duration, **Question**, **Answer**, **Asked by**, **Model**, **Prompt version**, **Steps**, **Tools offered**, **Prompt tokens**, **Completion tokens**, then **Tool calls**, **Citations**, **Staged proposals** and **Limits**.
3. To see everything this person asked, select **Show only this person's runs** in the footer. The list filters to them and the sheet closes. The button is absent when the list already shows only that person. Select **Close** to return to the list as it was.
{% endtab %}
{% tab title="API" %}
{% code title="One run in full" %}
```http
GET /api/v1/vela/audit/runs/<run id>
```
{% endcode %}

The response holds the whole run record, including the answer, every tool call, the citations, the proposals and the limits the run ran under. A run outside your realm reads as not found.
{% endtab %}
{% endtabs %}

A cancelled run keeps what it did before it stopped. See [Run record fields](../reference/run-record.md).

## Change the Vela limits from this page

**Change Vela limits**, in the page header, opens **Scoped Settings** with **Set scoped value** and **Vela asks per person per minute** chosen. The link appears when you hold `settings:read`. See [Change Vela ask limits and run retention](change-ask-limits.md).

## Follow a run into other records

| To see | Look in |
| --- | --- |
| What a staged Atlas proposal became | The audit trail of the incident: `incident.vela_proposal.approved`, `incident.vela_proposal.rejected` or `incident.vela_proposal.withdrawn` |
| Who changed an admission limit or the retention | The settings audit actions `setting.scoped.set` and `setting.scoped.reset` |
| Who changed the pool Vela uses, its assignment, or a provider host or model endpoint behind it | Core's audit trail, recorded as the signed-in person in the same transaction as the change: the `llm_pool.*`, `llm_consumer.*`, `llm_host.*` and `llm_model.*` actions listed in [Assign a model pool to Vela](assign-a-model-pool.md#every-change-is-audited) |
| Which model answered | The run's `model`, `pool_id`, `pool_version` and `model_endpoint_id` |

{% hint style="info" %}
A tool call records a SHA-256 digest of its arguments, not the arguments. Two calls with the same digest sent the same arguments. Compare digests to find repeated calls without exposing record content.
{% endhint %}

## When a request is refused

| Response | Cause |
| --- | --- |
| 400 **The run history cursor belongs to a different sort order. Start again from the first page.** | The cursor was written under the other `sort` |
| 400 **The run history cursor is not valid. Start again from the first page.** | The cursor is malformed |
| 400 **Search the question with at most 200 characters and no control characters** | The `search` text is too long or has control characters |
| 403 | You do not hold `vela:runs:read` |
| 404 | No run with this ID in your realm |

{% hint style="danger" %}
The runs on this page include every person's questions and Vela's answers, with record content quoted in them. Grant `vela:runs:read` only to people who audit Vela.
{% endhint %}

## Related

* [Run record fields](../reference/run-record.md)
* [Review your Vela runs](../tasks/review-your-runs.md)
* [Change Vela ask limits and run retention](change-ask-limits.md)
* [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md)
* [API endpoints](../reference/api-endpoints.md)
