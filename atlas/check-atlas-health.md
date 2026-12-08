---
description: "Ask Vela which Atlas sources have unresolved issues, which Indexers need attention and which Detection Rules are blind or degraded."
tags: [Vela, Atlas, Health, Indexers, Detection Rules]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Check Atlas health with Vela

Ask Vela how Atlas is doing and it reads three parts of Atlas with the tool **Summarize Atlas health**: sources with unresolved issues, Indexers that stopped reporting, and Detection Rules whose coverage needs attention. Each part is included only when you may read it.

## Ask Vela

Ask, from any page, for example:

> Summarize Atlas health: sources with open issues, Indexers that need attention and Detection Rules that are blind or degraded.

<figure><picture><source srcset="../.gitbook/assets/vela-health-answer-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-health-answer.webp" alt="An answer summarizing Atlas health with its Sources, Indexers and Detection coverage sections and the three records behind it"></picture><figcaption><p>Atlas health from Vela</p></figcaption></figure>

1. **Sources: needs attention.** The unresolved source issues, most severe first, with the source, what is wrong, when it was last seen and how often.
2. **Indexers: healthy.** Whether every Indexer reports on time, or which ones need attention.
3. **Detection coverage: needs attention.** The Detection Rules that are blind, degraded or unknown, with the reasons.
4. **3 records** opens **Answer details**, where each issue, Indexer and Detection Rule opens in the Console.

Vela writes the answer in its own words, so the headings can differ from one answer to the next. The facts come from the tool.

## What each part reports

| Part | Reports | Reads as healthy when |
| --- | --- | --- |
| **Sources** | Unresolved source health issues, most severe first | No issue is unresolved |
| **Indexers** | Each Indexer that needs attention, for example one that missed three heartbeats, and how many of the enrolled Indexers that is | Every Indexer reports |
| **Detection coverage** | Detection Rules that are blind, degraded or unknown, with up to three reasons each and when they were checked | Every checked rule has live data or is not running |

A part with nothing to check reads **Not assessed**. Each part lists up to 10 items, with the total. A part you may not read reads **Withheld** with the permission it needs, for example **Requires indexers:read.**, and says nothing about what is in it.

## Who can do what

| Part | You need |
| --- | --- |
| Asking at all | `vela:use` (**Vela: use**) |
| **Sources** | `collector_sources:read` (**Collector Sources Read**) |
| **Indexers** | `indexers:read` (**Indexers Read**) |
| **Detection coverage** | `detection_rules:read` (**Detection Rules Read**) |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A part reads **Withheld** | You lack that part's permission | Ask for the permission it names |
| Every part reads **Not assessed** | Atlas has no sources, Indexers or running Detection Rules yet | Set up Atlas first. See [Atlas](/docs/atlas). |
| Vela answers without listing any record | The health tool is turned off in **AI assistance** | Ask an Atlas administrator. See [Control what Vela may do in Atlas](control-atlas-tools.md). |

## Next steps

- [Summarize an Atlas case](summarize-a-case.md)
- [Atlas tools for Vela](vela-in-atlas.md)
- [Read an answer](../tasks/read-an-answer.md)
