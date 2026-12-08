---
description: "Look up a Vela error code you copied with Copy error details or found on a run: what it means and what to do."
tags: [Vela, Reference, Errors]
publishedAt: "2026-11-20"
updatedAt: "2026-12-05"
---

# Error codes

The Console explains a failure in words, so you rarely need a code. You meet one in two places: in the text **Copy error details** puts on your clipboard from an error panel, for a support case, and on a run in **Run history** or **Vela Audit**, in **Error and limits** and in **Tool calls**. Look the code up here.

| You want to | Read |
| --- | --- |
| Find why a question was refused or failed | [Asking Vela](#asking-vela) |
| Read a run that did not finish | [Runs that did not finish](#runs-that-did-not-finish) |
| Read a refused tool call in a run | [Tool calls in a run](#tool-calls-in-a-run) |
| Read a refusal from an Atlas tool or proposal | [Atlas tools and proposals](#atlas-tools-and-proposals) |

## Asking Vela

| Code | What it means | What to do |
| --- | --- | --- |
| `FEATURE_NOT_LICENSED` | The License does not include Vela | Import a License that includes Vela. See [Before you begin](../before-you-begin.md). |
| `LICENSE_STATE_UNAVAILABLE` | The Control Plane has not read its License yet | Ask again in a minute |
| `FORBIDDEN` | You lack `vela:use` in this realm | See [Give people access to Vela](../administration/give-access.md) |
| `REQUEST_REALM_REQUIRED` | No realm is chosen | Choose a realm in the top bar |
| `VALIDATION_FAILED` | The question, a page or the earlier turns are empty or too long | Shorten the question, or start a new chat. See [Limits](limits.md). |
| `VELA_ASK_CONCURRENCY_LIMITED` | You have as many questions running as the realm allows | Wait for one to finish |
| `VELA_ASK_RATE_LIMITED` | You asked as many questions this minute as the realm allows one person | Ask again after the minute ends |
| `VELA_ASK_REALM_RATE_LIMITED` | Everyone in the realm together asked as many questions this minute as the realm allows | Ask again after the minute ends |
| `LLM_POOL_NOT_ASSIGNED` | The realm has no pool assigned to Vela | See [Assign a model pool to Vela](../administration/assign-a-model-pool.md) |
| `CONFLICT` | The pool assigned to Vela is disabled, archived or has no published version | Enable or publish the pool, or assign another |
| `LLM_POOL_UNAVAILABLE` | No model in the assigned pool and role can answer now | Check provider health and the pool's members in **Smart LLM Pools** |
| `ASSISTANT_LLM_UNAVAILABLE` | The model provider did not answer | Check that the provider host is running and reachable |
| `VELA_STEP_LIMIT` | Vela used all its model steps without an answer | Ask a narrower question |
| `VELA_TOKEN_BUDGET_EXCEEDED` | The question and its records needed more tokens than one question may use | Ask for less, or summarize earlier turns |
| `VELA_TIMEOUT` | The question ran out of time | Ask again, or ask a narrower question |

The three ask limits are explained in [Model pools and admission](../concepts/model-pools-and-admission.md#the-ask-limits).

## Runs that did not finish

| Code | What it means | What to do |
| --- | --- | --- |
| `VELA_CANCELLED` | You stopped the question, or your connection closed, before Vela answered. The run reads **Cancelled**. | Ask again if you still need the answer |
| `INTERNAL_ERROR` | The Control Plane hit a fault during the run | Ask again; if it repeats, give the copied details to your administrator |

## Tool calls in a run

A refused tool call goes back to the model, which can correct the call or answer without it. It shows in **Tool calls** on the run with its code.

| Code | What it means |
| --- | --- |
| `VELA_TOOL_UNKNOWN` | The model asked for a tool it was not offered |
| `VELA_TOOL_ARGUMENTS_INVALID` | The model filled in the tool wrongly |
| `VELA_TOOL_BUDGET_EXHAUSTED` | The question had used all its tool calls |
| `VELA_TOOL_TIMEOUT` | The tool did not finish within 30 seconds |
| `VELA_PROPOSAL_REPEATED` | The model proposed the same change twice in one question |
| `VELA_PROTOCOL_ERROR` | The model's reply was not in the format Vela asks for. It used a step but was not a tool call. |
| `FORBIDDEN` | You lack a permission the tool checks |
| `NOT_FOUND` | The record is not in your realm, for example a case number no case carries |
| `CONFLICT` or `VALIDATION_FAILED` | The tool refused the request; Atlas tools add one of the codes below |

## Atlas tools and proposals

| Code | What it means | What to do |
| --- | --- | --- |
| `VELA_TOOL_DISABLED` | The tool is turned off in **AI assistance** | See [Control what Vela may do in Atlas](../atlas/control-atlas-tools.md) |
| `VELA_PROPOSALS_DISABLED` | Case proposals are turned off in **AI assistance** | See [Control what Vela may do in Atlas](../atlas/control-atlas-tools.md) |
| `CASE_CHANGED` | The case changed after Vela read it, so the proposal no longer fits | Reject it and ask Vela to propose again from the case as it is now |
| `CASE_NOT_EDITABLE` | The case is archived or merged and cannot change | Work on the case it was merged into |
| `VELA_PROPOSAL_ID_IN_USE` | The proposal reused a reference already used | Ask Vela to propose again |
| `VELA_PROPOSAL_NOT_PENDING` | The proposal was already decided or has expired | Reload **Approvals** |
| `VELA_PROPOSAL_INVALID` | The stored proposal no longer matches what Atlas accepts, for example one raised against an incident before incidents became cases | Reject it and ask Vela to propose the change on the case |
| `SETTINGS_POLICY_INVALID` | The realm's **AI assistance** settings cannot be read | Ask an Atlas administrator to publish them again |

See [Decide a case change Vela proposed](../atlas/decide-a-proposal.md).

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| A code that is not on this page | It comes from another part of the product that Vela read for you | Look it up in that product's documentation, or in [Error codes](/docs/platform/reference/error-codes.md) |

## Next steps

- [Troubleshoot Vela](../troubleshooting.md)
- [Limits](limits.md)
- [Review your Vela runs](../tasks/review-your-runs.md)
