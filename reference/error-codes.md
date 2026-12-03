---
description: "Look up every error code Vela, its admission checks, its tools and its run history return, with the HTTP status, the message the chat shows and the fix."
tags: [Vela, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Error codes

A failed Vela request returns the standard error envelope: `"code": "ERROR"`, a `codes` list with the code, and a `message` for validation, conflict and admission errors. In the chat, a failed answer shows its code and message, followed by **You can retry this turn.** and a **Retry turn** button. A failed or cancelled run's code is also stored as the run's `error_code`.

## Asking Vela

These codes answer `POST /api/v1/vela/ask`. The chat message column is the text the chat shows before **You can retry this turn.**

| HTTP | Code | Chat message | Fix |
| --- | --- | --- | --- |
| 403 | `FEATURE_NOT_LICENSED` | Vela is not included in this deployment's license (FEATURE_NOT_LICENSED). | Apply a license with the Vela add-on. See [Before you begin](../before-you-begin.md#a-license-that-includes-vela). |
| 503 | `LICENSE_STATE_UNAVAILABLE` | Vela cannot confirm this deployment's license yet (LICENSE_STATE_UNAVAILABLE). The Control Plane has not read its license state; ask again in a minute. | Ask again in a minute. |
| 403 | `FORBIDDEN` | FORBIDDEN: You do not have permission to perform this operation. Asking Vela needs the vela:use permission in this realm. | Get `vela:use`. See [Give people access to Vela](../administration/give-access.md). |
| 400 | `REQUEST_REALM_REQUIRED` | REQUEST_REALM_REQUIRED: Select a tenant to use this operation. Your session is still active. | Select a realm in the scope selector. |
| 400 | `VALIDATION_FAILED` | VALIDATION_FAILED: Enter a question of at most 16000 bytes. | Send a question that is not empty and at most 16,000 bytes. |
| 400 | `VALIDATION_FAILED` | VALIDATION_FAILED: Page context is too long. | Keep the page label to 512 bytes and the route to 2,048 bytes. |
| 400 | `VALIDATION_FAILED` | VALIDATION_FAILED: Page context needs a label without control characters and a Console path that starts with /. | Send a plain label and a Console-relative path. |
| 400 | `VALIDATION_FAILED` | VALIDATION_FAILED: The page's product must be a lowercase product key of at most 64 bytes. | Send a product key such as `atlas`, or leave `product` out. |
| 400 | `VALIDATION_FAILED` | VALIDATION_FAILED: The page's record needs a snake_case kind, an id of at most 128 letters, digits, '.', '_', ':' or '-', and a label of at most 256 bytes. | Correct the `entity`, or leave it out. |
| 400 | `VALIDATION_FAILED` | VALIDATION_FAILED: Send at most 50 earlier turns. | Send at most 50 `history` entries. |
| 400 | `VALIDATION_FAILED` | VALIDATION_FAILED: An earlier turn is too long: each question may be at most 16000 bytes and each answer at most 64000 bytes. | Shorten or drop the long `history` entry. |
| 429 | `VELA_ASK_CONCURRENCY_LIMITED` | VELA_ASK_CONCURRENCY_LIMITED: You already have 2 Vela questions running, the most this realm allows at once. Wait for one to finish, then ask again. | Wait for one of your running questions to finish, or raise `vela.asks_in_flight_per_person`. |
| 429 | `VELA_ASK_RATE_LIMITED` | VELA_ASK_RATE_LIMITED: You asked Vela 20 questions this minute, the most this realm allows per person. Ask again in 34 seconds. | Wait for the next clock minute, or raise `vela.asks_per_person_per_minute`. |
| 429 | `VELA_ASK_REALM_RATE_LIMITED` | VELA_ASK_REALM_RATE_LIMITED: Everyone in this realm together asked Vela 120 questions this minute, the realm's limit. Ask again in 34 seconds. | Wait for the next clock minute, or raise `vela.asks_per_realm_per_minute`. |
| 412 | `LLM_POOL_NOT_ASSIGNED` | Vela has no model pool (LLM_POOL_NOT_ASSIGNED). Assign a published pool in Infrastructure, Smart LLM Pools, Assignments. | [Assign a model pool to Vela](../administration/assign-a-model-pool.md). |
| 409 | `CONFLICT` | CONFLICT: Smart LLM Pool is disabled or archived. Check the pool assigned to Vela in Infrastructure, Smart LLM Pools, Assignments. | Enable the pool or assign another one. |
| 409 | `CONFLICT` | CONFLICT: Smart LLM Pool has no published version. Check the pool assigned to Vela in Infrastructure, Smart LLM Pools, Assignments. | Publish a revision of the pool. |
| 503 | `LLM_POOL_UNAVAILABLE` | Vela's assigned pool has no eligible model (LLM_POOL_UNAVAILABLE). Check provider health and pool members in Infrastructure, Smart LLM Pools. | Restore a host or model, close its circuit, or add a member in the assigned role. |
| 502 | `ASSISTANT_LLM_UNAVAILABLE` | The model provider did not answer (ASSISTANT_LLM_UNAVAILABLE). Check the provider host's health. | Run **Health** or **Test connection** on the provider host. |
| 422 | `VELA_STEP_LIMIT` | Vela used all of its reasoning steps without reaching an answer (VELA_STEP_LIMIT). Ask a narrower question. | Ask about one record or one part of the problem. |
| 422 | `VELA_TOKEN_BUDGET_EXCEEDED` | This question needed more tokens than one conversation may spend (VELA_TOKEN_BUDGET_EXCEEDED). Ask a narrower question. | Ask for less at once. |
| 504 | `VELA_TIMEOUT` | Vela ran out of time before answering (VELA_TIMEOUT). Try again, or ask a narrower question. | Ask again, or ask a narrower question. |

The numbers in the three 429 messages are the realm's limits, shown here at their defaults, and the seconds left in the current clock minute. Every 429 carries `Retry-After: 60`. When a 429 arrives without a message, the chat shows the code, a sentence that names the limit, and **Ask again in** the `Retry-After` seconds.

Any other code shows as the code, a colon and the server's message. When a reply arrives with no answer text, the chat shows **Vela received an empty response from the configured provider.**

## Runs that do not finish

These codes appear only in run records, as the run's `error_code`. The question was admitted and its run record keeps what the run did before it ended.

| Status | Code | Cause |
| --- | --- | --- |
| `cancelled` | `VELA_CANCELLED` | You selected **Stop response**, or the connection closed, before Vela answered. The chat shows **Response stopped.** |
| `failed` | `INTERNAL_ERROR` | The run stopped on an internal fault in the Control Plane. |

## Tool refusals inside a run

These codes go back to the model as a tool result. The model can correct its call or answer without the tool. Each refused call appears in the run's `tool_calls` with `status: error` and the code.

| Code | Meaning |
| --- | --- |
| `VELA_TOOL_UNKNOWN` | The model named a tool it was not offered |
| `VELA_TOOL_ARGUMENTS_INVALID` | The arguments do not match the tool's schema. The message lists the problems. |
| `VELA_TOOL_BUDGET_EXHAUSTED` | The run's four tool calls are spent |
| `VELA_TOOL_TIMEOUT` | The tool did not finish within 30 seconds |
| `VELA_PROPOSAL_REPEATED` | This exact proposal was already sent in this run |
| `FORBIDDEN` | The tool refused because you lack a permission it checks |
| `NOT_FOUND` | The record does not exist in your realm, or the tool is not registered. A `CASE-` number that no case in your realm carries reads as `NOT_FOUND`. |
| `CONFLICT` or `VALIDATION_FAILED` | The tool refused the request. The message says why, for example an Atlas code below. |

`VELA_PROTOCOL_ERROR` goes back to the model when its reply is a malformed protocol object. It uses a turn but is not a tool call.

## Atlas tool and proposal codes

Atlas puts these codes at the start of a `CONFLICT` message.

| Code | Message |
| --- | --- |
| `VELA_TOOL_DISABLED` | the AI assistance policy disables `<tool>` |
| `VELA_PROPOSALS_DISABLED` | the AI assistance policy does not allow case proposals |
| `CASE_CHANGED` | the case is at revision `<revision>`; restate the proposal from the current case |
| `CASE_NOT_EDITABLE` | archived or merged cases keep their history and cannot change |
| `VELA_PROPOSAL_ID_IN_USE` | choose a new proposal_id |
| `VELA_PROPOSAL_NOT_PENDING` | the proposal was decided or has expired |
| `VELA_PROPOSAL_INVALID` | the stored proposal does not match its contract. A proposal staged against an incident, before incidents were folded into cases, reads instead: reject it and ask Vela to propose the change on the case. |
| `SETTINGS_POLICY_INVALID` | the active `atlas.ai_assistance` policy does not match its contract |

`atlas.incident_summary` refuses an argument it cannot read with `VALIDATION_FAILED`: `give exactly one of case_id and case_number`, or `case_number must be written CASE-<number>, for example CASE-42`.

The **AI assistance** policy editor reports `PROPOSALS_WITHOUT_TOOL` (**enable the propose tool, or turn proposals off**) as an error and `NO_TOOLS` (**Vela will have no Atlas tools**) as a warning.

## Run history

These codes answer `/api/v1/vela/runs` and `/api/v1/vela/audit/runs`.

| HTTP | Message | Cause |
| --- | --- | --- |
| 400 | The run history cursor belongs to a different sort order. Start again from the first page. | The cursor was written under the other `sort` |
| 400 | The run history cursor is not valid. Start again from the first page. | The cursor is malformed |
| 400 | Search the question with at most 200 characters and no control characters | The search text is too long or has control characters |
| 403 | `FORBIDDEN` | `/api/v1/vela/audit/runs` without `vela:runs:read` |
| 404 | `NOT_FOUND` | No run with this ID that you may read in your realm |

## Related

* [Troubleshoot Vela](../troubleshooting.md)
* [Limits](limits.md)
* [How Vela answers](../concepts/how-vela-answers.md)
