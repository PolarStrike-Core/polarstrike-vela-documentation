---
description: "What a model must do to serve Vela, the local and cloud models Vela works best with, and where the full list lives."
tags: [Vela, Reference, Smart LLM Pools]
publishedAt: "2026-12-04"
updatedAt: "2026-12-05"
---

# Preferred models

Vela answers with a model from the Smart LLM Pool assigned to it in each realm. Any model in that pool must be able to do what Vela asks of it.

## What a model must do

* Answer every step in the exact reply format Vela asks for, so Vela can run the tool the model names.
* Keep to a plan across several steps: find the action, read what it needs, then stage the change for approval.
* Have a context window of at least 32,000 tokens. On a local model host, set the context length to 32,768 or more: a smaller default cuts the conversation short.
* Finish each step within 4,096 tokens, thinking included. A model that thinks at length before answering can run out.

## Recommended models

| Where | Recommended |
| --- | --- |
| On your own hosts | `gpt-oss:20b`, `qwen3:14b`, `qwen3:30b`, `qwen3:32b`, `gpt-oss:120b` |
| In the cloud | `claude-sonnet-4-6` |

The full list, with the GPU memory each local model needs, the supported and minimum models and the models that do not work yet, is in [Preferred models](/docs/platform/reference/preferred-models.md). In the Console, open **Smart LLM Pools** in **Infrastructure** and select **Preferred models**.

## If something goes wrong

| You see | Why | What to do |
| --- | --- | --- |
| Answers stop short, or Vela forgets the start of the conversation | The model's context length is set below 32,768 | Raise the context length on the model host |
| **Vela used all of its reasoning steps without reaching an answer. Ask a narrower question.** often | The model does not keep to a plan, or thinks too long each step | Use a recommended model, or a larger one |
| **Vela received an empty response from the configured provider.** | The model returned no text | Check the model on its host, then evaluate it again in **Smart LLM Pools** |

## Next steps

- [Assign a model pool to Vela](../administration/assign-a-model-pool.md)
- [Model pools and admission](../concepts/model-pools-and-admission.md)
- [Limits](limits.md)
