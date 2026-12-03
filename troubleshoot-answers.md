---
description: "Find the cause of an answer without evidence, a case or page Vela does not see, a withheld health section, a proposal that cannot be decided, missing conversations or a run history error."
tags: [Vela, Troubleshooting, Evidence, Proposals]
publishedAt: "2026-11-20"
updatedAt: "2026-11-28"
---

# Troubleshoot answers, proposals and history

Use this page when Vela answers but the answer, a proposal or your history is not what you expect. For refused or failed questions, see [Troubleshoot Vela](troubleshooting.md).

## Before you begin

* Open the run in your run history to see its tool calls and citations. See [Review your Vela runs](tasks/review-your-runs.md).
* Know how Vela chooses tools and cites records. See [How Vela answers](concepts/how-vela-answers.md).
* Look up any code in [Error codes](reference/error-codes.md).

## The answer has no evidence

The **sources** count reads 0, and **Answer evidence** shows **No sources returned**. Vela answered without a tool, or its tools returned no citations. Open the run in **Run history** and check **Tools offered**:

| Tools offered | Cause | Fix |
| --- | --- | --- |
| 0 | No product contributes tools you may use, or the realm's Atlas **AI assistance** settings disable them | Check your permissions and the policy. See [Control what Vela may do in Atlas](atlas/control-atlas-tools.md). |
| More than 0, no tool calls | The question did not need a tool, or did not name a record | Name the record, for example its `CASE-` number, or ask from its page with **Include** checked |
| Tool calls with `status: error` | A tool refused | Read the call's `error_code`. `FORBIDDEN` means you lack the tool's permission; `NOT_FOUND` means the record is not in your realm. |

## Vela cannot find a case

The case summary tool takes the case's `CASE-` number or its ID, and looks either up only in your realm. Atlas works incidents as cases, so name the case, not an old `INC-` number.

* Ask from the case's page with the **Include** checkbox checked, and refer to "this case".
* Or write the number in the question, exactly as Atlas shows it, for example `CASE-<number>`, with no leading zero.
* A call that returns `NOT_FOUND` means no case in your realm has that number or ID. Check the realm in the scope selector.

See [Summarize an Atlas case](atlas/summarize-a-case.md#name-the-case).

## Vela does not know the page you are on

Vela receives the page only while the **Include** checkbox above the prompt is checked. It is absent on the Ask Vela page when you opened Ask Vela directly, and on pages outside the Console navigation. On the Ask Vela page it offers the last product page you visited, which may not be the page you mean. See [The page you ask from](concepts/what-vela-receives.md#the-page-you-ask-from).

## A health section reads Withheld

The section shows the permission it needs, for example **Requires detection_rules:read.** Ask for that permission. See [Check Atlas health with Vela](atlas/check-atlas-health.md).

## A proposal cannot be decided

| Symptom | Cause | Fix |
| --- | --- | --- |
| **Approve** or **Reject** is disabled with **You do not hold the permission that decides this request.** | You lack `cases:update` | Ask a person who holds it. If your own question staged the proposal, select **Withdraw** in **More actions**. |
| **VELA_PROPOSAL_NOT_PENDING: the proposal was decided or has expired** | Someone decided it, or its lifetime passed | Ask Vela for a new proposal if the change is still needed |
| **The command refused** with `case changed; reload it and review the latest revision before submitting` | The case changed after the proposal was staged | Reject the request and ask Vela for a new proposal from the current case |
| **The command refused** with `VELA_PROPOSAL_INVALID` | The proposal was staged against an incident before incidents were folded into cases | Reject it and ask Vela to propose the change on the case |

## Conversations are missing

Conversations are saved in one browser, per account and realm. Check that you are in the same browser and realm where you had them. If Vela shows **Browser storage is unavailable or full. Export important conversations before leaving.**, the browser blocks or has filled site storage; export the conversations you need, then free storage. Your questions are still in **Run history**.

## Run history shows an error

**Vela run history does not match this search, order and page. Start again from the first page.** means a page did not match what was asked. Close and reopen **Run history**, or clear the search.

## Related

* [Troubleshoot Vela](troubleshooting.md)
* [What Vela receives](concepts/what-vela-receives.md)
* [Approve or reject a Vela proposal](atlas/decide-a-proposal.md)
* [Manage your conversations](tasks/manage-conversations.md)
