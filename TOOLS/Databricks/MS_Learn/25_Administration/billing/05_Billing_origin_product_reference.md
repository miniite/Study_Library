---
id: "TOOLS/Databricks/MS_Learn/25_Administration/billing/05_Billing_origin_product_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Billable usage system table reference - Billing origin product reference

[← Record type reference](<04_Record_type_reference.md>) · [Product features reference →](<06_Product_features_reference.md>) · section 5/6 of [Billable usage system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/6)** - Learn how the billable usage system table works so you can query and monitor usage in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Some Databricks products are billed under the same shared SKU. For example, data quality monitoring, predictive optimization, and serverless workflows are all billed under the same serverless jobs SKU.

To help you differentiate usage, the `billing_origin_product` and `product_features` columns provide more insight into the specific product and features associated with the usage.

The `billing_origin_product` column shows the Databricks product associated with the usage record. The values include:

| Value | Description |
| --- | --- |
| `JOBS` | Costs associated with [Lakeflow Jobs](<../../07_Data_Engineering/jobs.md>) workloads |
| `DLT` | Costs associated with [Lakeflow pipelines](<../../07_Data_Engineering/ldp.md>) workloads |
| `SQL` | Costs associated with [Databricks SQL](<../../09_Data_warehousing/sql.md>), including workloads run on SQL warehouses and materialized views |
| `ALL_PURPOSE` | Costs associated with [classic all-purpose compute](<../../18_Compute/use_compute.md>) |
| `MODEL_SERVING` | Costs associated with [Model Serving](<../../15_Machine_learning/model_serving/_index.md>) |
| `INTERACTIVE` | Costs associated with [serverless interactive workloads](<../../18_Compute/notebooks.md>) |
| `DEFAULT_STORAGE` | Costs associated with [default storage](<../default_storage.md>) |
| `VECTOR_SEARCH` | Costs associated with [AI Search](<../../13_Develop_agents/ai_search/_index.md>) |
| `LAKEHOUSE_MONITORING` | Costs associated with [Data Quality Monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>) |
| `PREDICTIVE_OPTIMIZATION` | Costs associated with [predictive optimization](<../../21_Tables/predictive_optimization/_index.md>) |
| `ONLINE_TABLES` | Costs associated with online tables (Legacy) |
| `FOUNDATION_MODEL_TRAINING` | Costs associated with [Foundation Model Fine-tuning](<../../15_Machine_learning/foundation_model_training.md>) |
| `AGENT_EVALUATION` | Costs associated with [agent evaluation](<../../13_Develop_agents/eval_monitor.md>) |
| `FINE_GRAINED_ACCESS_CONTROL` | Serverless usage from [fine-grained access control on dedicated compute](<../../18_Compute/single_user_fgac/_index.md>) |
| `EXTERNAL_COMPATIBILITY` | Serverless usage from [cross-engine ABAC](<../../06_Data_guides/cross_engine_abac.md>) |
| `BASE_ENVIRONMENTS` | Usage associated with building or refreshing a workspace's [serverless base environment](<../base_environment/_index.md>) |
| `DATA_CLASSIFICATION` | Costs associated with [data classification](<../../27_Unity_Catalog/data_classification/_index.md>) operations |
| `DATA_QUALITY_MONITORING` | Costs associated with [data quality monitoring](<../../27_Unity_Catalog/data_quality_monitoring.md>), including anomaly detection and data profiling |
| `DATA_SHARING` | Costs associated with [OpenSharing](<../../10_Data_sharing/opensharing/_index.md>) |
| `AI_GATEWAY` | Costs associated with [AI Gateway](<../../12_Unity_Gateway/external_models/_index.md>) usage |
| `AI_RUNTIME` | Costs associated with serverless GPU workloads |
| `NETWORKING` | Costs associated with connecting serverless compute to your resources through private endpoints, and with egress back to clients for performance-intensive products. For serverless private endpoint usage, `workspace_id` is `null`, `usage_unit` is `hour`, and `networking.connectivity_type` is `PRIVATE_IP`. |
| `APPS` | Costs associated with building and running [Databricks Apps](<../../19_Apps/databricks_apps.md>) |
| `DATABASE` | Costs associated with [Lakebase Provisioned database instances](<../../08_Lakebase_Postgres/instances.md>), the original version of Lakebase. |
| `LAKEBASE` | Costs associated with [Lakebase](<../../08_Lakebase_Postgres/projects.md>), the current version of Lakebase. |
| `AI_FUNCTIONS` | Costs associated with [AI Functions](<../../13_Develop_agents/ai_functions/_index.md>) usage. This product records usage for [AI\_PARSE\_DOCUMENT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_parse_document), [AI\_EXTRACT](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_extract), [AI\_CLASSIFY](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/ai_classify). |
| `AGENT_BRICKS` | Costs associated with [Knowledge Assistant](<../../13_Develop_agents/knowledge_assistant/_index.md>) [Supervisor Agent](<../../13_Develop_agents/multi_agent_supervisor/_index.md>) workloads |
| `CLEAN_ROOM` | Costs associated with [Clean Rooms](<../../10_Data_sharing/clean_rooms/_index.md>) workloads |
| `LAKEFLOW_CONNECT` | Costs associated with [Lakeflow Connect](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/) managed connectors |
| `GENIE` | Costs associated with pay-as-you-go [AI/BI Genie](<../../11_Genie/genie_one/_index.md>) usage |
| `FEATURE_STORE` | Costs associated with [Feature Store](<../../15_Machine_learning/feature_store/_index.md>) |
| `SUPERVISOR_AGENT` | Costs associated with [Supervisor Agent](<../../13_Develop_agents/multi_agent_supervisor/_index.md>) workloads |
| `LAKEHOUSE_REAL_TIME` | Costs associated with [Lakehouse Real-Time](<../../18_Compute/real_time/_index.md>) |
| `DISASTER_RECOVERY` | Costs associated with [Disaster Recovery](<../managed_disaster_recovery/_index.md>) data replication |
