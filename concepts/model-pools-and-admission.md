---
description: "The checks a question passes before Vela calls a model, the ask limits that protect a realm, and how Vela picks a model from the pool your realm assigned to it."
tags: [Vela, Smart LLM Pools, Limits]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Model pools and admission

Before a question reaches a model, the Control Plane checks it and finds a model for it. The checks keep one person, or one busy realm, from flooding the model provider. The model comes from the Smart LLM Pool your realm assigned to Vela. A question that fails one of the first four checks is refused at once: no model is called and no run is recorded. A question that passes them is recorded as a run whatever happens next, so a realm without a usable pool shows **Failed** runs in **Run history**.

## The checks, in order

1. **Access.** The License includes Vela and you hold `vela:use` in the realm.
2. **The question.** It is not empty and not longer than 4,000 characters, the pages and earlier turns that go with it fit their limits, and you work in a realm.
3. **Running now.** You have fewer questions running at once than the realm allows.
4. **Per minute.** You have asked fewer questions this minute than the realm allows one person, and everyone in the realm together has asked fewer than the realm allows in total.
5. **Model pool.** The realm has assigned a pool to Vela and a model in it is available.

Checks 3 and 4 are counted for the whole deployment, so several Control Planes behind one address share one count. A question that is refused because too many are running does not count against your per-minute limit, and your own limit is checked before the realm's, so one busy person does not use up the realm's share.

## The ask limits

| Setting in **Vela limits** | Default | Range | When it is reached, Vela says |
| --- | --- | --- | --- |
| **Vela asks in flight per person** | 2 | 1 to 16 | **You already have 2 Vela questions running, the most this realm allows at once. Wait for one to finish, then ask again.** |
| **Vela asks per person per minute** | 20 | 1 to 600 | **You asked Vela 20 questions this minute, the most this realm allows per person. Ask again in 42 seconds.** |
| **Vela asks per realm per minute** | 120 | 1 to 10,000 | **Everyone in this realm together asked Vela 120 questions this minute, the realm's limit. Ask again in 42 seconds.** |

The numbers in each message are your realm's values and the seconds left in the current minute. A minute is a clock minute, so the count starts again on the minute. A question that is running frees its place when it ends for any reason, answered, failed or stopped. A change to a limit applies to the next question. A value outside the range is brought inside it, so no value turns a limit off. See [Change Vela limits](../administration/change-ask-limits.md).

## How Vela finds a model

Vela is listed as the consumer **Vela** on the **Assignments** tab of **Smart LLM Pools** and in **Vela models** in **Tenant settings**. Its assignment names one pool and one role in that pool. For each question, the Control Plane:

1. Reads the pool assigned to Vela in your realm. Without one, the question fails with **Vela has no model pool. Assign a published pool in Infrastructure, Smart LLM Pools, Assignments.**
2. Uses the pool's published version. A disabled or archived pool, or a pool with no published version, cannot answer. Draft changes to a pool do not reach Vela until they are published.
3. Picks a model in the assigned role that is healthy or degraded and meets the role's requirements, such as a host you run yourself or an allowed region. If one model fails, Vela can move to another in the same role.
4. Fails with **Vela's assigned pool has no model it can use right now. Check provider health and pool members in Infrastructure, Smart LLM Pools.** when no model is available.

A model provider that stops answering during a question ends it with **The model provider did not answer. Check that the provider host is running and reachable.**

Each run records the model that answered. Read **Model** on the run, not the pool settings, to see which model answered a question. See [Review your Vela runs](../tasks/review-your-runs.md).

## Vela and Polaris

Only Vela and Polaris use models in this product, and each has its own assignment. Assigning a pool to Polaris does not give Vela a model, and the reverse. See [Vela across products](../vela-across-products.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| **You asked Vela 20 questions this minute, the most this realm allows per person. Ask again in 42 seconds.** | You reached your per-minute limit | Wait the seconds it names |
| **Vela has no model pool. Assign a published pool in Infrastructure, Smart LLM Pools, Assignments.** | The realm has no pool assigned to Vela | See [Assign a model pool to Vela](../administration/assign-a-model-pool.md) |
| **Vela's assigned pool has no model it can use right now. Check provider health and pool members in Infrastructure, Smart LLM Pools.** | Every model in the assigned role is down, or none meets the role's requirements | Check provider health and the pool's members in **Smart LLM Pools** |

## Next steps

- [Assign a model pool to Vela](../administration/assign-a-model-pool.md)
- [Change Vela limits](../administration/change-ask-limits.md)
- [Limits](../reference/limits.md)
