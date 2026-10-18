---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/cost_management/03_Monitor_usage_and_costs"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Feature Store cost management - Monitor usage and costs

[← Attribute costs with tags and serverless usage policies](<02_Attribute_costs_with_tags_and_serv.md>) · [Cost optimization best practices →](<04_Cost_optimization_best_practices.md>) · section 3/4 of [Feature Store cost management](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Learn how Feature Store charges for materialization, feature serving, and online stores, and how to monitor and optimize those costs.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/feature-store/cost-management); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can monitor Feature Store costs using the billable usage system table, `system.billing.usage`. Materialization usage is identified by `billing_origin_product = 'FEATURE_STORE'`:

```sql
SELECT
  usage_date,
  usage_metadata.data_source,
  usage_metadata.operation,
  usage_metadata.job_id,
  usage_metadata.dlt_pipeline_id,
  identity_metadata.run_as,
  sum(usage_quantity) AS dbus,
  usage_unit
FROM system.billing.usage
WHERE billing_origin_product = 'FEATURE_STORE'
GROUP BY ALL;
```

Use `usage_metadata.data_source` and `operation` to break costs down by batch versus streaming. The `usage_metadata.job_id` and `usage_metadata.dlt_pipeline_id` fields identify the specific materialization job or pipeline that produced each cost row, so you can group by them for per-pipeline attribution.

The `custom_tags` column holds the tags you passed alongside the tags carried by the serverless usage policy, so you can group or filter by `custom_tags['<key>']` to attribute spend. For how policy tags reach the billing records, see  [Analyze serverless usage policy tags in the billing records](<../../25_Administration/budget_policies.md#analyze-policy-tags>).

Feature serving and online store costs are tracked separately:

- Feature serving endpoints appear under the Model Serving SKU. See [Monitor model serving costs](<../../25_Administration/model_serving_cost.md>).
- Online store compute appears under the Lakebase (database) serverless SKU.

For details on the billable usage table and how to query it, see [Billable usage system table reference](<../../25_Administration/billing/_index.md>).
