---
id: "TOOLS/Databricks/MS_Learn/25_Administration/serverless_billing/01_Additional_features_billed_as_serv"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Monitor the cost of serverless compute - Additional features billed as serverless

[← overview](<_index.md>) · [Find a job or notebook in the UI →](<02_Find_a_job_or_notebook_in_the_UI.md>) · section 1/4 of [Monitor the cost of serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn how to analyze the billable usage system to monitor the cost of serverless compute.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/serverless-billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

There are multiple Azure Databricks features that leverage serverless compute in the background but don't require your account to be enabled for serverless compute for notebooks, workflows, and Lakeflow pipelines.

The following features are billed under the serverless jobs SKU:

- [Data quality monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>): Logged in the billing table with a `billing_origin_product` value of `LAKEHOUSE_MONITORING`.
- [Predictive Optimization](<../../21_Tables/predictive_optimization/_index.md>): Logged in the billing table with a `billing_origin_product` value of `PREDICTIVE_OPTIMIZATION`.
- [Materialized views in Databricks SQL](<../../09_Data_warehousing/materialized/_index.md>): When you create a materialized view in a SQL warehouse, a serverless pipeline is created to process refreshes. You can view billing records for materialized view by querying records where `billing_origin_product = 'SQL'` and `usage_metadata.dlt_pipeline_id IS NOT NULL`.
- [Fine-grained access control on dedicated compute](<../../18_Compute/single_user_fgac/_index.md>): Identifiable by having a `billing_origin_product` value of `FINE_GRAINED_ACCESS_CONTROL`.
- [Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/): Managed connector ingestion is logged with a `billing_origin_product` value of `LAKEFLOW_CONNECT`.
- [AI Search](<../../13_Develop_agents/ai_search/_index.md>): Logged with a `billing_origin_product` value of `VECTOR_SEARCH`.

- [Clean rooms](<../../10_Data_sharing/clean_rooms/_index.md>): The specific clean room related to the usage is logged under `usage_metadata.central_clean_room_id`.
- Online tables (legacy): Logged with a `billing_origin_product` value of `ONLINE_TABLES`.

## Use budgets to monitor spending

Account admins can set up budgets to group costs and set up alerts. See [Create and monitor budgets](<../budgets/_index.md>).

## Import a usage dashboard

Account admins can import cost management dashboards to any Unity Catalog-enabled workspace in their account. See [Import a usage dashboard](<../usage_533a61.md#dashboard>).
