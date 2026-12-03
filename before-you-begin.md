---
description: "Check the license, model pool, permission and realm that Vela needs before you ask your first question."
tags: [Vela, Prerequisites, Licensing, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Before you begin

Vela answers only when your deployment licenses it, your realm has a model pool assigned to it, and you hold the permission to use it. This page lists each requirement, how to confirm it, and the page that sets it up.

## A license that includes Vela

The Control Plane checks the Vela feature, key `vela`, on every question. Vela is licensed separately from the products:

* While the installation's trial runs, Vela is included. It ends with the earliest product trial in the installation.
* After the trial, the applied license must carry the Vela platform add-on.

Without the feature, the Console hides the Vela launcher and the top-bar **Ask Vela** button for everyone, and a question that still reaches the Control Plane fails with `FEATURE_NOT_LICENSED`: the chat shows **Vela is not included in this deployment's license (FEATURE_NOT_LICENSED).** Your earlier runs stay readable: reading run history is not gated by the license.

Licenses and trials are managed in the [Platform documentation](/docs/platform).

## A model pool assigned to Vela

Vela has no model of its own. It uses the Smart LLM Pool that your realm assigns to the **Vela** consumer on the **Assignments** tab of **Smart LLM Pools**. The pool needs a published version with at least one enabled, evaluated model in a chat role such as `conversation`.

Without an assignment, every question fails with `LLM_POOL_NOT_ASSIGNED`. See [Assign a model pool to Vela](administration/assign-a-model-pool.md) and [Model pools and admission](concepts/model-pools-and-admission.md).

## The vela:use permission

You need `vela:use` (**Vela: use**) in the realm you work in. These built-in roles hold it: `super_admin`, `realm_owner`, `product_admin` (System Administrator), `security_admin` and `security_analyst`. The `auditor` role does not.

Without it, in a licensed deployment:

* The Vela launcher and the top-bar **Ask Vela** button are disabled, with the tooltip **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.**
* The **Ask Vela** item in the **Account** navigation group is hidden.
* A question that still reaches the Control Plane fails with `FORBIDDEN`, and the chat shows **FORBIDDEN: You do not have permission to perform this operation. Asking Vela needs the vela:use permission in this realm.**

See [Give people access to Vela](administration/give-access.md) and [Permissions](reference/permissions.md).

## A selected realm

Vela answers inside one realm: the realm selected in the Console's scope selector. A session with no selected realm is refused with `REQUEST_REALM_REQUIRED`. See [Privacy and data boundaries](concepts/privacy-and-data-boundaries.md).

## For Atlas answers

Vela reads Atlas records only through the Atlas tools, and each tool needs its own permission:

| To | You need | Page |
| --- | --- | --- |
| Summarize a case by its ID or its `CASE-` number | `cases:read`, plus `alerts:read` for alert titles and severities | [Summarize an Atlas case](atlas/summarize-a-case.md) |
| Summarize Atlas health | `vela:use`, plus `collector_sources:read`, `indexers:read` or `detection_rules:read` for each section | [Check Atlas health with Vela](atlas/check-atlas-health.md) |
| Stage a case change | `cases:read` | [Ask Vela to propose a case change](atlas/propose-a-case-change.md) |
| Approve a staged change, or reject another person's, in **Approvals** | `cases:update` | [Approve or reject a Vela proposal](atlas/decide-a-proposal.md) |

The realm's Atlas **AI assistance** settings can switch each tool off. See [Control what Vela may do in Atlas](atlas/control-atlas-tools.md).

{% hint style="success" %}
Open **Smart LLM Pools** from **Infrastructure**, select **Assignments**, and look at the **Vela** row. A **Status** of **Assigned**, with a **Pool** and a **Role**, means the model side is ready. Then ask a question as described in the [Quickstart](quickstart.md).
{% endhint %}

## Next steps

* [Ask Vela your first question](quickstart.md)
* [Assign a model pool to Vela](administration/assign-a-model-pool.md)
* [Give people access to Vela](administration/give-access.md)
