---
description: "Look up every limit that bounds a Vela question, its page context and earlier turns, a run, admission, run history and the Atlas tools, with its value and what happens when it is reached."
tags: [Vela, Reference, Limits]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Limits

Vela's limits are fixed in the Control Plane unless the table names a setting. A setting can tighten or loosen a limit within its range but never switch it off.

## Per run

| Limit | Value | When reached |
| --- | --- | --- |
| Model turns, including the answer | 6 | `VELA_STEP_LIMIT` |
| Tool calls that run | 4 | Further calls go back to the model as `VELA_TOOL_BUDGET_EXHAUSTED`, and the run records `limit_hit: tool_calls` |
| Prompt plus completion tokens across all turns | 60,000 | `VELA_TOKEN_BUDGET_EXCEEDED` |
| Completion tokens in one turn | 4,096 | The provider stops the reply at this length |
| One tool call | 30 seconds | The call goes back to the model as `VELA_TOOL_TIMEOUT` |
| The whole run | 180 seconds | `VELA_TIMEOUT` |
| One tool result shown to the model | 12,000 bytes | The result is cut and the model is told |
| Tools offered | 24 | Further permitted tools are not offered |
| Citations kept | 40 | Further citations are dropped |

## Per question

| Limit | Value | When reached |
| --- | --- | --- |
| Question at the Control Plane | 16,000 bytes, not empty | `VALIDATION_FAILED` with **Enter a question of at most 16000 bytes** |
| Question in the Console prompt | 4,000 characters | The prompt accepts no more text |
| Page context label | 512 bytes | `VALIDATION_FAILED` with **Page context is too long** |
| Page context route | 2,048 bytes | `VALIDATION_FAILED` with **Page context is too long** |
| Page context format | A label with no control characters, and a route that is a Console path starting with `/` | `VALIDATION_FAILED` with **Page context needs a label without control characters and a Console path that starts with /** |
| Page context product | 64 bytes, a lowercase product key | `VALIDATION_FAILED` |
| Page context record | Kind of 64 bytes in snake_case, ID of 128 letters, digits, `.`, `_`, `:` or `-`, label of 256 bytes | `VALIDATION_FAILED` |
| Earlier turns in a request | 50 entries | `VALIDATION_FAILED` with **Send at most 50 earlier turns** |
| One earlier turn | Question of 16,000 bytes, answer of 64,000 bytes | `VALIDATION_FAILED` with **An earlier turn is too long: each question may be at most 16000 bytes and each answer at most 64000 bytes** |
| Earlier turns Vela reads | 10 turns and 12,000 bytes of question and answer text together | The oldest turns are dropped first, whole turns only |

## Admission

| Setting | Default | Range | When reached |
| --- | --- | --- | --- |
| `vela.asks_in_flight_per_person` | 2 | 1 to 16 | `VELA_ASK_CONCURRENCY_LIMITED`, 429 |
| `vela.asks_per_person_per_minute` | 20 | 1 to 600 | `VELA_ASK_RATE_LIMITED`, 429 |
| `vela.asks_per_realm_per_minute` | 120 | 1 to 10,000 | `VELA_ASK_REALM_RATE_LIMITED`, 429 |

Minutes are clock minutes on the database's clock. The counts are kept in PostgreSQL and hold across every Control Plane process. A question in flight holds its slot until it ends; a slot left by a process that stopped expires after 240 seconds. Every 429 carries `Retry-After: 60`.

## Run history

| Limit | Value |
| --- | --- |
| Retention, setting `vela.run_retention_days` | 90 days by default, 7 to 3,650 |
| Runs kept per realm | 50,000, newest kept |
| Page size | 1 to 200, default 50. **Run history** and **Vela Audit** offer 25, 50 and 100. |
| Search text | 200 characters, no control characters |

## Conversations in the Console

| Limit | Value |
| --- | --- |
| Conversations read back from browser storage | 500, each with at most 1,500 messages |
| Conversation title from the first question | 72 characters |
| Edited question | 4,000 characters |
| Earlier turns sent with a question | The newest 10 answered turns on the versions in view that fit in 12,000 bytes of question and answer text, oldest first |

## Atlas tools

| Limit | Value |
| --- | --- |
| Linked alerts in a case summary | **Alerts per case summary**, 10 by default, 1 to 50 |
| Open tasks in a case summary | 10, required and overdue first |
| History entries in a case summary | 5, newest first |
| Items per Atlas health section | 10, with the total |
| Proposal rationale | 4,000 bytes |
| Citations in a proposal | 50 |
| Note in a proposal | 16,384 bytes |
| Proposal lifetime | **Proposal lifetime (hours)**, 24 by default, 1 to 168 |
| Reject reason | 2,000 bytes |

## Related

* [How Vela answers](../concepts/how-vela-answers.md)
* [Model pools and admission](../concepts/model-pools-and-admission.md)
* [Change Vela ask limits and run retention](../administration/change-ask-limits.md)
* [Error codes](error-codes.md)
