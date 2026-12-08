---
description: "Choose which people may ask Vela, manage its model pool, change its limits and audit its runs, and grant those permissions through roles."
tags: [Vela, Permissions, Roles, Administration]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Give people access to Vela

Access to Vela comes from permissions in a realm, granted through roles. Asking Vela is separate from managing its model, changing its limits and reading other people's runs, so you can give each to different people.

## Find the Vela permissions

<figure><picture><source srcset="../.gitbook/assets/vela-permissions-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-permissions.webp" alt="The Permissions list searched for vela, with vela:runs:read and vela:use"></picture><figcaption><p>The Vela permissions</p></figcaption></figure>

Open **Permissions** under **Identity & Access** in **Management**.

1. **Search permissions**: enter `vela` to list the Vela permissions. Each row shows the permission's **Domain**, its **Risk** and how many routes it governs.
2. **vela:runs:read** (**Vela: read run history**) lets a person read every Vela run in the realm.
3. **vela:use** (**Vela: use**) lets a person ask Vela.

The model pool permissions, **llm:read** and **llm:manage**, are listed under the `llm` domain.

## Choose the permissions

| Person | Grant | Lets them |
| --- | --- | --- |
| Someone who asks Vela | `vela:use` (**Vela: use**) | Open Vela from the Vela button and **Ask Vela**, keep conversations, and decide the changes Vela stages for them |
| An administrator of Vela's model | `llm:read` (**Smart LLM pools: read**) and `llm:manage` (**Smart LLM pools: manage**) | See and change the pool Vela uses. See [Assign a model pool to Vela](assign-a-model-pool.md). |
| An administrator of Vela's limits | `settings:read` (**Settings Read**) and `settings:update` (**Settings Update**) | Change **Vela limits**. See [Change Vela limits](change-ask-limits.md). |
| An auditor of Vela | `vela:runs:read` (**Vela: read run history**), and `users:read` (**Users Read**) to see names | Read every run in the realm on **Vela Audit**. See [Audit Vela runs](audit-vela-runs.md). |

Everyone can read their own runs without any of these.

`vela:use` lets a person ask, and nothing more. What Vela can read or stage for them depends on their other permissions, for example `cases:read` (**Cases Read**) for an Atlas case summary. See [Atlas tools for Vela](../atlas/vela-in-atlas.md).

## Built-in roles

| Role | Vela: use | Smart LLM pools: read | Smart LLM pools: manage | Vela: read run history |
| --- | --- | --- | --- | --- |
| **Super Admin** | Yes | Yes | Yes | Yes |
| **Realm Owner** | Yes | Yes | Yes | Yes |
| **System Administrator** | Yes | Yes | Yes | No |
| **Security Administrator** | Yes | Yes | No | No |
| **Security Analyst** | Yes | No | No | No |
| **Node Operator** | No | Yes | No | No |
| **Auditor** | No | Yes | No | Yes |

## Grant access

1. Choose a built-in role from the table, or make a role of your own that holds the permissions you chose. See [Create a role](/docs/platform/identity/create-a-role.md).
2. Give the person the role in the realm where they work. See [Assign a role](/docs/platform/identity/assign-a-role.md).
3. Ask the person to sign in again, so their session carries the new permissions.

{% hint style="warning" %}
`vela:runs:read` shows every person's questions and Vela's answers in the realm, including record content quoted in the answers. Grant it only to people who audit Vela.
{% endhint %}

## Who can do what

| To | You need |
| --- | --- |
| See the permissions | **Permissions** under **Identity & Access** |
| Change roles and who holds them | The permissions to manage roles and users. See [Assign a role](/docs/platform/identity/assign-a-role.md). |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| The person's Vela button is dimmed with **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.** | They do not hold `vela:use` in this realm | Give them a role that holds it, then ask them to sign in again |
| No Vela button and no **Ask Vela** for anyone | The License does not include Vela | Check the License in **Licensing** |
| **Vela Audit** shows **Another user** in **Asked by**, and the **Asked by** filter is unavailable | The auditor does not hold `users:read` (**Users Read**) | Add it to their role, or open a run and select **Show only this person's runs** |
| A person can ask, but Vela says it cannot read a record | They lack the permission for that record | Grant the record's own permission, for example `cases:read` |

## Next steps

- [Assign a model pool to Vela](assign-a-model-pool.md)
- [Audit Vela runs](audit-vela-runs.md)
- [Permissions](../reference/permissions.md)
