---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/02_The_details_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - The details object

[← PipelineEvent object](<01_PipelineEvent_object.md>) · [Details types →](<03_Details_types.md>) · section 2/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Each event has different `details` properties in the JSON object, based on the `event_type` of the event. This table lists the `event_type`, and the associated `details`. The `details` properties are described in the [Details types](#detailtypes) section.

| Details type by `event_type` | Description |
| --- | --- |
| `create_update` | Captures the complete configuration that is used to start a pipeline update. Includes any configuration set by Databricks. For details, see [Details for create\_update](#createupdatedetails). |
| `user_action` | Provides details on any user action on the pipeline (including creating a pipeline, as well as starting or canceling an update). For details, see [Details for user\_action event](#useractiondetails). |
| `runtime_details` | Provides details on the runtime used for the pipeline update. For details, see [Details for runtime\_details event](#runtimedetails). |
| `flow_progress` | Describes the lifecycle of a flow from starting, running, to completed or failed. For details, see [Details for flow\_progress event](#flowprogress). |
| `update_progress` | Describes the lifecycle of a pipeline update from starting, running, to completed, or failed. For details, see [Details for update\_progress event](#updateprogress). |
| `flow_definition` | Defines the schema and query plan for any transformations occurring in a given flow. Can be thought of as the edges of the Dataflow DAG. It can be used to calculate the lineage for each flow as well as to see the explained query plan. For details, see [Details for flow\_definition event](#flowdefinition). |
| `dataset_definition` | Defines a dataset, which is either the source or the destination for a given flow. For details, see [Details for dataset\_definition event](#datasetdefinition). |
| `sink_definition` | Defines a given sink. For details see [Details for sink\_definition event](#sinkdefinition). |
| `deprecation` | Lists features that are soon to be or currently deprecated that this pipeline uses. For examples of the values, see [Details enum for deprecation event](#deprecation). |
| `cluster_resources` | Includes information about cluster resources for pipelines that are running on classic compute. These metrics are only populated for classic compute pipelines. For details, see [Details for cluster\_resources event](#clusterresources). |
| `autoscale` | Includes information about autoscaling for pipelines that are running on classic compute. These metrics are only populated for classic compute pipelines. For details, see [Details for autoscale event](#autoscale). |
| `planning_information` | Represents planning information related to incremental and full refreshes for materialized view and REPLACE WHERE flows. Can be used to get more details on why a materialized view or REPLACE WHERE flow is fully recomputed. For details, see [Details for planning\_information event](#planninginformation). |
| `hook_progress` | An event to indicate the current status of a user hook during the pipeline run. Used for monitoring the status of event hooks, for example, to send to external observability products. For details, see [Details for hook\_progress event](#hookprogress). |
| `operation_progress` | Includes information about the progress of an operation. For details, see [Details for operation\_progress event](#operationprogress). |
| `stream_progress` | Includes information about the progress of a pipeline. For details, see [Details for stream\_progress event](#streamprogress). |
| `behavior_change_in_spark_connect` | Reports a code pattern detected by the [environment version](<../environment_versions.md>) compatibility scan that would behave differently or fail under an environment version. For details, see [Details for behavior\_change\_in\_spark\_connect event](#behaviorchangeinsparkconnect). |
