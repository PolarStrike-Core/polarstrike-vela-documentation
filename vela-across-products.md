---
description: "Understand how Vela behaves in each product console: one assistant, one conversation history, and tools that depend on the products in your deployment."
tags: [Vela, Products, Atlas]
publishedAt: "2026-11-20"
updatedAt: "2026-11-21"
---

# Vela across consoles

Vela is a Core capability, not part of any one product. The same assistant, the same model pool and the same conversation history are available in every product console of your deployment. What Vela can read depends on which products contribute tools and on your permissions, not on the console you ask from.

## One assistant in every console

| Aspect | Behavior |
| --- | --- |
| Where it appears | The Vela launcher floats over every Console page, in every product. **Ask Vela** is in the top bar and in the **Account** navigation group. When the license does not include Vela, the launcher and the top-bar button are hidden. |
| Conversations | One history per account and realm, shared by every console and by the Ask Vela page |
| Model | The Smart LLM Pool assigned to Vela in the realm, whichever console you ask from |
| License | Vela's own `vela` feature. Vela does not inherit a product license, and a product license does not grant Vela. |
| Run records | One run history per realm, whichever console you asked from. Auditors read it on the Management **Vela Audit** page. |
| Page context | The page you ask from, in any product console, with its product key, for example `atlas`, and the record it shows when the page publishes one |

## Tools depend on the products, not the page

Products contribute tools to Vela when they are part of your deployment. Every tool a product contributes is offered in every console, as long as you hold its permission and the product's settings enable it. A tool can only use its own product's namespace, so one product can neither replace nor run another product's tools.

| Product | Tools for Vela |
| --- | --- |
| Atlas | `atlas.incident_summary`, `atlas.platform_health_summary`, `atlas.propose_incident_change`. See [Atlas tools for Vela](atlas/vela-in-atlas.md). |
| Every other product | None today |

So you can ask about an Atlas incident from the Keystone console, and Vela calls the Atlas tool. When no tool is offered at all, for example in a deployment without Atlas, Vela answers from the model alone and says when it would need records.

{% hint style="info" %}
The composer offers the page you are on as **Include** followed by the page's label, for example **Include the Incidents page**. On an Atlas incident page the label is the incident, `INC-<number> <title>`, and Vela can pass its ID to the incident tool. The page grants nothing: every tool still checks your permissions. See [The page you ask from](concepts/what-vela-receives.md#the-page-you-ask-from).
{% endhint %}

## Shared approvals

Changes that Vela stages go to Core's approvals engine. They appear in the product's own review page, such as the Atlas **Vela Proposals** page, and in the shared **Approvals** inbox in the **Account** navigation group. Both decide through the same engine.

## Other assistants on the same pools

The **Assignments** tab of **Smart LLM Pools** lists every consumer of the realm's pools: **Vela**, **Query and alert assistants** for StrikeQL query assistance and alert triage, and any consumer a product registers. Each has its own assignment. Products that pin a pool in their own settings choose from the same pools.

Forecast analysts can also open **Ask Forecast** in the Forecast header. Its answers use the analyst’s Forecast clearance. From the report workspace, an analyst can review cited evidence and record an assessment for a specific report version. See [Ask Forecast a question](/docs/forecast/intelligence/ask-forecast.md).

## Related

* [Atlas tools for Vela](atlas/vela-in-atlas.md)
* [Model pools and admission](concepts/model-pools-and-admission.md)
* [Atlas documentation](/docs/atlas)
* [StrikeQL documentation](/docs/strikeql)
* [Platform documentation](/docs/platform)
