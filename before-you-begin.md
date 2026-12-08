---
description: "Check the License, the model pool, the permission and the realm that Vela needs before you ask your first question."
tags: [Vela, Prerequisites, Licensing, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Before you begin

Vela answers only when four things are in place: your License includes Vela, your realm gives Vela a model pool, you may use Vela, and you work in a realm. This page lists each one, how to check it and where to fix it.

| You need | How to check | If it is missing |
| --- | --- | --- |
| A License that includes Vela | **Ask Vela** shows in the top bar and the floating Vela button shows on every page | Your administrator applies a License that includes Vela on **Licensing** |
| A model pool for Vela | Ask a question: it is answered | [Assign a model pool to Vela](administration/assign-a-model-pool.md) |
| The `vela:use` permission | **Ask Vela** and the floating Vela button can be selected | [Give people access to Vela](administration/give-access.md) |
| A realm | The realm selector in the top bar names a realm | Choose a realm in the realm selector |

## A License that includes Vela

Vela is part of your deployment's License. When the License does not include it, the Console hides the floating Vela button and the **Ask Vela** button in the top bar for everyone, and the Vela sections of the settings are not shown.

Your earlier runs stay readable after a License changes: reading run history does not depend on the License.

## A model pool for Vela

Vela has no model of its own. It uses the Smart LLM Pool that your realm assigns to Vela, so the models in that pool decide how well Vela answers. Without a pool, every question ends with **Vela has no model pool. Assign a published pool in Infrastructure, Smart LLM Pools, Assignments.**

See [Assign a model pool to Vela](administration/assign-a-model-pool.md) and [Preferred models](reference/preferred-models.md).

## Permission to use Vela

You need `vela:use` (**Vela: use**) in the realm you work in. Without it, the floating Vela button and the **Ask Vela** button are disabled, and pointing at them shows **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.**

`vela:use` lets you ask. What Vela can read for you depends on your other permissions, because Vela reads every record as you. For example, a case summary needs `cases:read`.

## A realm

Vela answers inside one realm: the one selected in the top bar. Your conversations, your runs and the records Vela reads all belong to that realm. Switch realms and you see that realm's conversations.

## Who can do what

| To | You need |
| --- | --- |
| Ask Vela and keep conversations | `vela:use` |
| Read your own runs | Nothing more: everyone reads their own runs |
| Read every run in the realm on **Vela Audit** | `vela:runs:read` |
| See the model Vela uses | `llm:read` |
| Change the model pool Vela uses | `llm:manage` |
| Change Vela limits | `settings:update` |

See [Permissions](reference/permissions.md) for the full list, including the Atlas permissions Vela uses.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| No **Ask Vela** button and no floating Vela button | The License does not include Vela | Ask your administrator to check **Licensing** |
| **Ask Vela** is disabled | You do not hold `vela:use` in this realm | Ask an administrator for a role that holds it |
| **Vela has no model pool. Assign a published pool in Infrastructure, Smart LLM Pools, Assignments.** | No pool is assigned to Vela in this realm | [Assign a model pool to Vela](administration/assign-a-model-pool.md) |
| **Vela is not included in this deployment's License.** | The License changed after the page loaded | Reload the page, then ask your administrator to check **Licensing** |

## Next steps

- [Quickstart](quickstart.md)
- [Open Vela](tasks/open-vela.md)
- [Assign a model pool to Vela](administration/assign-a-model-pool.md)
- [Give people access to Vela](administration/give-access.md)
