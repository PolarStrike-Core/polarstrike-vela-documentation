---
description: "Decide who may ask Vela, who may manage its model pool and limits, and who may audit every run, and grant those permissions through roles."
tags: [Vela, Administration, Permissions, Roles]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Give people access to Vela

Access to Vela comes from realm permissions, granted through roles. Asking is separate from managing the model pool, changing the ask limits and auditing other people's runs, so you can give each to different people.

## Before you begin

* You can edit roles or role assignments in the realm. See the [Platform documentation](/docs/platform).
* The deployment licenses Vela. See [A license that includes Vela](../before-you-begin.md#a-license-that-includes-vela).
* You know the permission names. See [Permissions](../reference/permissions.md).

## Choose the permissions

| Person | Grant | Lets them |
| --- | --- | --- |
| Analyst who asks Vela | `vela:use` (**Vela: use**) | Ask Vela from the launcher and the top-bar **Ask Vela** button, and see **Ask Vela** in the **Account** navigation group |
| Administrator of the model pool | `llm:manage` (**Smart LLM pools: manage**) and `llm:read` (**Smart LLM pools: read**) | Build pools and change Vela's assignment |
| Administrator of the ask limits | `settings:read` and `settings:update` | Change the Vela settings on **Scoped Settings**. See [Change Vela ask limits and run retention](change-ask-limits.md). |
| Auditor of Vela | `vela:runs:read` (**Vela: read run history**), and `users:read` to see names | Read every Vela run in the realm on the **Vela Audit** page or through the API |

Everyone can read their own runs without any of these permissions.

In a licensed deployment, a person without `vela:use` sees the launcher and the top-bar **Ask Vela** button disabled, with the tooltip **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.**

`vela:use` lets a person ask, and nothing more. What Vela can read for them depends on their other permissions, for example `incidents:read` for Atlas incident summaries. See [Atlas tools for Vela](../atlas/vela-in-atlas.md).

## Built-in roles

| Role | `vela:use` | `llm:read` | `llm:manage` | `vela:runs:read` |
| --- | --- | --- | --- | --- |
| `super_admin` | Yes | Yes | Yes | Yes |
| `realm_owner` | Yes | Yes | Yes | Yes |
| `product_admin` (System Administrator) | Yes | Yes | Yes | No |
| `security_admin` | Yes | Yes | No | No |
| `security_analyst` | Yes | No | No | No |
| `node_operator` | No | Yes | No | No |
| `auditor` | No | Yes | No | Yes |

## Grant access

1. Choose a built-in role from the table, or a custom role.
2. For a custom role, open **Roles** under **Identity & Access** in **Management**, open the role, and add the permissions from [Choose the permissions](#choose-the-permissions).
3. Give the person the role in the realm where they work, from **Users** or **Groups** under **Identity & Access**.

{% hint style="danger" %}
`vela:runs:read` shows every person's questions and Vela's answers in the realm, including record content quoted in answers. Grant it only to people who audit Vela.
{% endhint %}

{% hint style="success" %}
Ask the person to sign in again. The launcher and the top-bar **Ask Vela** button are enabled, and **Ask Vela** appears in the **Account** navigation group, once their session carries `vela:use`.
{% endhint %}

## Related

* [Permissions](../reference/permissions.md)
* [Audit Vela runs in a realm](audit-vela-runs.md)
* [Assign a model pool to Vela](assign-a-model-pool.md)
