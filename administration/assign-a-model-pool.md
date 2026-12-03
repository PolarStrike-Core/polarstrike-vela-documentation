---
description: "Assign a published Smart LLM Pool and chat role to Vela in your realm, and build the pool first if the realm has none."
tags: [Vela, Administration, Smart LLM Pools]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Assign a model pool to Vela

Vela uses the Smart LLM Pool assigned to the **Vela** consumer in each realm. Until a realm has an assignment, every question there fails with `LLM_POOL_NOT_ASSIGNED`. This page assigns a pool and, if the realm has no published pool yet, builds one.

## Before you begin

* You hold `llm:manage` in the realm. Viewing **Smart LLM Pools** needs `llm:read`. See [Permissions](../reference/permissions.md).
* You have a model provider the Control Plane can reach, and its credentials. See [Model pools and admission](../concepts/model-pools-and-admission.md).
* You know your residency rules for where questions and records may be sent. See [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md).

## Build a pool if the realm has none

Skip this section if **Smart Pools** already lists an enabled pool with a published version.

1. Open **Smart LLM Pools** in **Infrastructure**.
2. On **Provider Hosts**, select **Add Provider Host**. Choose the **Provider integration**, enter a **Host name**, fill in the provider's settings, and select **Create host**. Select **Test connection**, and **Discover models** when the provider offers it.
3. On **Model Endpoints**, check the discovered models, or select **Add model endpoint** and enter the **Provider model or deployment ID**. For each model, select **Evaluate**, then **Evaluate capabilities**. Only enabled, evaluated models can join a pool.
4. On **Smart Pools**, select **New Smart Pool**. Enter a **Name** and select **Create draft**.
5. Under the members, choose an **Evaluated model endpoint**, set **Role** to `conversation`, set **Priority** and **Weight**, and select **Add member**. Add a second member if you want failover.
6. Select **Validate**, then **Publish revision**.

{% hint style="info" %}
Vela takes any chat role, but its default is `conversation`. The embedding role serves embeddings only and cannot be assigned to Vela.
{% endhint %}

## Assign the pool

The same Vela assignment is also available under Management **Configuration → Vela → Model pool** when the platform license includes Vela. It applies to the current tenant, uses the same `llm:read` and `llm:manage` permissions, and changes the same assignment. **Smart LLM Pools** opens the shared workspace for provider hosts, model endpoints and pool publication.

1. Select the **Assignments** tab. The table lists every consumer of the realm's pools with **Consumer**, **Status**, **Pool** and **Role**.
2. Select the **Vela** row, described as **The platform conversation assistant.** The **Vela pool assignment** sheet opens.
3. In **Published pool**, choose the pool. The list shows each enabled, published pool as its name and published version, for example `<pool name> | v<version>`.
4. In **Published role**, choose the role. It starts on `conversation` when the published version has that role, and offers chat roles only.
5. Select **Save assignment**.

The Console shows **Vela pool assignment saved**. The row's **Status** reads **Assigned**, with the pool and role in **Pool** and **Role**. The next question in the realm uses the pool.

Without `llm:manage`, the table shows the same columns, but a row opens nothing.

<figure><picture><source srcset="../.gitbook/assets/vela-assignments-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-assignments.png" alt="The Assignments tab of Smart LLM Pools with the Consumer, Status, Pool and Role columns, showing the Vela row and the Query and alert assistants row"></picture><figcaption><p>Each consumer has its own assignment. Vela's row sets the pool for Vela only.</p></figcaption></figure>

{% hint style="success" %}
Ask Vela a question and open **Run history**. The run's **Model** column shows the model the provider reported.
{% endhint %}

## Change or remove the assignment

* To change it, select the **Vela** row, choose another pool or role, and select **Save assignment**.
* To remove it, select the **Vela** row, choose **Not assigned** in **Published pool**, and select **Remove assignment**. The Console shows **Vela pool assignment removed**, and questions then fail with `LLM_POOL_NOT_ASSIGNED`.

An assignment uses the pool's published version. Draft changes to the pool reach Vela only after you publish them. Before you archive a pool, reassign or remove the consumers that use it.

| Status | Meaning |
| --- | --- |
| **Assigned** | Uses the assigned pool's published version in this role |
| **Not assigned** | No pool is assigned, so the consumer has no model to use |
| **Pool unavailable** | The assigned pool is disabled, archived or has no published version. Assign another published pool or remove the assignment. |
| **Not composed** | The consumer is no longer part of this deployment. Its assignment can only be removed. |

## If the assignment is refused

A refusal from the Control Plane shows its code and message in the sheet, above its buttons.

| Message | Cause | Fix |
| --- | --- | --- |
| **Publish an enabled pool with at least one evaluated model before assigning an assistant.** | No pool is enabled and published | Build and publish a pool as above, then select **View pools** |
| `CONFLICT` with **Assign an enabled pool with a published version.** | The pool was disabled, archived or unpublished meanwhile | Choose another published pool |
| `VALIDATION_FAILED` with **The published pool has no member for this role.** | The role has no member in the published version | Add a member in that role and publish a new revision |
| `VALIDATION_FAILED` with **The embedding role serves embeddings only: assign this consumer a chat role.** | The embedding role was sent for Vela | Choose a chat role |
| **This published version has no chat roles. Add model members and publish a new version in the pool's settings.** | The chosen pool's published version has no chat role | Add a chat member to the pool and publish |

## Every change is audited

Every change to a provider host, a model endpoint, a pool or an assignment is recorded on Core's audit trail as the signed-in person who made it. The record is written in the same transaction as the change: if the audit trail refuses the record, the change is rolled back and the request fails, so no change exists without its record.

| Change | Audit action | Target type |
| --- | --- | --- |
| Create, edit, enable or disable, or archive a provider host | `llm_host.create`, `llm_host.update`, `llm_host.set_enabled`, `llm_host.archive` | `llm_host` |
| Discover a host's models | `llm_model.discover` | `llm_host` |
| Add, edit, enable or disable, or evaluate a model endpoint | `llm_model.create`, `llm_model.update`, `llm_model.set_enabled`, `llm_model.evaluate` | `llm_model_endpoint` |
| Create, edit, copy, publish or archive a pool | `llm_pool.create`, `llm_pool.update`, `llm_pool.clone`, `llm_pool.publish`, `llm_pool.archive` | `llm_pool` |
| Add, change or remove a pool member | `llm_pool.member.add`, `llm_pool.member.update`, `llm_pool.member.remove` | `llm_pool` |
| Assign a pool to Vela or remove the assignment | `llm_consumer.assign`, `llm_consumer.unassign` | `llm_consumer_assignment` |

A host record keeps the host's name, provider, class, status, enabled state, revision, and the names of its configuration fields and secret references, never their values. A model endpoint record keeps the host, the provider model ID, the display name, the status, the enabled state, the context window and, after an evaluation, whether it is eligible. A discovery record keeps the provider model IDs it stored. A pool record keeps the pool's name, status, version, published version, enabled state and a hash of its policy, never the policy body. A member addition or change keeps the member, the pool version, the model endpoint, the role, the priority and the weight. An assignment record keeps the consumer, the pool and the role; a removal keeps the consumer.

## Related

* [Model pools and admission](../concepts/model-pools-and-admission.md)
* [Give people access to Vela](give-access.md)
* [Troubleshoot Vela](../troubleshooting.md)
* [Platform documentation](/docs/platform)
