---
description: "Give Vela a model in a realm: check the pool assigned to Vela in Tenant settings, then assign, change or remove it."
tags: [Vela, Smart LLM Pools, Administration]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Assign a model pool to Vela

Vela answers with a model from the Smart LLM Pool assigned to it in each realm. Until a realm has an assignment, every question there fails with **Vela has no model pool.** You assign the pool in **Vela models** in **Tenant settings**, or on the **Assignments** tab of **Smart LLM Pools**: both change the same assignment.

## Before you begin

* You hold `llm:manage` in the realm. Seeing the assignment needs `llm:read`.
* The realm has an enabled pool with a published version and at least one evaluated model. If it has none, build one first in **Smart LLM Pools**. See [Smart LLM Pools](/docs/platform/infrastructure/smart-llm-pools.md). [Preferred models](../reference/preferred-models.md) lists the models Vela works best with.
* The pool's model hosts meet your rules on where questions and records may go. See [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md).

## Check Vela's pool

<figure><picture><source srcset="../.gitbook/assets/vela-models-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-models.webp" alt="Vela models in Tenant settings with the pool assignment table showing Vela, its status, the pool and the role"></picture><figcaption><p>Vela models</p></figcaption></figure>

Open **Settings** in **Management**, then **Configuration**. In a tenant, the page is **Tenant settings**.

1. **Vela models** in the section list goes to Vela's assignment. It shows when the License includes Vela.
2. **Vela** is the row of Vela's assignment. It shows its **Status**, the **Pool** with its published version, and the **Role** Vela uses in it. Select the row to change it.
3. **Smart LLM Pools** opens the pools themselves, where you build, test and publish them.

| Status | Meaning |
| --- | --- |
| **Assigned** | Vela uses the assigned pool's published version in this role |
| **Not assigned** | No pool is assigned, so Vela has no model in this realm |
| **Pool unavailable** | The assigned pool is disabled, archived or has no published version. Assign another pool or remove the assignment. |
| **Not composed** | Vela is no longer part of this deployment. Its assignment can only be removed. |

Point at a status to read the same. When the realm has no pool it can assign, the section says **Publish an enabled pool with at least one evaluated model before assigning it to Vela or Polaris.** with a **View pools** button.

## Assign or change the pool

<figure><picture><source srcset="../.gitbook/assets/vela-pool-assignment-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-pool-assignment.webp" alt="The Vela pool assignment sheet with the published pool, the published role and Save assignment"></picture><figcaption><p>Vela pool assignment</p></figcaption></figure>

Select the **Vela** row. The **Vela pool assignment** sheet opens.

1. **Published pool** lists each enabled, published pool by its name and published version.
2. **Published role** lists the chat roles in that version. It starts on Vela's usual role when the pool has it. A role that only serves embeddings is never offered.
3. **Save assignment** saves it. It is unavailable until you change something.

The Console shows **Vela pool assignment saved**, the row reads **Assigned**, and the next question in the realm uses the pool. A draft change to a pool reaches Vela only after the pool is published again.

Without `llm:manage`, the table shows the same columns, but a row opens nothing.

## Remove the assignment

1. Select the **Vela** row.
2. In **Published pool**, choose **Not assigned**. The button becomes **Remove assignment**.
3. Select **Remove assignment**.

The Console shows **Vela pool assignment removed**. From then on, questions in the realm fail until a pool is assigned again. Before you archive a pool, assign Vela another one.

## Check that it works

Ask Vela a question, then open **Run history** on the Ask Vela page. The run's **Model** shows the model that answered. See [Review your Vela runs](../tasks/review-your-runs.md).

## Who can do what

| To | You need |
| --- | --- |
| See Vela's assignment | `llm:read` (**Smart LLM pools: read**) |
| Assign, change or remove it | `llm:manage` (**Smart LLM pools: manage**) |

Every change to an assignment is recorded in the audit trail as the person who made it.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Reading model-pool assignments requires llm:read in the current tenant.** | You do not hold `llm:read` | Ask for a role that holds it. See [Give people access to Vela](give-access.md). |
| No **Vela models** section | The License does not include Vela | Check the License in **Licensing** |
| **Publish an enabled pool with at least one evaluated model before assigning it to Vela or Polaris.** | No pool in the realm is enabled and published | Build and publish a pool in **Smart LLM Pools** |
| **This published version has no chat roles. Add model members and publish a new version in the pool's settings.** | The chosen pool has no chat model | Add a chat model to the pool and publish it |
| **The assigned pool is no longer available. Select another published pool or remove this assignment.** | The pool was disabled, archived or unpublished | Choose another pool, or remove the assignment |
| **Save assignment** is unavailable with **Requires llm:manage.** | You may read the assignment but not change it | Ask someone who holds `llm:manage` |
| Questions fail with **Vela's assigned pool has no model it can use right now.** | Every model in the assigned role is down or does not meet the role's requirements | Check provider health and the pool's members in **Smart LLM Pools** |

## Next steps

- [Model pools and admission](../concepts/model-pools-and-admission.md)
- [Give people access to Vela](give-access.md)
- [Change Vela limits](change-ask-limits.md)
