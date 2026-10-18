---
id: "TOOLS/Databricks/MS_Learn/25_Administration/system_tables/01_What_are_system_tables_Which_syste"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# System tables reference - What are system tables? + Which system tables are available?

[← overview](<_index.md>) · [System tables relationships →](<02_System_tables_relationships.md>) · section 1/5 of [System tables reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn about Azure Databricks system tables for monitoring costs, auditing activity, tracking compute, and observing data and AI workloads.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## What are system tables?

System tables are an Azure Databricks-hosted analytical store of your account's operational data found in the `system` catalog. System tables can be used for historical observability across your account.

Note

The information schema tables (`system.information_schema`) work differently from other system tables. See [Information schema](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-information-schema).

## Requirements

- To access system tables, your workspace must be enabled for Unity Catalog. For more information, see [Enable system tables](#enable).

- See [Feature region support](https://learn.microsoft.com/en-us/azure/databricks/resources/feature-region-support#system-tables-azure) for system tables region availability.

Currently, Azure Databricks hosts the following system tables:

| Table | Description | Supports streaming | Free retention period | Includes global or regional data |
| --- | --- | --- | --- | --- |
| [Alert configuration](<../alerts/_index.md>) (Public Preview) | A slow-changing dimension table that captures the configuration of every alert over time. **Table path**: `system.alert.alerts` | No | 365 days | Regional |
| [Alert evaluation history](<../alerts/_index.md>) (Public Preview) | Records one row for each alert evaluation, including the evaluated state and notification delivery status. **Table path**: `system.alert.alert_evaluation_history` | No | 365 days | Regional |
| [Audit logs](<../audit_logs.md>) (Public Preview) | Includes records for all audit events from workspaces in your region. For a list of available audit events, see [Diagnostic log reference](<../audit_logs_05dc40/_index.md>). **Table path**: `system.access.audit` | Yes | 365 days | Regional for workspace-level events. Global for account-level events. |
| [Billable usage](<../billing/_index.md>) | Includes records for all billable usage across your account. **Table path**: `system.billing.usage` | Yes | 365 days | Global |
| [Clean room events](<../clean_rooms/_index.md>) (Public Preview) | Captures events related to clean rooms. **Table path**: `system.access.clean_room_events` | Yes | 365 days | Regional |
| [Clusters](<../compute/_index.md>) | A slow-changing dimension table that contains the full history of compute configurations over time for any cluster. | Yes | 365 days | Regional |
| [Column lineage](<../lineage/_index.md>) | Includes a record for each read or write event on a Unity Catalog column (but does not include events that do not have a source). **Table path**: `system.access.column_lineage` | Yes | 365 days | Regional |
| [Data classification results](<../data_classification.md>) (Public Preview) | Stores column-level detections of sensitive data classes across enabled catalogs in your metastore. **Table path**: `system.data_classification.results` | No | 13 months | Regional |
| [Data quality monitoring results](<../data_quality_monitoring.md>) (Public Preview) | Stores results of data quality monitoring checks (freshness, completeness) and incident information, including downstream impact, across enabled tables in your metastore. **Table path**: `system.data_quality_monitoring.table_results` | No | 13 months | Regional |
| [Governed tags](<../governed_tags.md>) (Beta) | Contains versioned records for all governed tag definitions in your account, including customer-created and system-generated tags. **Table path**: `system.tags.governed_tags` | No | 365 days | Global |
| [Genie Code events](<../assistant.md>) (Public Preview) | Tracks user messages sent to the Genie Code. **Table path**: `system.access.assistant_events` | No | 365 days | Regional |
| [Unity Gateway usage](<../../12_Unity_Gateway/usage_tracking/_index.md>) (Public Preview) | Captures request and response details for Unity Gateway model services including token usage, latency, performance metrics, and routing information. **Table path**: `system.ai_gateway.usage` | Yes | 365 days | Regional |
| [Unity Gateway external model spend](<../../12_Unity_Gateway/cost_observability/02_External_models.md#external-models>) (Beta) | Records estimated USD spend for requests routed to external models through model provider services. **Table path**: `system.ai_gateway.external_model_spend` | No | 365 days | Regional |
| [Lakebase observability](<../lakebase.md>) (Beta) | Captures Lakebase Postgres observability telemetry, such as session history, query plans, wait events, and schema-change history, across the tables in the `system.lakebase` schema. **Table path**: `system.lakebase.*` | No | 7 days | Regional |
| [OpenSharing data materialization events](<../materialization.md>) | Captures data materialization events created from view, materialized view, and streaming table sharing. **Table path**: `system.sharing.materialization_history` | Yes | 365 days | Regional for workspace-level events. |
| [Instance events](<../compute/_index.md>) (Public Preview) | Captures state transitions of classic compute instances. **Table path**: `system.compute.instance_events` | Yes | 365 days | Regional |
| [Instance pools](<../compute/_index.md>) (Public Preview) | A slow-changing dimension table that contains the full history of instance pool configurations over time. **Table path**: `system.compute.instance_pools` | Yes | 365 days | Regional |
| [Job run timeline](<../jobs/_index.md>) | Tracks the start and end times of job runs. **Table path**: `system.lakeflow.job_run_timeline` | Yes | 365 days | Regional |
| [Job task timeline](<../jobs/_index.md>) | Tracks the start and end times and compute resources used for job task runs. **Table path**: `system.lakeflow.job_task_run_timeline` | Yes | 365 days | Regional |
| [Job tasks](<../jobs/_index.md>) | Tracks all job tasks that run in the account. **Table path**: `system.lakeflow.job_tasks` | Yes | 365 days | Regional |
| [Jobs](<../jobs/_index.md>) | Tracks all jobs created in the account. **Table path**: `system.lakeflow.jobs` | Yes | 365 days | Regional |
| [Marketplace funnel events](<../marketplace.md#funnel>) (Public Preview) | Includes consumer impression and funnel data for your listings. **Table path**: `system.marketplace.listing_funnel_events` | Yes | 365 days | Regional |
| [Marketplace listing access](<../marketplace.md#access>) (Public Preview) | Includes consumer info for completed *request data* or *get data* events on your listings. **Table path**: `system.marketplace.listing_access_events` | Yes | 365 days | Regional |
| [MLflow tracking experiment metadata](<../mlflow/_index.md>) (Public Preview) | Each row represents an experiment created in the Databricks-managed MLflow system. **Table path**: `system.mlflow.experiments_latest` | Yes | 180 days | Regional |
| [MLflow tracking run metadata](<../mlflow/_index.md>) (Public Preview) | Each row represents a run created in the Databricks-managed MLflow system. **Table path**: `system.mlflow.runs_latest` | Yes | 180 days | Regional |
| [MLflow tracking run metrics](<../mlflow/_index.md>) (Public Preview) | Holds the timeseries metrics logged to MLflow associated with a given model training, evaluation, or agent development. **Table path**: `system.mlflow.run_metrics_history` | Yes | 180 days | Regional |
| [Model serving endpoint data](<../../12_Unity_Gateway/configure_ai_gateway_endpoints/_index.md>) (Public Preview) | A slow-changing dimension table that stores metadata for each served foundation model in a model serving endpoint. **Table path**: `system.serving.served_entities` | Yes | 365 days | Regional |
| [Model serving endpoint usage](<../../12_Unity_Gateway/configure_ai_gateway_endpoints/_index.md>) (Public Preview) | Captures token counts for each request to a model serving endpoint and its responses. To capture the endpoint usage in this table, you must [enable usage tracking on your serving endpoint](<../../12_Unity_Gateway/configure_ai_gateway_endpoints/_index.md>). **Table path**: `system.serving.endpoint_usage` | Yes | 90 days | Regional |
| [Network access events (Inbound)](<../network.md#inbound>) (Public Preview) | A table that records an event for every time inbound access to a workspace is denied by an ingress policy. **Table path**: `system.access.inbound_network` | Yes | 30 days | Regional |
| [Network access events (Outbound)](<../network.md#outbound>) (Public Preview) | A table that records an event every time outbound internet access is denied from your account. **Table path**: `system.access.outbound_network` | Yes | 365 days | Regional |
| [Node timeline](<../compute/_index.md>) | Captures the utilization metrics of your all-purpose and jobs compute resources. **Table path**: `system.compute.node_timeline` | Yes | 90 days | Regional |
| [Node types](<../compute/_index.md>) | Captures the currently available node types with their basic hardware information. **Table path**: `system.compute.node_types` | No | Indefinite | Regional |
| [Pipeline events](<../pipeline_events/_index.md>) (Beta) | Records event log entries for Lakeflow pipelines in your region: lifecycle transitions, flow progress, data quality metrics, and errors. **Table path**: `system.lakeflow_pipeline_events_preview.pipeline_events` | Yes | 365 days | Regional |
| [Pipeline update timeline](<../jobs/_index.md>) | Tracks the start and end times and compute resources used for pipeline updates. **Table path**: `system.lakeflow.pipeline_update_timeline` | Yes | 365 days | Regional |
| [Pipelines](<../jobs/_index.md>) | Tracks all pipelines created in the account. **Table path**: `system.lakeflow.pipelines` | Yes | 365 days | Regional |
| [Automatic upgrades](<../automatic_upgrades.md>) (Public Preview) | Tracks the history of feature enablement operations performed by automatic upgrades on Unity Catalog managed tables. **Table path**: `system.storage.table_auto_upgrade_operations_history` | No | 180 days | Regional |
| [Predictive optimization](<../predictive_optimization/_index.md>) (Public Preview) | Tracks the operation history of the predictive optimization feature. **Table path**: `system.storage.predictive_optimization_operations_history` | No | 180 days | Regional |
| [Pricing](<../pricing.md>) | A historical log of SKU pricing. A record gets added each time there is a change to a SKU price. **Table path**: `system.billing.list_prices` | No | Indefinite | Global |
| [Query history](<../query_history/_index.md>) | Captures records for all queries run on SQL warehouses and serverless compute for [notebooks](<../../18_Compute/notebooks.md>) and [jobs](<../../07_Data_Engineering/run_serverless_jobs/_index.md>). **Table path**: `system.query.history` | No | 365 days | Regional |
| [Replication](<../replication.md>) | Tracks replication status for Azure Databricks managed disaster recovery (DR). **Table path**: `system.replication.states` | Yes | 365 days | Global |
| [SQL warehouse events](<../warehouse_events/_index.md>) | Captures events related to SQL warehouses. For example, starting, stopping, running, scaling up and down. **Table path**: `system.compute.warehouse_events` | Yes | 365 days | Regional |
| [SQL warehouses](<../warehouses.md>) | Contains the full history of configurations over time for any SQL warehouse. **Table path**: `system.compute.warehouses` | Yes | 365 days | Regional |
| [Table lineage](<../lineage/_index.md>) | Includes a record for each read or write event on a Unity Catalog table or path. **Table path**: `system.access.table_lineage` | Yes | 365 days | Regional |
| [Workspaces](<../workspaces.md>) (Public Preview) | The workspaces\_latest table is a slow-changing dimension table of metadata for all the workspaces in the account. **Table path**: `system.access.workspaces_latest` | No | Indefinite | Global |
| [Zerobus Ingest (Streams)](<../zerobus_ingest.md#zerobus-stream>) (Beta) | A table that stores all data related to stream events incurred by Zerobus Ingest usage. **Table path**: `system.lakeflow.zerobus_stream` | Yes | 365 days | Regional |
| [Zerobus Ingest (Ingestion)](<../zerobus_ingest.md#zerobus-ingest>) (Beta) | A table that stores all data related to records ingested using Zerobus Ingest. **Table path**: `system.lakeflow.zerobus_ingest` | Yes | 365 days | Regional |

System tables are free to use. You are only charged for the compute used to query them.

Note

You may see other system tables in your account, in addition to the ones listed above. Those tables are currently in Private Preview and are empty by default. If you are interested in using any of these tables, please reach out to your Databricks account team.
