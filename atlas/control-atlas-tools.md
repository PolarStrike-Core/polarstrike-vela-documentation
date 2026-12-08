---
description: "Choose which Atlas tools Vela may use in a realm, whether it may propose case changes, how long a proposal waits and how many alerts a case summary includes."
tags: [Vela, Atlas, Settings]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Control what Vela may do in Atlas

The Atlas **AI assistance** settings decide what Vela may read and propose in Atlas for a realm. Like every Atlas settings policy, a change is drafted, simulated, approved by a second person and published before it applies.

## The AI assistance settings

<figure><picture><source srcset="../.gitbook/assets/vela-ai-assistance-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-ai-assistance.webp" alt="The AI assistance settings in Atlas Settings with the Atlas tools Vela may call, whether it may stage case proposals, the proposal lifetime and the alerts per case summary"></picture><figcaption><p>AI assistance in Atlas Settings</p></figcaption></figure>

In Atlas, open **Settings**. The page is **Atlas Settings**. Select **AI assistance**, described as **What Vela may read and propose**.

1. **Enabled Atlas tools** are the tools Vela is offered. The settings name them **Atlas.incident summary** (Summarize a case), **Atlas.platform health summary** (Summarize Atlas health) and **Atlas.propose incident change** (Propose a case change). A tool you turn off is no longer offered, and a call to it is refused.
2. **Allow staged case proposals** lets Vela propose case changes. Turned off, Vela proposes nothing new; proposals already waiting can still be decided until they expire.
3. **Proposal lifetime** is how many hours a new proposal waits for a decision, from 1 to 168. Proposals already waiting keep their own expiry.
4. **Alerts per case summary** is how many linked alerts a case summary includes, most severe first, from 1 to 50.

| Setting | Default |
| --- | --- |
| **Enabled Atlas tools** | All three |
| **Allow staged case proposals** | On |
| **Proposal lifetime** | 24 hours |
| **Alerts per case summary** | 10 |

A realm with no published version uses the defaults.

## Change the settings

1. Select **Start a draft**, enter the **Reason for this change**, and start the draft.
2. Change the settings and save the draft.
3. Select **Simulate**. The simulation lists what the change does, for example **Atlas tools Vela can no longer call**, or that Vela stops staging case proposals, with how many proposals are waiting.
4. Select **Submit for approval**.
5. Another person who may publish Atlas settings approves the version, then publishes it.

The new settings apply to each question from the moment they are published. Two combinations are checked when you save:

* Proposals allowed without **Propose a case change** among the enabled tools is refused: **enable the propose tool, or turn proposals off**.
* No enabled tool is a warning: **Vela will have no Atlas tools**.

## Who can do what

| To | You need |
| --- | --- |
| Draft and submit a change | `settings:edit` (**Settings Policy Edit**) and `settings:preview` (**Settings Policy Preview**) |
| Approve and publish it | `settings:publish` (**Settings Policy Publish**), held by someone other than the person who drafted it |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **enable the propose tool, or turn proposals off** | Proposals are allowed but the propose tool is off | Turn the tool on, or turn proposals off |
| **Vela will have no Atlas tools** | Every tool is off | Turn on the tools Vela should use, or publish anyway to keep Vela out of Atlas |
| **Start a draft** is disabled | You lack the permission to draft | Ask for `settings:edit` |
| A change does not apply | The version was drafted or approved but not published | Publish it |

## Next steps

- [Atlas tools for Vela](vela-in-atlas.md)
- [Decide a case change Vela proposed](decide-a-proposal.md)
- [Review your Vela runs](../tasks/review-your-runs.md)
