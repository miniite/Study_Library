---
id: "TOOLS/Databricks/MS_Learn/25_Administration/billing/02_Usage_metadata_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Billable usage system table reference - Usage metadata reference

[← Record availability + Billable usage table schema](<01_Record_availability_Billable_usage.md>) · [Identity metadata reference →](<03_Identity_metadata_reference.md>) · section 2/6 of [Billable usage system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/6)** - Learn how the billable usage system table works so you can query and monitor usage in your Azure Databricks account.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/billing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The values in `usage_metadata` are all strings that tell you about the workspace objects and resources involved in the usage record.

Only a subset of these values is populated in any given usage record, depending on the compute type and features used. The third column in the table shows which usage types populate each value.

| Value | Description | Populated for (otherwise `null`) |
| --- | --- | --- |
| `cluster_id` | ID of the cluster associated with the usage record | Non-serverless compute usage, including notebooks, jobs, Lakeflow pipelines, and legacy model serving |
| `job_id` | ID of the job associated with the usage record | Serverless jobs and jobs run on job compute (does not populate for jobs run on all-purpose compute) |
| `warehouse_id` | ID of the SQL warehouse associated with the usage record | Workloads run on a SQL warehouse |
| `instance_pool_id` | ID of the instance pool associated with the usage record | Non-serverless compute usage from pools, including notebooks, jobs, Lakeflow pipelines, and legacy model serving |
| `node_type` | The compute instance type. This field does not distinguish between driver and worker nodes. See [Node type](#node-type). | Non-serverless compute usage, including notebooks, jobs, Lakeflow pipelines, and all SQL warehouses |
| `job_run_id` | ID of the job run associated with the usage record | Serverless jobs and jobs run on job compute (does not populate for jobs run on all-purpose compute) |
| `notebook_id` | ID of the notebook associated with the usage | Serverless notebooks |
| `dlt_pipeline_id` | ID of the pipeline associated with the usage record | Lakeflow pipelines and features that use Lakeflow pipelines, such as materialized views, online tables, AI Search indexing, and Lakeflow Connect |
| `endpoint_name` | The name of the model serving endpoint or AI Search endpoint associated with the usage record | Model serving and AI Search |
| `endpoint_id` | ID of the model serving endpoint or AI Search endpoint associated with the usage record | Model serving and AI Search |
| `dlt_update_id` | ID of the pipeline update associated with the usage record | Lakeflow pipelines and features that use Lakeflow pipelines, such as materialized views, online tables, AI Search indexing, and Lakeflow Connect |
| `dlt_maintenance_id` | ID of the pipeline maintenance tasks associated with the usage record | Lakeflow pipelines and features that use Lakeflow pipelines, such as materialized views, online tables, AI Search indexing, and Lakeflow Connect |
| `metastore_id` | This value is not populated in Azure Databricks | Always `null` |
| `run_name` | Unique user-facing name of the Foundation Model Fine-tuning run associated with the usage record | Foundation Model Fine-tuning |
| `job_name` | User-given name of the job associated with the usage record | Jobs run on serverless compute |
| `notebook_path` | Workspace storage path of the notebook associated with the usage | Notebooks run on serverless compute |
| `central_clean_room_id` | ID of the central clean room associated with the usage record | Clean Rooms |
| `source_region` | Region where billed traffic originated. Only returns a value for networking-related usage. | [Networking](https://www.databricks.com/product/pricing/data-transfer-connectivity) |
| `destination_region` | Region where billed traffic was received. Only returns a value for networking-related usage. | [Networking](https://www.databricks.com/product/pricing/data-transfer-connectivity) |
| `recipient_id` | ID of the OpenSharing recipient associated with the usage record | Networking: data egress back to OpenSharing recipients through OpenSharing SecureConnect |
| `associated_product` | The product that triggered the usage. For example, a NETWORKING charge can be triggered by a DATABASE connection. This field is only populated when the usage is fully attributable to an upstream source product. | Networking |
| `networking_client` | The client that incurred the networking usage. Can be `SERVERLESS_WORKLOAD` or `EXTERNAL_CLIENT` | Networking |
| `app_id` | ID of the app associated with the usage record | Databricks Apps |
| `app_name` | User-given name of the app associated with the usage record | Databricks Apps |
| `private_endpoint_name` | Name of the applicable private endpoint deployed with serverless compute | [Serverless networking](https://www.databricks.com/product/pricing/data-transfer-connectivity) |
| `budget_policy_id` | Deprecated. Use `usage_policy_id` instead. ID of the serverless usage policy attached to the workload. | Serverless compute usage, including notebooks, jobs, Lakeflow pipelines, and model serving endpoints |
| `storage_api_type` | The type of operation performed on default storage. Possible values are `TIER_1` (PUT, COPY, POST, LIST) and `TIER_2` (other operations) | [Default storage](<../default_storage.md>) |
| `ai_runtime_workload_id` | ID of the serverless GPU workload associated with the usage record | [AI Runtime](<../../15_Machine_learning/ai_runtime.md>) workloads |
| `uc_table_catalog` | The Unity Catalog catalog name associated with the usage record | [Materialized views](<../../09_Data_warehousing/materialized/_index.md>) |
| `uc_table_schema` | The Unity Catalog schema name associated with the usage record | [Materialized views](<../../09_Data_warehousing/materialized/_index.md>) |
| `uc_table_name` | The Unity Catalog table name associated with the usage record | [Materialized views](<../../09_Data_warehousing/materialized/_index.md>) |
| `database_instance_id` | ID of the database instance associated with the usage record | Lakebase database instances |
| `sharing_materialization_id` | ID of the sharing materialization associated with the usage record | View sharing, materialized views, and streaming tables using OpenSharing |
| `usage_policy_id` | ID of the serverless usage policy associated with the usage record | Serverless usage policies |
| `agent_bricks_id` | ID of the Agent Bricks workload associated with the usage record | [Knowledge Assistant](<../../13_Develop_agents/knowledge_assistant/_index.md>) [Supervisor Agent](<../../13_Develop_agents/multi_agent_supervisor/_index.md>) workloads |
| `base_environment_id` | ID of the [base environment](<../base_environment/_index.md>) associated with the usage | Usage from building or refreshing a workspace's serverless base environment. Populated when `billing_origin_product` is `BASE_ENVIRONMENTS`. |
| `schema_id` | ID of the schema associated with the usage record | [Anomaly detection](<../../27_Unity_Catalog/anomaly_detection/_index.md>) |
| `table_id` | ID of the table associated with the usage record | [Data profiling](<../../27_Unity_Catalog/data_profiling/_index.md>) |
| `catalog_id` | ID of the Unity Catalog catalog associated with the default storage usage | [Default storage](<../default_storage.md>) |

### Node type

When a classic compute resource's driver and workers use the same instance type, their usage is combined into a single record. When the compute's driver and worker nodes use different instance types, their usage appears as separate records: one for the driver's instance type and one for the worker's.

To attribute usage to a specific node role, you can cross-reference `usage_metadata.cluster_id` in the usage table with data from the [compute system tables](<../compute/_index.md>). The `system.compute.clusters` table records each cluster's `driver_node_type` and `worker_node_type`, and the `system.compute.node_timeline` table includes a `driver` boolean column that identifies each node's role.
