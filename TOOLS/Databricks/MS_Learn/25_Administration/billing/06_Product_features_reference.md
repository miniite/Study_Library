---
id: "TOOLS/Databricks/MS_Learn/25_Administration/billing/06_Product_features_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Billable usage system table reference - Product features reference

[← Billing origin product reference](<05_Billing_origin_product_reference.md>) · [overview ↑](<_index.md>) · section 6/6 of [Billable usage system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Learn how the billable usage system table works so you can query and monitor usage in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `product_features` column is an object containing information about the specific product features used and includes the following key/value pairs:

| Field | Description |
| --- | --- |
| `jobs_tier` | Values include `LIGHT`, `CLASSIC`, or `null` |
| `sql_tier` | Values include `CLASSIC`, `PRO`, or `null` |
| `dlt_tier` | Values include `CORE`, `PRO`, `ADVANCED`, or `null` |
| `is_serverless` | Values include `true` or `false`, or `null` (value is `true` or `false` when you can choose between serverless and classic compute, otherwise it's `null`) |
| `is_photon` | Values include `true` or `false`, or `null` |
| `serving_type` | Values include `MODEL`, `GPU_MODEL`, `FOUNDATION_MODEL`, `FEATURE`, or `null` |
| `offering_type` | Values include `BATCH_INFERENCE` or `null` |
| `performance_target` | Indicates the [performance mode](<../../07_Data_Engineering/run_serverless_jobs/_index.md>) of the serverless job or pipeline. Values include `PERFORMANCE_OPTIMIZED`, `STANDARD`, or `null`. Non-serverless workloads have a `null` value. |
| `ai_runtime.compute_type` | Indicates the compute type for serverless GPU workloads or `null` |
| `model_serving.offering_type` | Indicates the offering type for model serving or `null` |
| `ai_gateway.feature_type` | Indicates the feature type for AI Gateway workloads or `null` |
| `serverless_gpu.workload_type` | Indicates the workload type for AI Runtime (serverless GPU) or `null` |
| `ai_functions.ai_function` | Indicates the AI function type or `null` |
| `networking.connectivity_type` | Values include `PUBLIC_IP` and `PRIVATE_IP` |
| `agent_bricks.problem_type` | Indicates the problem type for [Knowledge Assistant](<../../13_Develop_agents/knowledge_assistant/_index.md>) workloads. Values include `AGENT_BRICKS_KNOWLEDGE_ASSISTANT` or `null`. |
| `agent_bricks.workload_type` | Indicates the workload type for [Knowledge Assistant](<../../13_Develop_agents/knowledge_assistant/_index.md>) . Values include `AGENT_BRICKS_REAL_TIME_INFERENCE` or `null` |
