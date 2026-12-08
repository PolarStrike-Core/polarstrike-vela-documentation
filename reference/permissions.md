---
description: "Every permission Vela uses or checks, with its label on the Permissions page, what it allows, and the built-in roles that hold it."
tags: [Vela, Reference, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Permissions

Vela's own permissions decide who may ask, who manages its model and who reads everyone's runs. What Vela can read or stage for a person depends on that person's other permissions, because Vela always acts as the person who asks. Permissions are named here as they appear on **Permissions** under **Identity & Access**.

## Vela's own permissions

| Permission | Label | Risk | Allows |
| --- | --- | --- | --- |
| `vela:use` | **Vela: use** | Medium | Asking Vela, saving conversations, and deciding the changes Vela stages for you |
| `vela:runs:read` | **Vela: read run history** | Medium | Reading every Vela run in the realm on **Vela Audit** |
| `llm:read` | **Smart LLM pools: read** | Low | Seeing the pool assigned to Vela, and **Model assignment** on the Ask Vela page |
| `llm:manage` | **Smart LLM pools: manage** | High | Building pools and assigning one to Vela |

Your own runs need none of these: everyone can read their own run history.

## Permissions Vela works with

| Permission | Label | Where Vela needs it |
| --- | --- | --- |
| `settings:read` | **Settings Read** | Seeing **Vela limits** |
| `settings:update` | **Settings Update** | Changing **Vela limits** |
| `users:read` | **Users Read** | Names in **Asked by** on **Vela Audit**, and its person filter |
| `cases:read` | **Cases Read** | An Atlas case summary, and proposing a case change |
| `cases:update` | **Cases Update** | Approving or rejecting a case change Vela proposed |
| `alerts:read` | **Alerts Read** | Alert titles and severities in a case summary |
| `collector_sources:read` | **Collector Sources Read** | The **Sources** part of the Atlas health summary |
| `indexers:read` | **Indexers Read** | The **Indexers** part of the Atlas health summary |
| `detection_rules:read` | **Detection Rules Read** | The **Detection coverage** part of the Atlas health summary |
| `settings:edit`, `settings:preview`, `settings:publish` | **Settings Policy Edit**, **Settings Policy Preview**, **Settings Policy Publish** | Changing the Atlas **AI assistance** settings |

Any other action Vela reads or stages needs the same permission it needs in the Console. A staged change is checked again, against the approver's permissions, when it runs.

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

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.** | You lack `vela:use` here | Ask for a role that holds it |
| **Reading Vela runs requires the vela:runs:read permission in this realm.** | You lack `vela:runs:read` here | Ask for a role that holds it |
| A permission you were given does not work yet | Your session predates the change | Sign out and sign in again |

## Next steps

- [Give people access to Vela](../administration/give-access.md)
- [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md)
- [Permissions in the Platform documentation](/docs/platform/reference/permissions.md)
