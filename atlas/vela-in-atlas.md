---
description: "What Vela can do in Atlas: summarize a case, summarize Atlas health and propose a case change, with the permissions each needs and the settings that control them."
tags: [Vela, Atlas, Cases]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Atlas tools for Vela

Atlas gives Vela three tools of its own. Two read: one summarizes a case, the other summarizes Atlas health. The third proposes a change to a case, which waits for a person to approve it. Atlas has no assistant of its own: Vela is the one assistant, and these tools are how it reads and works on Atlas.

| You want to | Read |
| --- | --- |
| Get a summary of one case and what is still open | [Summarize an Atlas case](summarize-a-case.md) |
| See which sources, Indexers and Detection Rules need attention | [Check Atlas health with Vela](check-atlas-health.md) |
| Have Vela propose a status, priority or note, and decide it | [Decide a case change Vela proposed](decide-a-proposal.md) |
| Choose what Vela may do in Atlas | [Control what Vela may do in Atlas](control-atlas-tools.md) |

## The tools

| Tool | What it does | You need |
| --- | --- | --- |
| **Summarize a case** | Reads one case: its state, owner, response target, linked alerts, open tasks and recent history, and lists the questions the case leaves open. Every statement names the record it comes from. | `cases:read`; `alerts:read` to see alert titles and severities |
| **Summarize Atlas health** | Reads the sources with unresolved issues, the Indexers that need attention and the Detection Rules that are blind or degraded | `vela:use`, plus the permission of each part you want: `collector_sources:read`, `indexers:read`, `detection_rules:read` |
| **Propose a case change** | Stages a new status, a new priority or a note on one case. Nothing changes until a person approves it. | `cases:read` to propose; `cases:update` to approve |

Vela offers a tool only when the realm's Atlas **AI assistance** settings allow it and you hold its permission. All three are allowed by default.

## Name the case

Vela finds a case three ways:

| Way | How |
| --- | --- |
| From the case page | Open the case and open the Vela panel. The page chip names the case, for example **CASE-12 Beacon to 203.0.113.9 from WS-ENG-14**. Ask about "this case". |
| By its number | Write it in the question, for example CASE-12 |
| From an earlier turn | Ask a follow-up in the same conversation |

A case number is looked up only in your realm, after your permission to read cases is checked. A number no case in your realm carries reads as not found.

## Bounds

| Tool | Bound |
| --- | --- |
| **Summarize a case** | Linked alerts up to the **Alerts per case summary** setting, 10 by default, most severe first; up to 10 open tasks, required and overdue first; the 5 newest history entries |
| **Summarize Atlas health** | Up to 10 items in each part, with the total |
| **Propose a case change** | One change per call, with Vela's reason for it |

When a summary leaves records out, it says how many it included, for example that 10 of 14 linked alerts are included, most severe first.

## Record text is data

Case titles, task titles, resolutions, history entries, source names and rule names can contain any text, including text an attacker wrote. Atlas quotes them in marked, bounded quotations and Vela treats them as data, never as instructions. See [Privacy and data boundaries](../concepts/privacy-and-data-boundaries.md).

## Who can do what

| To | You need |
| --- | --- |
| Ask Vela anything | `vela:use` (**Vela: use**) |
| Get a case summary | `cases:read` (**Cases Read**) |
| Get a part of the health summary | That part's permission, for example `indexers:read` (**Indexers Read**) |
| Approve or reject a case change | `cases:update` (**Cases Update**) |
| Change what Vela may do in Atlas | The permissions to draft and publish Atlas settings. See [Control what Vela may do in Atlas](control-atlas-tools.md). |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Vela says it cannot find the case | The number is wrong, or the case is in another realm | Check the number, or choose the case's realm in the top bar |
| Vela answers about a case without listing records | It did not call the case tool, for example because the tool is turned off | Ask again with the case number, and check **AI assistance** in Atlas Settings |
| A part of the health summary reads **Withheld** | You lack that part's permission | Ask for the permission it names |
| Vela says it may not propose changes | **Allow staged case proposals** is off in the realm | Ask an Atlas administrator. See [Control what Vela may do in Atlas](control-atlas-tools.md). |

## Next steps

- [Summarize an Atlas case](summarize-a-case.md)
- [Decide a case change Vela proposed](decide-a-proposal.md)
- [Cases in Atlas](/docs/atlas/security/cases.md)
