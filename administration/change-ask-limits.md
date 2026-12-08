---
description: "Change how many questions people may ask Vela and how long Vela runs are kept, for one realm or as the platform value every realm falls back to."
tags: [Vela, Limits, Settings, Administration]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Change Vela limits

Four settings bound Vela in a realm: three ask limits and how long runs are kept. Each starts at a default. You can set a platform value that every realm uses, and a value for one realm that takes its place there. You change them in **Vela limits**: in a tenant for that realm's value, or in Platform administration for the platform value.

## The Vela settings

<figure><picture><source srcset="../.gitbook/assets/vela-limits-dark.webp" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-limits.webp" alt="Vela limits in Tenant settings with the four Vela settings, their values, where each value comes from and the Set scoped value button"></picture><figcaption><p>Vela limits</p></figcaption></figure>

Open **Settings** in **Management**, then **Configuration**. In a tenant the page is **Tenant settings**; in Platform administration it shows the configuration of the Control Plane itself, with the same **Vela limits** section.

1. **Vela limits** in the section list goes to the Vela settings. It shows when the License includes Vela.
2. **Vela asks per person per minute** is one of the four settings. Each row shows its purpose, the **Value** in force, and its **Default**. Select a row to set its value, or, when it already has a value of its own, to see that value and its change history.
3. **From** says where the value comes from: **Default**, **Platform** or **This tenant**.
4. **Set scoped value** sets a value for any Vela setting.

| Setting | Default | Range | What it does |
| --- | --- | --- | --- |
| **Vela asks in flight per person** | 2 | 1 to 16 | How many questions one person may have running at the same time |
| **Vela asks per person per minute** | 20 | 1 to 600 | How many questions one person may ask in a clock minute |
| **Vela asks per realm per minute** | 120 | 1 to 10,000 | How many questions everyone in the realm together may ask in a clock minute |
| **Vela run history retention (days)** | 90 | 7 to 3,650 | How many days each run is kept before it is removed |

The ask limits count across every Control Plane in the deployment, so the value you set is the limit for the whole deployment, not for each Control Plane. A realm also keeps at most its newest 50,000 runs, whatever the retention. What a person sees when they reach a limit is in [Model pools and admission](../concepts/model-pools-and-admission.md#the-ask-limits).

## Change a setting

1. Select the setting's row, or select **Set scoped value** and choose the setting in **Setting**. Search for `Vela` to list only the Vela settings.
2. In **Scope**, choose where the value applies: **One tenant**, the realm you work in, or **Global | all tenants**, every realm without a value of its own. **Global | all tenants** is offered only in Platform administration.
3. Select **Review target**. The panel says **Create override** when the scope has no value yet, or **Replace reviewed override** with the value stored now.
4. Enter the **New value** and the **Reason** for the change.
5. Select **Save reviewed value**.

The new value applies to the next question. An ask limit outside its range is refused when you save, and the sheet names the range. The value then shows in **Value**, and **From** shows where it comes from.

To go back to the inherited value, open the setting's row and reset its value. The change history stays.

## Who can do what

| To | You need |
| --- | --- |
| See the Vela settings | `settings:read` (**Settings Read**) |
| Change a value for your realm | `settings:update` (**Settings Update**) in the realm |
| Change the platform value, or another realm's value from Platform administration | `settings:update` in Platform administration, plus the permissions to read realms and change settings across realms |

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| No **Vela limits** section | The License does not include Vela | Check the License in **Licensing** |
| **Settings read access is required in this scope.** | You do not hold `settings:read` here | Ask for a role that holds it |
| No **Set scoped value** button, and rows open nothing | You do not hold `settings:update` | Ask for a role that holds it |
| **Set scoped value did not open** with a reason | The setting cannot be changed from where you are, for example a platform value from a realm | Follow the reason, for example switch to Platform administration |
| **The override changed. Review the current target again.** | Someone changed the value after you reviewed it | Select **Review target** again |
| People still reach a limit you raised | The realm has a value of its own that takes the place of the platform value | Check **From** in the realm's **Tenant settings** |

## Next steps

- [Model pools and admission](../concepts/model-pools-and-admission.md)
- [Audit Vela runs](audit-vela-runs.md)
- [Limits](../reference/limits.md)
