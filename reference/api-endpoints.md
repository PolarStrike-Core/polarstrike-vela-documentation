---
description: "Look up the Control Plane endpoints for asking Vela, reading Vela runs, assigning Vela's model pool and calling the Atlas tools, with the permission each one needs."
tags: [Vela, Reference, API]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# API endpoints

Vela's endpoints are on the Control Plane under `/api/v1`. They use the Console session: the session cookie, plus the CSRF token for `POST`, `PUT` and `DELETE`. Every endpoint works in the realm selected for the session. The API reference with request and response schemas is at `/api/docs`, under the `smart-llm` and `vela-tools` tags.

## Ask Vela

| Method and path | Operation | Needs |
| --- | --- | --- |
| `POST /api/v1/vela/ask` | `askVela` | `vela:use` and the `vela` license feature |

{% code title="Request body asked from an Atlas case page" %}
```json
{
  "question": "Which alerts in this case are the most severe?",
  "context": {
    "label": "CASE-<number> <title>",
    "route": "/atlas/cases/<case id>",
    "product": "atlas",
    "entity": { "kind": "case", "id": "<case id>", "label": "CASE-<number> <title>" }
  },
  "history": [
    { "question": "<an earlier question>", "answer": "<the answer Vela gave>" }
  ]
}
```
{% endcode %}

| Field | Required | Holds |
| --- | --- | --- |
| `question` | Yes | The question, not empty, at most 16,000 bytes |
| `context` | No | The page asked from: `label` (at most 512 bytes, no control characters), `route` (a Console path that starts with `/`, at most 2,048 bytes), `product` (a lowercase product key, at most 64 bytes) and `entity` (`kind` in snake_case, `id` of at most 128 bytes, `label` of at most 256 bytes). `product` and `entity` are optional. |
| `history` | No | Earlier turns, oldest first, each a `question` (at most 16,000 bytes) and an `answer` (at most 64,000 bytes). At most 50 entries. Vela reads the newest that fit in 10 turns and 12,000 bytes. |

Unknown fields are refused. The model reads `context` and `history` as data, and every tool still runs as you. See [What Vela receives](../concepts/what-vela-receives.md).

The response `data` holds `run_id`, `answer`, `model`, `prompt_version`, `steps`, `tools_offered`, `tool_calls`, `citations`, `proposals` and `usage` (`prompt_tokens`, `completion_tokens`). A run can take up to 180 seconds; set your client timeout above that. See [Error codes](error-codes.md#asking-vela) for refusals.

## Run history

| Method and path | Operation | Needs |
| --- | --- | --- |
| `GET /api/v1/vela/runs` | `listMyVelaRuns` | A signed-in session. Returns your own runs; `user_id` is ignored. |
| `GET /api/v1/vela/runs/{id}` | `getMyVelaRun` | A signed-in session. Another person's run reads as not found. |
| `GET /api/v1/vela/audit/runs` | `listRealmVelaRuns` | `vela:runs:read` |
| `GET /api/v1/vela/audit/runs/{id}` | `getRealmVelaRun` | `vela:runs:read` |

The list endpoints take `limit`, `sort`, `search` and `cursor`; the audit list also takes `user_id`. **Run history** on the Ask Vela page reads your own runs, and the **Vela Audit** page reads the audit endpoints. See [Audit Vela runs in a realm](../administration/audit-vela-runs.md). None of these endpoints is gated by the license.

## Vela's model pool assignment

| Method and path | Operation | Needs |
| --- | --- | --- |
| `GET /api/v1/llm/consumer-catalog` | `listLlmConsumerCatalog` | `llm:read` |
| `GET /api/v1/llm/consumers` | `listLlmConsumers` | `llm:read` |
| `PUT /api/v1/llm/consumers/vela` | `bindLlmConsumer` | `llm:manage` |
| `DELETE /api/v1/llm/consumers/vela` | `unbindLlmConsumer` | `llm:manage` |

{% code title="Assign a pool to Vela" %}
```http
PUT /api/v1/llm/consumers/vela
Content-Type: application/json

{ "pool_id": "<pool id>", "role": "conversation" }
```
{% endcode %}

Each assignment and removal is recorded on the audit trail as `llm_consumer.assign` or `llm_consumer.unassign`. See [Assign a model pool to Vela](../administration/assign-a-model-pool.md).

## Atlas tools

Atlas serves its Vela tools as endpoints too. Vela calls the same service functions, so an endpoint and the tool enforce the same permissions.

| Method and path | Operation | Needs |
| --- | --- | --- |
| `GET /api/v1/vela-tools` | `listVelaTools` | `vela:use` |
| `POST /api/v1/vela-tools/case-summary` | `summarizeCaseForVela` | `cases:read` |
| `POST /api/v1/vela-tools/platform-health-summary` | `summarizePlatformHealthForVela` | `vela:use`, plus each section's permission |
| `GET /api/v1/vela-tools/proposals` | `listVelaProposals` | `cases:read` |
| `POST /api/v1/vela-tools/proposals` | `stageVelaProposal` | `vela:use` and `cases:read` |
| `GET /api/v1/vela-tools/proposals/{proposal_id}` | `getVelaProposal` | `cases:read` |
| `POST /api/v1/vela-tools/proposals/{proposal_id}/approve` | `approveVelaProposal` | `cases:update` |
| `POST /api/v1/vela-tools/proposals/{proposal_id}/reject` | `rejectVelaProposal` | `cases:read`; `cases:update` to reject another person's proposal |

`POST /api/v1/vela-tools/case-summary` takes exactly one of `case_id` (the case's UUID) or `case_number` (written `CASE-<number>`). The number resolves only inside your realm.

{% code title="Summarize a case by its number" %}
```http
POST /api/v1/vela-tools/case-summary
Content-Type: application/json

{ "case_number": "CASE-<number>" }
```
{% endcode %}

`POST /api/v1/vela-tools/proposals` takes `proposal_id`, `case_id`, `expected_revision`, `change`, `rationale` and `citations`. `GET /api/v1/vela-tools/proposals` takes `status` (`pending`, `approved`, `rejected`, `expired` or `all`, default `pending`), `limit` (1 to 200, default 50) and `cursor`. It lists case proposals only. A proposal staged against an incident, before incidents were folded into cases, is left out of the list but still shows in the shared **Approvals** inbox; it never applies, and the reject endpoint or the inbox can still decline it.

The same proposals are requests of the kind `atlas.vela.incident_change` on Core's approvals engine, and the shared **Approvals** inbox decides them through that engine.

## Settings

The Vela admission limits and the retention are scoped settings, read and written through `/api/v1/settings/scoped` or on the **Scoped Settings** page. See [Change Vela ask limits and run retention](../administration/change-ask-limits.md).

## Related

* [Permissions](permissions.md)
* [Error codes](error-codes.md)
* [Run record fields](run-record.md)
