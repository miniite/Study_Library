---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/12_Other_objects_Origin_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - Origin object

[← Other objects - MaintenanceType object](<11_Other_objects_MaintenanceType_obje.md>) · [Other objects - PlanNotDeterministicSubType object →](<13_Other_objects_PlanNotDeterministic.md>) · section 12/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 12/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Where the event originated.

| Field | Description |
| --- | --- |
| `cloud` | The cloud provider. The possible values are:   - AWS - Azure - GCP |
| `region` | The cloud region. |
| `org_id` | The org id or workspace ID of the user. Unique within a cloud. Useful to identify the workspace, or to join with other tables, such as system billing tables. |
| `pipeline_id` | The id of the pipeline. A unique identifier for the pipeline. Useful to identify the pipeline, or to join with other tables, such as system billing tables. |
| `pipeline_type` | The type of the pipeline to show where the pipeline was created. The possible values are:   - `WORKSPACE`: A Lakeflow pipeline that you author directly (an ETL pipeline). See [Spark Declarative Pipelines on Lakeflow](<../ldp.md>). - `DBSQL`: A standalone pipeline. See [Standalone materialized views and streaming tables](<../../09_Data_warehousing/mv_st.md>). - `MANAGED_INGESTION`: A Lakeflow Connect managed ingestion pipeline. See [Lakeflow Connect connector concepts](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/). - `DATABASE_TABLE_SYNC`: A pipeline that syncs a table to a Lakebase database. - `BRICKSTORE`: A pipeline to update an online table for real-time feature serving. Online tables are legacy. - `BRICKINDEX`: A pipeline to update a vector database. See [Databricks AI Search](<../../13_Develop_agents/ai_search/_index.md>). |
| `pipeline_name` | The name of the pipeline. |
| `cluster_id` | The id of the cluster where an execution happens. Globally unique. |
| `update_id` | The id of a single execution of the pipeline. This is equivalent to run ID. |
| `table_name` | The name of the (Delta) table being written to. |
| `dataset_name` | The fully qualified name of a dataset. |
| `sink_name` | The name of a sink. |
| `flow_id` | The id of the flow. It tracks the state of the flow being used across multiple updates. As long as the `flow_id` is the same, the flow is incrementally refreshing. The `flow_id` changes when the materialized view full refreshes, the checkpoint resets, or a full recomputation occurs within the materialized view. |
| `flow_name` | The name of the flow. |
| `batch_id` | The id of a microbatch. Unique within a flow. |
| `request_id` | The id of the request that caused an update. |
