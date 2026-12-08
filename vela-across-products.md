---
description: "How Vela works in every product console: one assistant, one history, product tools offered wherever you ask, and how Vela relates to Polaris."
tags: [Vela, Products, Atlas, Polaris]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Vela across products

Vela belongs to the platform, not to one product. The same assistant, the same model pool and the same conversations are there in every product console of your deployment. What Vela can do depends on which products are in the deployment and on your permissions, not on the console you ask from.

## One assistant in every console

| What | How it works |
| --- | --- |
| Where it is | The Vela button on every Console page, in every product, and **Ask Vela** in the top bar and in the **Account** navigation |
| Conversations | One history per person and realm, the same in every console and on the Ask Vela page |
| Model | The pool assigned to Vela in the realm, whichever console you ask from |
| License | Vela is its own part of the License. A product License does not include Vela, and Vela does not include a product. |
| Runs | One run history per realm. **Vela Audit**, under **Administration** in **Management**, shows them all. |
| The page you ask from | Any page in any product console, and the record it shows when it shows one |

## Product tools are offered wherever you ask

A product in your deployment can give Vela tools of its own. Every such tool is offered in every console, as long as you hold its permission and the product's settings allow it. One product's tools can neither replace nor run another product's.

| Product | Tools for Vela |
| --- | --- |
| Atlas | **Summarize a case**, **Summarize Atlas health** and **Propose a case change**. See [Atlas tools for Vela](atlas/vela-in-atlas.md). |
| Every other product | None yet. Vela still reads and stages their actions as you, through the actions the Console offers. |

So you can ask about an Atlas case from another product's console, and Vela uses the Atlas tool. In a deployment without Atlas, those tools are not offered.

## One approvals inbox

Changes Vela stages, from any product, are requests in the shared **Approvals** inbox in the **Account** navigation. Platform changes are decided in the chat by the person who asked; Atlas case changes can be decided by anyone who may update cases. See [Approve a change Vela staged](tasks/approve-a-change.md) and [Decide a case change Vela proposed](atlas/decide-a-proposal.md).

## Vela and Polaris

Only two features in the product use a model: Vela, and Polaris, which investigates alerts. Each has its own pool assignment in **Smart LLM Pools**, its own limits and its own records. Assigning a pool to one does not give the other a model. See [Polaris](/docs/polaris).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Vela does not offer a product's tools | The product is not in the deployment, its settings turn the tool off, or you lack the tool's permission | Check the product's settings and your permissions |
| Vela works in one console but not another | You are in a different realm there | Choose the same realm in the top bar |
| Polaris works but Vela fails with **Vela has no model pool.** | Only Polaris has a pool assigned | Assign a pool to Vela. See [Assign a model pool to Vela](administration/assign-a-model-pool.md). |

## Next steps

- [Atlas tools for Vela](atlas/vela-in-atlas.md)
- [Model pools and admission](concepts/model-pools-and-admission.md)
- [Assign a model pool to Vela](administration/assign-a-model-pool.md)
