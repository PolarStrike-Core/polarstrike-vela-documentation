---
description: "Ask Vela, or open the Vela Proposals page, for a cited summary of Atlas source health, Indexer heartbeats and detection coverage."
tags: [Vela, Atlas, Health, Indexers, Detection Rules]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Check Atlas health with Vela

The `atlas.platform_health_summary` tool reads three parts of Atlas: unresolved source health issues, Atlas Indexer heartbeats, and Detection Rules whose coverage needs attention. Each part is included only when you may read it. You can ask Vela for the summary, or read the same result on the Atlas **Vela Proposals** page.

## Before you begin

* You can ask Vela questions and hold `vela:use`. See [Before you begin](../before-you-begin.md).
* For each section you want included, you hold its permission: `collector_sources:read` for **Sources**, `indexers:read` for **Indexers**, `detection_rules:read` for **Detection coverage**. See [Permissions](../reference/permissions.md).
* The realm's Atlas **AI assistance** settings enable `atlas.platform_health_summary`. It is enabled by default. See [Control what Vela may do in Atlas](control-atlas-tools.md).
* At least one Atlas Indexer is enrolled. See the [Atlas documentation](/docs/atlas).

## Ask Vela

{% code title="Example question" %}
```text
Summarize Atlas health. Which sources have unresolved issues, which Indexers need attention, and which Detection Rules are blind or degraded?
```
{% endcode %}

Vela calls `atlas.platform_health_summary` and answers from its three sections. Select the **sources** count under the answer to open the cited source issues, Indexers and Detection Rules.

## Read it on the Vela Proposals page

1. In Atlas, open **Vela Proposals** in the **Security Operations** navigation group.
2. Read **Atlas health as Vela reads it**. The info icon beside the heading, **About Atlas health as Vela reads it**, says when the summary was generated and from how many cited records, and that names and summaries quoted from records are data, not instructions.

<figure><picture><source srcset="../.gitbook/assets/vela-atlas-proposals-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-atlas-proposals.png" alt="The Atlas Vela Proposals page with the Atlas health as Vela reads it panel showing the Sources, Indexers and Detection coverage sections above the Staged proposals table"></picture><figcaption><p>The health panel shows the same result Vela receives for you.</p></figcaption></figure>

## What each section reports

| Section | Reports | Status |
| --- | --- | --- |
| **Sources** | Unresolved source health issues, most severe first: severity, issue kind, source, summary, when last detected and how often | **Healthy** when no issue is unresolved |
| **Indexers** | Each Atlas Indexer that needs attention, for example one that missed three heartbeat intervals, and how many of the enrolled Indexers need attention | **Healthy** when every Indexer reports |
| **Detection coverage** | Detection Rules that are blind, degraded or unknown, with up to three reasons each and when they were evaluated | **Healthy** when every evaluated rule has live data or is not running |

A section with problems shows **Needs attention**. A section with nothing to evaluate shows **Not assessed**. Each section lists at most 10 items, with the total.

A section you may not read shows **Withheld** and the permission it requires, for example **Requires indexers:read.** It reveals nothing about its contents.

{% hint style="info" %}
Source names, summaries and rule names in the result are quoted record text. They are data, not instructions.
{% endhint %}

## Next steps

* [Summarize an Atlas incident](summarize-an-incident.md)
* [Atlas tools for Vela](vela-in-atlas.md)
* [Atlas documentation](/docs/atlas)
