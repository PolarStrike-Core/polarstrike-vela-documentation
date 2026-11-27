---
description: "Change how many questions people may ask Vela per minute and at once, and how long Vela run records are kept, for one realm or every realm, on the Scoped Settings page or through the settings API."
tags: [Vela, Administration, Settings, Rate limits, Retention]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Change Vela ask limits and run retention

Four settings bound Vela in a realm: three admission limits and the run history retention. Each has a default that applies until you store an override for every realm (`global`) or for one realm (`realm`). You change them on the Management **Scoped Settings** page, or through the settings API.

## Before you begin

* You hold `settings:read` to open **Scoped Settings** and `settings:update` to change a value. See [Permissions](../reference/permissions.md).
* For the value every realm falls back to, you work in the platform scope, with no realm selected. To change another realm's value from the platform scope, you also hold `realms:read` and `settings:cross_realm`. See [Permissions](../reference/permissions.md#settings-permissions).
* You understand what each limit does. See [Model pools and admission](../concepts/model-pools-and-admission.md).

## The settings

| Key | Label in the Console | Default | Range |
| --- | --- | --- | --- |
| `vela.asks_per_person_per_minute` | **Vela asks per person per minute** | 20 | 1 to 600 |
| `vela.asks_per_realm_per_minute` | **Vela asks per realm per minute** | 120 | 1 to 10,000 |
| `vela.asks_in_flight_per_person` | **Vela asks in flight per person** | 2 | 1 to 16 |
| `vela.run_retention_days` | **Vela run history retention (days)** | 90 | 7 to 3,650 |

All four are in the `Vela` category. The description of each admission limit ends with **Counted across every Control Plane process.**: the counts are shared in PostgreSQL, so the value you set is the limit for the whole deployment.

The settings API refuses an admission limit outside its range, for example **vela.asks_in_flight_per_person must be a whole number from 1 to 16**. A stored retention outside its range is clamped. Each realm also keeps at most 50,000 runs, whatever the retention.

## Change a setting

{% tabs %}
{% tab title="Console" %}
1. In Management, open **Scoped Settings** in the **Administration** navigation group. From the **Vela Audit** page, **Change Vela limits** opens the same page with **Vela asks per person per minute** already chosen.
2. Select **Set scoped value**.
3. Open **Choose a setting**, type `Vela` in **Search settings**, and choose the setting. Each Vela setting shows `Vela | <key>` under its label, and its description appears below the picker.
4. In **Scope**, choose where the value applies:
   * **One tenant**: the realm in **Tenant ID**. In the **Current tenant** view, this is your realm and cannot be changed.
   * **Global · all tenants**: every realm without its own override. Offered in the **Platform** view.
5. Select **Review target**. The panel reads **Create override** when the scope has no value yet, or **Replace reviewed override** with the value stored now.
6. Enter the **New value** and the **Reason** for the change. The value starts at the setting's default.
7. Select **Save reviewed value**.

The override opens in its own sheet, with the stored value and its **Change history**. It also appears as a row of the **Scoped settings** table, with **Setting**, **Owner**, **Value** and **Updated**.

To open the sheet with one setting chosen, go to `/management/system/scoped-settings?setting=<key>`, for example `?setting=vela.run_retention_days`. When the setting cannot be changed from your view, the page shows **Set scoped value did not open** with the reason, for example **Changing Vela run history retention (days) requires the settings:update permission in this scope.**

<figure><picture><source srcset="../.gitbook/assets/vela-scoped-settings-dark.png" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-scoped-settings.png" alt="The Set scoped value sheet on Scoped Settings with Vela asks per person per minute chosen, its description, the Scope selector, Review target, New value and Reason"></picture><figcaption><p>Change Vela limits opens Set scoped value with the per-person limit chosen.</p></figcaption></figure>
{% endtab %}
{% tab title="API" %}
List the overrides in your realm:

{% code title="List the overrides in your realm" %}
```http
GET /api/v1/settings/scoped?scope_type=realm
```
{% endcode %}

Each row has the setting's `key`, its `value_json`, and the `id` and `updated_at` that a replacement or reset must quote. A key with no row uses the global override, or the default.

Send one request per setting, with a new `request_id` for each change. `reason` is optional.

{% code title="Allow 30 asks per person per minute in your realm" %}
```http
PUT /api/v1/settings/scoped
Content-Type: application/json

{
  "request_id": "<new UUID>",
  "expected": { "state": "missing" },
  "scope_type": "realm",
  "key": "vela.asks_per_person_per_minute",
  "value": 30,
  "reason": "<why the limit changes>"
}
```
{% endcode %}

{% code title="Replace the retention override in your realm with 180 days" %}
```http
PUT /api/v1/settings/scoped
Content-Type: application/json

{
  "request_id": "<new UUID>",
  "expected": { "state": "present", "id": "<row id>", "updated_at": "<row updated_at>" },
  "scope_type": "realm",
  "key": "vela.run_retention_days",
  "value": 180,
  "reason": "<why the retention changes>"
}
```
{% endcode %}

Use `"scope_type": "global"` from the platform scope to set the value every realm falls back to.
{% endtab %}
{% endtabs %}

Every write is audited as `setting.scoped.set`.

## Return a realm to the inherited value

{% tabs %}
{% tab title="Console" %}
1. On **Scoped Settings**, select the override's row. Type `vela` in **Search settings or tenants** to find it.
2. In the override's sheet, select **Reset to inherited value**.
3. In **Reset scoped value**, check the **Reviewed override**, enter a **Reason (optional)**, and select **Reset reviewed override**.

The realm then uses the global override, or the default when no global override exists.
{% endtab %}
{% tab title="API" %}
Send `DELETE /api/v1/settings/scoped` with a new `request_id`, `expected` set to the present row, and the `scope_type` and `key`.
{% endtab %}
{% endtabs %}

Every reset is audited as `setting.scoped.reset`.

## When the change applies

| Setting | Applies |
| --- | --- |
| The three admission limits | To the next question in the realm, on every Control Plane process |
| `vela.run_retention_days` | At the next sweep of the Smart LLM health worker, which removes runs older than the window in bounded batches |

{% hint style="warning" %}
Lowering `vela.run_retention_days` permanently removes run records older than the new window at the next sweep. They cannot be restored.
{% endhint %}

## Related

* [Model pools and admission](../concepts/model-pools-and-admission.md)
* [Limits](../reference/limits.md)
* [Audit Vela runs in a realm](audit-vela-runs.md)
