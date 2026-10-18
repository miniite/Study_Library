---
id: "TOOLS/Databricks/MS_Learn/13_Develop_agents/ai_functions/04_View_costs_for_AI_Function_workloa"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/13_Develop_agents"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Transform unstructured data using AI Functions - View costs for AI Function workloads

[← Use AI Functions in production workflows](<03_Use_AI_Functions_in_production_wor.md>) · [overview ↑](<_index.md>) · section 4/4 of [Transform unstructured data using AI Functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Learn about Azure Databricks AI Functions, built-in SQL functions that allow you to access and serve large language models (LLMs) directly from SQL or Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions](https://learn.microsoft.com/en-us/azure/databricks/large-language-models/ai-functions); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The compute that runs your query is always billed, for example a SQL warehouse or job cluster. Whether there is an additional model inference cost depends on the function:

- **Task-specific functions** (for example, `ai_classify`, `ai_summarize`, `ai_translate`) run inference on Databricks-managed serverless GPU infrastructure through [Model Serving](<../../15_Machine_learning/model_serving/_index.md>). You don't provision this infrastructure, but it is billed in addition to your query compute.
- **`ai_query`** is billed for the [Model Serving endpoint](<../../15_Machine_learning/model_serving/_index.md>) you specify. Databricks-hosted foundation model endpoints are billed like the task-specific functions; custom model and provisioned throughput endpoints run on their own dedicated serving compute and are billed accordingly.
- **`ai_forecast`**, **`ai_detect_anomalies`**, **`ai_predict_class`**, **`ai_predict_value`**, and **`ai_top_drivers`** run entirely on the compute you submit them from, with no separate inference cost.
- **`vector_search`** queries your [AI Search](<../ai_search/_index.md>) index through the Databricks-managed AI Search service.

AI Function costs are recorded as part of the `MODEL_SERVING` product under the `BATCH_INFERENCE` offering type. See  [View costs for batch inference workloads](<_index.md>) for an example query.

Note

For `ai_parse_document`, `ai_extract`, and `ai_classify` costs are recorded as part of the `AI_FUNCTIONS` product. See  [View costs for `ai_parse_document` runs](<_index.md>) for an example query.

### View costs for batch inference workloads

The following examples show how to filter batch inference workloads based on job, compute, SQL warehouses, and Lakeflow pipelines.

See [Monitor model serving costs](<../../25_Administration/model_serving_cost.md>) for general examples on how to view costs for your batch inference workloads that use AI Functions.

#### Jobs

The following query shows which jobs are being used for batch inference using the `system.workflow.jobs` systems table. See [Monitor job costs & performance with system tables](<../../25_Administration/jobs_cost/_index.md>).

```sql
SELECT *
FROM system.billing.usage u
  JOIN system.workflow.jobs x
    ON u.workspace_id = x.workspace_id
    AND u.usage_metadata.job_id = x.job_id
  WHERE u.usage_metadata.workspace_id = <workspace_id>
    AND u.billing_origin_product = "MODEL_SERVING"
    AND u.product_features.model_serving.offering_type = "BATCH_INFERENCE";
```

#### Compute

The following shows which clusters are being used for batch inference using the `system.compute.clusters` systems table.

```sql
SELECT *
FROM system.billing.usage u
  JOIN system.compute.clusters x
    ON u.workspace_id = x.workspace_id
    AND u.usage_metadata.cluster_id = x.cluster_id
  WHERE u.usage_metadata.workspace_id = <workspace_id>
    AND u.billing_origin_product = "MODEL_SERVING"
    AND u.product_features.model_serving.offering_type = "BATCH_INFERENCE";
```

#### Lakeflow Spark Declarative Pipelines

The following shows which Lakeflow pipelines are being used for batch inference using the `system.lakeflow.pipelines` systems table.

```sql
SELECT *
FROM system.billing.usage u
  JOIN system.lakeflow.pipelines x
    ON u.workspace_id = x.workspace_id
    AND u.usage_metadata.dlt_pipeline_id = x.pipeline_id
  WHERE u.usage_metadata.workspace_id = <workspace_id>
    AND u.billing_origin_product = "MODEL_SERVING"
    AND u.product_features.model_serving.offering_type = "BATCH_INFERENCE";
```

#### SQL warehouse

The following shows which SQL warehouses are being used for batch inference using the `system.compute.warehouses` systems table.

```sql
SELECT *
FROM system.billing.usage u
  JOIN system.compute.clusters x
    ON u.workspace_id = x.workspace_id
    AND u.usage_metadata.cluster_id = x.cluster_id
  WHERE u.workspace_id = <workspace_id>
    AND u.billing_origin_product = "MODEL_SERVING"
    AND u.product_features.model_serving.offering_type = "BATCH_INFERENCE";
```

### View costs for `ai_parse_document` runs

The following example shows how to query billing system tables to view costs for `ai_parse_document` runs.

```sql
SELECT *
FROM system.billing.usage u
WHERE u.workspace_id = <workspace_id>
  AND u.billing_origin_product = "AI_FUNCTIONS"
  AND u.product_features.ai_functions.ai_function = "AI_PARSE_DOCUMENT";
```
