---
description: "Look up every permission that gates Vela, its model pool, its run history and its Atlas tools, and what each one allows."
tags: [Vela, Reference, Permissions]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Permissions

Vela's permissions are realm permissions: a grant in one realm does nothing in another. Vela never adds authority of its own. Every tool runs as the person who asked, so the permissions that gate the records also gate what Vela can read.

## Vela and model pool permissions

| Permission | Label | Risk | Allows |
| --- | --- | --- | --- |
| `vela:use` | Vela: use | Medium | Ask Vela (`POST /api/v1/vela/ask`). Enables the Vela launcher and the top-bar **Ask Vela** button, and shows **Ask Vela** in the **Account** navigation group and the **Open Vela** button on **Smart LLM Pools**. Also offers `atlas.platform_health_summary`. |
| `vela:runs:read` | Vela: read run history | Medium | Read every Vela run in the realm: questions, answers, tool calls, citations and usage. Shows the **Vela Audit** page in Management (`/api/v1/vela/audit/runs`). |
| `llm:read` | Smart LLM pools: read | Low | View provider hosts, model endpoints, pools and consumer assignments. Shows **Smart LLM Pools** and the **Manage model assignment** button on the Ask Vela page. |
| `llm:manage` | Smart LLM pools: manage | High | Configure and publish pools and assign them to consumers, including Vela |

Reading your own runs (`/api/v1/vela/runs`) needs only a signed-in session with a selected realm.

In a licensed deployment, a person without `vela:use` sees the launcher and the top-bar **Ask Vela** button disabled, with the tooltip **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.** When the license does not include Vela, both are hidden for everyone.

## Atlas permissions that Vela uses

| Permission | What it gates in Vela |
| --- | --- |
| `cases:read` | `atlas.incident_summary` (the case summary) and `atlas.propose_incident_change` (the case change proposal) are offered. Seeing Vela's case proposals in the **Approvals** inbox. |
| `cases:update` | Approving a Vela case proposal, and rejecting someone else's |
| `cases:comment` | Applying an approved note proposal, checked for the approver by the case note command |
| `alerts:read` | Alert titles, severities and Detection Rules in a case summary. Without it, linked alerts are described by ID and link time only. |
| `collector_sources:read` | The **Sources** section of the Atlas health summary |
| `indexers:read` | The **Indexers** section of the Atlas health summary |
| `detection_rules:read` | The **Detection coverage** section of the Atlas health summary |

## Identity permission that Vela Audit uses

| Permission | What it gates in Vela |
| --- | --- |
| `users:read` | Names in the **Asked by** column and the people listed in the **Asked by** filter on **Vela Audit**. Without it, the column shows user IDs and the filter is disabled with **Listing people requires users:read. Open a run to show only its person's runs.** |

## Settings permissions

| Permission | What it gates |
| --- | --- |
| `settings:read` | Opening **Scoped Settings** and reading the Vela settings, in the Console or through `/api/v1/settings/scoped`. Shows **Change Vela limits** on **Vela Audit**. |
| `settings:update` | Writing `vela.asks_per_person_per_minute`, `vela.asks_per_realm_per_minute`, `vela.asks_in_flight_per_person` and `vela.run_retention_days`: **Set scoped value** and **Reset to inherited value** on **Scoped Settings** |
| `settings:cross_realm` | Writing another realm's value from the platform scope |
| `settings:edit` | Starting and saving a draft of the Atlas **AI assistance** policy, and submitting it |
| `settings:preview` | Simulating an Atlas **AI assistance** draft |
| `settings:publish` | Approving and publishing an Atlas **AI assistance** version. The approver must not be the author. |

## Built-in roles

| Role | Vela permissions |
| --- | --- |
| `super_admin` | `vela:use`, `vela:runs:read`, `llm:read`, `llm:manage` |
| `realm_owner` | `vela:use`, `vela:runs:read`, `llm:read`, `llm:manage` |
| `product_admin` (System Administrator) | `vela:use`, `llm:read`, `llm:manage` |
| `security_admin` | `vela:use`, `llm:read` |
| `security_analyst` | `vela:use` |
| `node_operator` | `llm:read` |
| `auditor` | `vela:runs:read`, `llm:read` |

## Related

* [Give people access to Vela](../administration/give-access.md)
* [Atlas tools for Vela](../atlas/vela-in-atlas.md)
* [Error codes](error-codes.md)
