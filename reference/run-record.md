---
description: "Look up every field of a Vela run record and of the run summaries that list it, as the run history and audit API return them."
tags: [Vela, Reference, Run history, Audit]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Run record fields

The Control Plane writes one run record for each admitted question, in the realm where it was asked: answered, failed, or cancelled when the person stops it or the connection closes. **Run history** on the Ask Vela page, the **Vela Audit** page and the run history API read these records. A run record is written once, under an ID chosen when the question is admitted, and never edited; retention removes it.

## Run record

`GET /api/v1/vela/runs/<run id>` and `GET /api/v1/vela/audit/runs/<run id>` return these fields.

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | UUID | The run. The answer returns it as `run_id`. |
| `user_id` | UUID | The person who asked |
| `status` | text | `answered`, `failed` or `cancelled` |
| `question` | text | The question as sent |
| `answer` | text or null | The answer. Set only when `status` is `answered`. |
| `error_code` | text or null | The code the run ended with. Set when `status` is `failed`, and `VELA_CANCELLED` when it is `cancelled`. |
| `limit_hit` | text or null | The budget that ended or narrowed the run: `steps`, `tool_calls`, `tokens` or `wall_clock` |
| `prompt_version` | text | The system prompt version, for example `vela.system/3` |
| `pool_id` | UUID or null | The Smart LLM Pool that served the run |
| `pool_version` | integer or null | The published pool version used |
| `model_endpoint_id` | UUID or null | The model endpoint selected |
| `model` | text or null | The model name the provider reported for the last turn |
| `steps` | integer | Model turns used |
| `tools_offered` | integer | Tools offered to the model for this person |
| `tool_calls` | list | Each tool call the run made or had refused. See below. |
| `citations` | list | The citations returned with the answer, or gathered before the run failed or was cancelled |
| `proposals` | list | The staged proposal references |
| `prompt_tokens` | integer | Prompt tokens across every turn |
| `completion_tokens` | integer | Completion tokens across every turn |
| `limits` | object | The budgets the run ran under. See below. |
| `started_at` | time | When the question was admitted |
| `completed_at` | time | When the run ended |
| `duration_ms` | integer | How long the run took |

A run whose pool could not be resolved has no `pool_id`, `model_endpoint_id` or `model`.

A cancelled run keeps the steps, tool calls, citations, proposals and tokens it used before it stopped. A run that stops on an internal fault is recorded as `failed` with `INTERNAL_ERROR`, with the same partial trace.

The page context and the earlier turns sent with a question are not part of the run record.

## Tool call entries

| Field | Meaning |
| --- | --- |
| `step` | The model turn that asked for the call, from 1 |
| `tool` | The tool name, for example `atlas.incident_summary` |
| `status` | `ok` or `error` |
| `error_code` | The refusal code when `status` is `error`, for example `VELA_TOOL_ARGUMENTS_INVALID` |
| `arguments_digest` | SHA-256, in hex, of the arguments as the model sent them. The arguments themselves are not stored. |
| `duration_ms` | How long the call took |
| `truncated` | `true` when the result was longer than the 12,000 bytes the model was shown |

## Citation entries

| Field | Meaning |
| --- | --- |
| `tool` | The tool whose result carried the citation |
| `object_type`, `object_id` | The cited record |
| `revision` | The record revision, when the tool reports one |
| `field` | The field the fact rests on |
| `observed_at` | When the record was observed |
| `route` | The Console path that opens the record |

## Proposal entries

| Field | Meaning |
| --- | --- |
| `tool` | The propose tool, for example `atlas.propose_incident_change` |
| `title` | The tool's title, for example **Propose a case change** |
| `proposal_id` | The staged proposal |
| `status` | The status the tool reported, for example `pending` |
| `apply_permission` | The permission the approver needs, for example `cases:update` |
| `review_route` | The Console path where the proposal is reviewed, for example `/approvals` for an Atlas proposal |

## Limits object

| Field | Value |
| --- | --- |
| `max_steps` | 6 |
| `max_tool_calls` | 4 |
| `max_total_tokens` | 60000 |
| `max_reply_tokens` | 4096 |
| `tool_timeout_ms` | 30000 |
| `wall_clock_ms` | 180000 |
| `max_tool_output_bytes` | 12000 |
| `max_citations` | 40 |

## Run summary

`GET /api/v1/vela/runs` and `GET /api/v1/vela/audit/runs` return pages of summaries: `id`, `user_id`, `status`, `question` (its first 240 characters), `error_code`, `limit_hit`, `model`, `steps`, `tool_call_count`, `proposal_count`, `prompt_tokens`, `completion_tokens`, `started_at` and `duration_ms`. A page holds `items` and, when more runs exist, `next_cursor`.

## Related

* [Review your Vela runs](../tasks/review-your-runs.md)
* [Audit Vela runs in a realm](../administration/audit-vela-runs.md)
* [Error codes](error-codes.md)
