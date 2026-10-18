---
id: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway/query_reason_models/01_Types_of_reasoning_models"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/12_Unity_Gateway"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Query reasoning models - Types of reasoning models

[← overview](<_index.md>) · [Query examples →](<02_Query_examples.md>) · section 1/3 of [Query reasoning models](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/3)** - Learn how to write query requests for foundation models optimized for reasoning tasks served by Unity Gateway.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/model-serving/query-reason-models); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are two types of models, reasoning-only and hybrid. The following table describes how different models use different approaches to control reasoning:

| Reasoning model type | Details | Model examples | Parameters |
| --- | --- | --- | --- |
| Reasoning only | This model reasons on every request, and reasoning cannot be disabled. | `databricks-gemini-4-argon` (ADI Services) | Use `reasoning_effort` with the Chat Completions API, or `reasoning.effort` with the Open Responses API. Accepted values are `"low"`, `"medium"` (default), and `"high"`. With the Google Gemini API, use `thinkingLevel` in `generationConfig.thinkingConfig`. Unsupported effort values are rejected rather than remapped. `"none"` and `"minimal"` do not disable reasoning and are rejected. |
| Hybrid reasoning | This model supports adaptive thinking for deeper reasoning, and thinking can be disabled for faster responses. | `databricks-claude-haiku-5-5` | Use the following parameters with the Anthropic Messages API:   - `thinking`: Set `type` to `adaptive` to use reasoning or `disabled` to disable it. - `output_config.effort`: Accepts `low`, `medium`, or `high`. Databricks sets the default to `medium` when you omit this parameter. Other values, including `none`, `xhigh`, and `max`, are rejected. |
| Reasoning only | This model uses adaptive thinking for every request, and reasoning cannot be disabled. | `databricks-claude-opus-5-5` | Use the following parameters with the Anthropic Messages API:   - `thinking`: Set `type` to `adaptive`. Disabled thinking and manual `budget_tokens` values are rejected. - `output_config.effort`: Accepts `low`, `medium`, `high`, `xhigh`, or `max`. Databricks sets the default to `medium` when you omit this parameter. Other values, including `none` and `disabled`, are rejected. |
| Reasoning only | This model always uses adaptive thinking, and reasoning cannot be disabled. | `databricks-claude-fable-5-1` | Use the following parameters with the Anthropic Messages API:   - `thinking`: Set `type` to `adaptive`. - `output_config.effort`: Accepts `low`, `medium`, `high`, `xhigh`, or `max`. Databricks does not set a default; Anthropic uses `high` when you omit this parameter. Other values, including `none`, are rejected. |
| Hybrid reasoning | Supports both fast, instant replies and deeper reasoning when needed. | - Claude models like `databricks-claude-sonnet-4-6`, `databricks-claude-sonnet-4-5`, `databricks-claude-opus-5`, `databricks-claude-opus-4-8`, `databricks-claude-opus-4-7`, `databricks-claude-opus-4-6`, `databricks-claude-opus-4-5`, and `databricks-claude-opus-4-1`. - `databricks-deepseek-v4-1-flash` | Parameters vary by model:   - For Claude models, use `thinking` and `budget_tokens`. The `budget_tokens` parameter controls how many tokens the model can use for internal thought. Higher budgets can improve quality for complex tasks, but usage above 32K may vary. `budget_tokens` must be less than `max_tokens`. - For DeepSeek V4.1 Flash, `reasoning_effort` accepts `"low"`, `"high"`, `"xhigh"`, or `"max"` (default). `"minimal"` maps to `"low"`, and `"medium"` maps to `"high"`. `"none"` or `"disabled"` disables reasoning. Other values are rejected. |
| Reasoning only | These models always use internal reasoning in their responses. | GPT OSS models like `databricks-gpt-oss-120b` and `databricks-gpt-oss-20b`. | Use the following parameter in your request:   - `reasoning_effort`: accepts values of `"low"`, `"medium"` (default), or `"high"`. Higher reasoning effort may result in more thoughtful and accurate responses but may increase latency and token usage. This parameter is only accepted by a limited set of models, including `databricks-gpt-oss-120b` and `databricks-gpt-oss-20b`. |
