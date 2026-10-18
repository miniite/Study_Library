---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_query/01_Requirements_Best_practices"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Use ai_query - Requirements + Best practices

[← overview](<_index.md>) · [Supported models →](<02_Supported_models.md>) · section 1/4 of [Use ai_query](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to use ai\_query, the general-purpose AI Function that queries any supported model directly from SQL or Python on Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-query); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Requirements

- This function is not available on Classic SQL warehouses.
- Databricks Runtime 15.4 LTS or above is required. Databricks Runtime 18.2 or above is recommended for the best performance and access to the latest features.

## When to use `ai_query`

Databricks recommends starting with a [task-specific AI Function](<../ai_functions/_index.md>) when one matches your objective. Use `ai_query` when a task-specific function doesn't meet your needs. For example, when you need to:

- Control the prompt, model parameters, or output format more precisely
- Query a custom, fine-tuned, or external model
- Need flexibility to further optimize for throughput or quality

![Decision tree for task-specific AI functions and ai_query](<../../_media/ai_function_decision_tree_45c003_a9aebd.svg>)

- **Use Databricks-hosted models.** Use `system.ai` model services instead of provisioned throughput endpoints. These model services are fully managed and scale automatically without provisioning or configuration.
- **Select a model optimized for batch inference.** Databricks optimizes specific models for high-throughput batch workloads. Using a non-optimized model can result in reduced throughput and longer job completion times. See  [Supported models](#supported-models) for the full list of batch-optimized models.
- **Submit your full dataset in a single query.** AI Functions automatically handle parallelization, retries, and scaling. Manually splitting data into small batches can reduce throughput.
- **Set `failOnError` to `false` for large workloads.** This allows the job to complete and return error messages for failed rows, so you retain successful results without reprocessing the entire dataset.

## Unity Gateway governance

`ai_query` requests to `system.ai` model services (for example, `system.ai.gpt-5-4`) are automatically routed through [Unity Gateway](<../../28_AI_governance/ai_gateway.md>). Model services that you create in Unity Gateway are not yet supported. Only a subset of Unity Gateway features applies to routed requests:

- **Supported**: [usage tracking](<../../12_Unity_Gateway/usage_tracking/_index.md>), [budget](<../../12_Unity_Gateway/budgets.md>) integration (including hard spend caps), and permission checks on the model service.
- **Not supported**: guardrails (service policies), inference tables, tracing tables, rate limits, fallbacks, and external model providers.

See [Query endpoints with `ai_query`](<../../12_Unity_Gateway/query_model_services.md#ai-query>) for details.
