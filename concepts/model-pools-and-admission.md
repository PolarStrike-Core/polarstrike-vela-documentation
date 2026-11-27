---
description: "Understand how Vela picks a model from your realm's Smart LLM Pool and which admission limits a question passes before it runs."
tags: [Vela, Concepts, Smart LLM Pools, Rate limits]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Model pools and admission

Before a question reaches a model, the Control Plane admits it and resolves a model for it. Admission protects the realm and the provider from too many questions at once. Resolution picks a healthy model from the Smart LLM Pool your realm assigned to Vela. This page explains both, in the order they run.

## The checks, in order

<figure><picture><source srcset="../.gitbook/assets/vela-admission-dark.svg" media="(prefers-color-scheme: dark)"><img src="../.gitbook/assets/vela-admission.svg" alt="Six checks in order: access by license and permission, the request size and selected realm, asks in flight per person, asks per minute per person, asks per minute per realm, and the model pool, each with the error code it returns"></picture><figcaption><p>A question that fails a check is refused with that check's code, and no model is called.</p></figcaption></figure>

1. **Access.** The deployment licenses the `vela` feature and you hold `vela:use`.
2. **Request.** The question is not empty and is at most 16,000 bytes, the page context and the earlier turns are within their bounds, and your session has a selected realm. See [Limits](../reference/limits.md#per-question).
3. **Asks in flight.** You have fewer questions running than your limit.
4. **Asks per minute, per person.** You have asked fewer questions this clock minute than your limit.
5. **Asks per minute, per realm.** Everyone in the realm together has asked fewer questions this clock minute than the realm limit.
6. **Model pool.** The realm has an assigned pool with an eligible model.

## Admission limits

| Setting | Label | Default | Range | Refusal |
| --- | --- | --- | --- | --- |
| `vela.asks_in_flight_per_person` | Vela asks in flight per person | 2 | 1 to 16 | `VELA_ASK_CONCURRENCY_LIMITED` |
| `vela.asks_per_person_per_minute` | Vela asks per person per minute | 20 | 1 to 600 | `VELA_ASK_RATE_LIMITED` |
| `vela.asks_per_realm_per_minute` | Vela asks per realm per minute | 120 | 1 to 10,000 | `VELA_ASK_REALM_RATE_LIMITED` |

Each refusal is an HTTP 429 with `Retry-After: 60` and a message that names the limit, the realm's value and when to ask again:

| Refusal | Message |
| --- | --- |
| `VELA_ASK_CONCURRENCY_LIMITED` | `You already have 2 Vela questions running, the most this realm allows at once. Wait for one to finish, then ask again.` |
| `VELA_ASK_RATE_LIMITED` | `You asked Vela 20 questions this minute, the most this realm allows per person. Ask again in <seconds> seconds.` |
| `VELA_ASK_REALM_RATE_LIMITED` | `Everyone in this realm together asked Vela 120 questions this minute, the realm's limit. Ask again in <seconds> seconds.` |

The numbers in each message are the realm's limits, shown here at their defaults, and the seconds left in the current clock minute. The chat shows the message after its code. See [Troubleshoot Vela](../troubleshooting.md#vela-says-you-asked-too-many-questions).

The Control Plane reads the limits from the realm's settings on every question, so a change applies to the next question. A stored value outside the range is clamped, so no value can switch a limit off.

The in-flight slot is taken first, so a question refused for concurrency spends none of your per-minute budget. Your own rate is checked before the realm's, so one person over their limit does not use up the realm's. The slot is released when the question ends for any reason: an answer, an error, a budget, a stopped question or a closed browser tab.

### Counted across every Control Plane process

Admission counts in PostgreSQL, the database every Control Plane process shares, so the limits hold for the whole deployment. Several Control Plane processes behind a load balancer admit the configured rate together, not that rate per process.

* Per-minute counts live in `vela_ask_windows`, one row per realm, person or realm total, and clock minute on the database's clock.
* Each question in flight holds a row in `vela_ask_slots`. The row is deleted when the question ends. If a process stops while it holds a slot, the slot expires on its own after 240 seconds: the run's 180-second wall clock plus a margin for recording the run.
* The Smart LLM health worker removes closed minute windows and expired slots on each sweep.

To change these limits, see [Change Vela ask limits and run retention](../administration/change-ask-limits.md).

## How Vela resolves a model

Vela appears on the **Assignments** tab of **Smart LLM Pools** as the consumer **Vela**, key `vela`, described as **The platform conversation assistant.** Its default role is `conversation`. An assignment names one pool and one chat role from that pool's published version.

For each question, the Control Plane:

1. Reads the realm's Vela assignment. Without one, the question fails with `LLM_POOL_NOT_ASSIGNED`.
2. Checks the pool. A disabled or archived pool fails with `CONFLICT` and `Smart LLM Pool is disabled or archived.` A pool with no published version fails with `CONFLICT` and `Smart LLM Pool has no published version.`
3. Selects a member in the assigned role from the published version. A member is eligible when its host and model are healthy or degraded, its circuit breaker is not open, and it meets its own and the role's requirements, such as **Require a local host** or **Allowed regions**. Failover to another eligible member is allowed.
4. Fails with `LLM_POOL_UNAVAILABLE` when no member is eligible.

Draft changes to a pool do not affect Vela until they are published. A provider error during a turn ends the run with `ASSISTANT_LLM_UNAVAILABLE`.

Each run records the pool, the published version, the model endpoint, and the model name that the provider reported for the final turn. Use the run record, not the pool settings, to see which model answered. See [Run record fields](../reference/run-record.md).

## Vela and the other assistants

The **Assignments** tab also lists **Query and alert assistants**, key `assistant`, for StrikeQL query assistance and alert triage. It is a separate consumer with its own assignment. Assigning a pool to it does not give Vela a model, and the reverse.

## Related

* [Assign a model pool to Vela](../administration/assign-a-model-pool.md)
* [Change Vela ask limits and run retention](../administration/change-ask-limits.md)
* [Error codes](../reference/error-codes.md)
* [How Vela answers](how-vela-answers.md)
