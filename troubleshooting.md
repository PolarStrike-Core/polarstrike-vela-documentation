---
description: "Find the cause of a Vela refusal, a missing or disabled launcher, or a failed or cancelled answer, from the exact message the Console shows."
tags: [Vela, Troubleshooting, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Troubleshoot Vela

Find the message Vela shows, then follow the fix. A failed answer shows its error code and the Control Plane's message, followed by **You can retry this turn.** and **Retry turn**.

## Before you begin

* Open your run history to see each failed or cancelled run's code. See [Review your Vela runs](tasks/review-your-runs.md).
* Know which checks run before a question. See [Model pools and admission](concepts/model-pools-and-admission.md).
* Look up any code in [Error codes](reference/error-codes.md).

## The launcher or the Ask Vela button is missing or disabled

| What you see | Cause | Fix |
| --- | --- | --- |
| No Vela launcher and no **Ask Vela** button in the top bar | The license does not include Vela, or the Console has not yet read the license | Apply a license with the Vela add-on. See [Before you begin](before-you-begin.md#a-license-that-includes-vela). |
| Both disabled, with the tooltip **Asking Vela requires the vela:use permission (Vela: use) in this realm. Ask an administrator to grant it.** | You lack `vela:use` in this realm | See [Give people access to Vela](administration/give-access.md) |

## Vela refuses every question

| Message | Cause | Fix |
| --- | --- | --- |
| **Vela is not included in this deployment's license (FEATURE_NOT_LICENSED).** | The trial ended and the license has no Vela add-on | Apply a license with the Vela add-on. See [Before you begin](before-you-begin.md#a-license-that-includes-vela). |
| **Vela cannot confirm this deployment's license yet (LICENSE_STATE_UNAVAILABLE). The Control Plane has not read its license state; ask again in a minute.** | The Control Plane cannot read its license state yet | Ask again in a minute |
| **FORBIDDEN: You do not have permission to perform this operation. Asking Vela needs the vela:use permission in this realm.** | You lack `vela:use` in this realm | See [Give people access to Vela](administration/give-access.md) |
| **REQUEST_REALM_REQUIRED: Select a tenant to use this operation. Your session is still active.** | No realm is selected | Select a realm in the scope selector |
| **Vela has no model pool (LLM_POOL_NOT_ASSIGNED).** | The realm has no Vela assignment | See [Assign a model pool to Vela](administration/assign-a-model-pool.md) |
| **CONFLICT: Smart LLM Pool is disabled or archived. Check the pool assigned to Vela in Infrastructure, Smart LLM Pools, Assignments.** | The assigned pool was disabled or archived | Enable it, or assign another published pool |
| **CONFLICT: Smart LLM Pool has no published version. Check the pool assigned to Vela in Infrastructure, Smart LLM Pools, Assignments.** | The assigned pool lost its published version | Publish a revision |

## Vela's pool has no eligible model

The message reads **Vela's assigned pool has no eligible model (LLM_POOL_UNAVAILABLE).** No member in the assigned role passed the routing checks.

1. Open **Smart LLM Pools** in **Infrastructure**, then **Smart Pools**, and open the assigned pool. Simulating a route needs `llm:manage`.
2. Under **Route simulation**, set **Consumer role** to Vela's role, for example `conversation`, and select **Simulate route**. **Latest pool result** lists each candidate member with `eligible` and its `rejection_reasons`, for example `host status is <status>`, `circuit breaker is open or a recovery probe is in progress`, or `member requires a self-hosted model`.
3. Fix the cause: restore the host or model, wait for the circuit breaker, or add a member in the role and publish a new revision.

## The provider did not answer

The message reads **The model provider did not answer (ASSISTANT_LLM_UNAVAILABLE). Check the provider host's health.** The provider failed or returned an empty answer during a turn.

1. Open the provider host on **Provider Hosts**.
2. Select **Health**, then **Test connection**.
3. If the host is unhealthy, fix its configuration or add a member on another host to the pool and publish.

## Vela says you asked too many questions

A 429 refusal shows its code and the Control Plane's message, which names the limit, the realm's value and when to ask again. Your run history has no record of the question, because it was refused before it ran.

| Message | Limit | Default |
| --- | --- | --- |
| **VELA_ASK_CONCURRENCY_LIMITED: You already have 2 Vela questions running, the most this realm allows at once. Wait for one to finish, then ask again.** | `vela.asks_in_flight_per_person`: your questions running at once, in any tab | 2 |
| **VELA_ASK_RATE_LIMITED: You asked Vela 20 questions this minute, the most this realm allows per person. Ask again in 34 seconds.** | `vela.asks_per_person_per_minute`: your questions this clock minute | 20 |
| **VELA_ASK_REALM_RATE_LIMITED: Everyone in this realm together asked Vela 120 questions this minute, the realm's limit. Ask again in 34 seconds.** | `vela.asks_per_realm_per_minute`: everyone's questions in the realm this clock minute | 120 |

The numbers in each message are your realm's limits and the seconds left in the minute. The limits hold across every Control Plane process, so a retry that reaches another process is counted the same way.

Wait the time the message names, or for a running question to finish, then select **Retry turn**. If the limits are too low for your team, see [Change Vela ask limits and run retention](administration/change-ask-limits.md).

## A question ran out of budget

| Message | Fix |
| --- | --- |
| **Vela used all of its reasoning steps without reaching an answer (VELA_STEP_LIMIT). Ask a narrower question.** | Ask about one record at a time, and name it by its `INC-` number or from its page |
| **This question needed more tokens than one conversation may spend (VELA_TOKEN_BUDGET_EXCEEDED). Ask a narrower question.** | Ask for fewer records or a shorter answer, or start a **New chat** so fewer earlier turns are sent |
| **Vela ran out of time before answering (VELA_TIMEOUT). Try again, or ask a narrower question.** | Ask again. If it repeats, check the provider host's latency. |

Open the run in **Run history**: **Tool calls** shows which calls ran, failed or timed out before the budget ended the run.

## A run reads Cancelled

**Cancelled** in **Run history** or on **Vela Audit** means the person selected **Stop response**, or their connection closed, before Vela answered. The run's error code is `VELA_CANCELLED`, and it keeps the tool calls and tokens it used before it stopped. Ask the question again to get an answer.

## Vela answers, but not as expected

An answer without evidence, an incident or page Vela does not see, a withheld health section, a proposal that cannot be decided, missing conversations and run history errors are on [Troubleshoot answers, proposals and history](troubleshoot-answers.md).

## Related

* [Troubleshoot answers, proposals and history](troubleshoot-answers.md)
* [Error codes](reference/error-codes.md)
* [Limits](reference/limits.md)
* [Before you begin](before-you-begin.md)
* [Model pools and admission](concepts/model-pools-and-admission.md)
