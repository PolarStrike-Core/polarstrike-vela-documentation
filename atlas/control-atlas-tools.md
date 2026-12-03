---
description: "Change the realm's Atlas AI assistance policy to choose which Atlas tools Vela may call, whether it may stage case proposals, and their bounds."
tags: [Vela, Atlas, Settings, Policies]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Control what Vela may do in Atlas

The Atlas **AI assistance** policy decides which Atlas tools Vela may call in a realm, whether it may stage case proposals, how long a proposal waits, and how many alerts a case summary includes. It is a versioned settings policy: a change is drafted, simulated, approved by a second person and published before it applies.

## Before you begin

* To draft and submit a change, you hold `settings:edit` and `settings:preview`. To approve and publish, a different person holds `settings:publish`. See [Permissions](../reference/permissions.md).
* Atlas is installed in your deployment. See the [Atlas documentation](/docs/atlas).
* You know which tools you want Vela to use. See [Atlas tools for Vela](vela-in-atlas.md).

## Policy fields

| Field | Default | Allowed values | Effect |
| --- | --- | --- | --- |
| **Enabled Atlas tools** | All three | `atlas.incident_summary`, `atlas.platform_health_summary`, `atlas.propose_incident_change` | Vela is offered only the enabled tools. A disabled tool also refuses calls with `VELA_TOOL_DISABLED`. |
| **Allow staged case proposals** | On | On or off | Off refuses new proposals with `VELA_PROPOSALS_DISABLED`. Pending proposals stay decidable until they expire. |
| **Proposal lifetime (hours)** | 24 | 1 to 168 | How long a new proposal waits for a decision. Staged proposals keep their expiry. |
| **Alerts per case summary** | 10 | 1 to 50 | How many linked alerts `atlas.incident_summary` includes in a case summary, most severe first |

The policy is checked when you save:

* **Allow staged case proposals** on without `atlas.propose_incident_change` enabled is an error: **enable the propose tool, or turn proposals off**.
* No enabled tool is a warning: **Vela will have no Atlas tools**.

## Change the policy

1. In Atlas, open **Settings** in the **Data Management** navigation group. The page is **Atlas Settings**.
2. Select **AI assistance** in the settings section list. Under **Status**, the page reads **Publishing needs approval by someone other than the drafter, a simulation of the exact values.**
3. Select **Start a draft**, enter the **Reason for this change**, and select **Start draft**.
4. Change the fields and select **Save draft** in the save bar.
5. Select **Simulate**. The simulation lists what the change does, for example **Atlas tools Vela can no longer call** or **Vela stops staging case proposals; pending ones stay decidable until they expire**, with the count of pending proposals.
6. Select **Submit for approval**.
7. A person other than the author, holding `settings:publish`, opens the version and selects **Approve**.
8. A holder of `settings:publish` selects **Publish**.

{% hint style="info" %}
The policy applies to each Vela run from the moment it is published. A realm with no published version uses the defaults.
{% endhint %}

{% hint style="success" %}
Open the **History** tab of **AI assistance** to see the published version. Ask Vela a question that needs the tool you changed: a disabled tool is no longer offered, and the run's **Tools offered** count in **Run history** drops.
{% endhint %}

## Next steps

* [Atlas tools for Vela](vela-in-atlas.md)
* [Approve or reject a Vela proposal](decide-a-proposal.md)
* [Review your Vela runs](../tasks/review-your-runs.md)
