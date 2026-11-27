---
description: "Learn what Vela does in the Console, what it needs to run, and the order to read this space in."
tags: [Vela, Overview]
publishedAt: "2026-11-20"
updatedAt: "2026-11-20"
---

# Vela

Vela is the assistant built into the PolarStrike Console. You ask it a question in plain language from any Console page, with the page you are on and the earlier turns of the conversation as context, and the Control Plane answers through the Smart LLM Pool that your realm assigned to Vela. When a product contributes tools, Vela reads your records through them with your own permissions, cites each record it used, and stages changes for an operator to approve instead of making them. Analysts use Vela to understand incidents and platform health. Administrators decide which model pool it uses, who may ask it, and how often, and they audit every run on the **Vela Audit** page.

## Start here

1. [Before you begin](before-you-begin.md): check the license, the model pool assignment and your permission.
2. [Ask Vela your first question](quickstart.md): open Vela, ask, and read the answer and its evidence.
3. [How Vela answers](concepts/how-vela-answers.md): what Vela receives, which tools it may call, and the budgets that end a run.
4. [Privacy and data boundaries](concepts/privacy-and-data-boundaries.md): what stays in your realm, what is stored, and for how long.
5. [Atlas tools for Vela](atlas/vela-in-atlas.md): incident summaries, Atlas health and staged incident changes.

## Prerequisites

Vela runs only when three things are in place:

| Requirement | Who sets it | Page |
| --- | --- | --- |
| A license that includes the Vela feature (`vela`) | Your license administrator | [Before you begin](before-you-begin.md#a-license-that-includes-vela) |
| A published Smart LLM Pool assigned to Vela in your realm | A holder of `llm:manage` | [Assign a model pool to Vela](administration/assign-a-model-pool.md) |
| The `vela:use` permission | A role administrator | [Give people access to Vela](administration/give-access.md) |

## Overview

<figure><picture><source srcset=".gitbook/assets/vela-overview-dark.svg" media="(prefers-color-scheme: dark)"><img src=".gitbook/assets/vela-overview.svg" alt="A question goes from the Console to the Control Plane, passes the license, permission and admission checks, runs in the Vela loop against the realm's Smart LLM Pool and product tools, is saved as a run record, and returns as an answer with citations and staged proposals"></picture><figcaption><p>Every question passes the same checks, runs in your realm, and leaves a run record.</p></figcaption></figure>

Vela answers in two places in the Console:

| Where | How to open it | What it adds |
| --- | --- | --- |
| The Vela panel | Select the Vela launcher, the floating Vela portrait labeled **Open Vela** | A compact chat over the page you are on, with **Chat**, **History** and **Evidence** tabs. It offers that page as context. |
| The Ask Vela page | Select **Ask Vela** in the top bar, or **Ask Vela** in the **Account** navigation group | A full workspace with the history sidebar, the evidence inspector and **Run history**. It offers the last product page you visited as context. |

Both places share one conversation history. It is saved in your browser for your account in the current realm. Without `vela:use`, the launcher and the top-bar button are disabled with the reason; when the license does not include Vela, they are hidden.

## What Vela can do today

| Capability | Where it comes from | Page |
| --- | --- | --- |
| Answer questions and explain findings | The model in your realm's assigned pool | [How Vela answers](concepts/how-vela-answers.md) |
| Summarize an Atlas incident with citations, named by its `INC-` number or the page you are on | The Atlas tool `atlas.incident_summary` | [Summarize an Atlas incident](atlas/summarize-an-incident.md) |
| Summarize Atlas source, Indexer and detection health | The Atlas tool `atlas.platform_health_summary` | [Check Atlas health with Vela](atlas/check-atlas-health.md) |
| Stage an incident status, priority or note change | The Atlas tool `atlas.propose_incident_change` | [Ask Vela to propose an incident change](atlas/propose-an-incident-change.md) |
| Show you every question you asked and what it cost | Your run history | [Review your Vela runs](tasks/review-your-runs.md) |
| Show auditors every question asked in a realm | The **Vela Audit** page | [Audit Vela runs in a realm](administration/audit-vela-runs.md) |

Atlas is the only product that contributes tools to Vela today. In other product consoles Vela answers from the model alone and says when it would need records to answer.

## Related

* [Before you begin](before-you-begin.md)
* [Quickstart](quickstart.md)
* [Vela across consoles](vela-across-products.md)
* [Troubleshoot Vela](troubleshooting.md)
