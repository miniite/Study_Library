---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/03_Details_types"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Details types

[← The details object](<02_The_details_object.md>) · [Other objects - AutoscaleInfo object →](<04_Other_objects_AutoscaleInfo_object.md>) · section 3/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following objects represent the `details` of a different event type in the `PipelineEvent` object.

### Details for create\_update

The details for the `create_update` event.

| Field | Description |
| --- | --- |
| `run_as` | The user ID that the update runs on behalf of. Typically this is either the owner of the pipeline or a service principal. |
| `cause` | The reason for the update. Typically either `JOB_TASK` if run from a job, or `USER_ACTION` when run interactively by a user. |

### Details for user\_action event

The details for the `user_action` event. Includes the following fields:

| Field | Description |
| --- | --- |
| `user_name` | The name of the user that triggered a pipeline update. |
| `user_id` | The ID of the user that triggered a pipeline update. This is not always the same as the `run_as` user, which could be a service principal or other user. |
| `action` | The action the user took, including `START` and `CREATE`. |

### Details for runtime\_details event

The details for the `runtime_details` event.

| Field | Description |
| --- | --- |
| `dbr_version` | The version of the Databricks Runtime. |
| `image_key` | The Databricks Runtime build used for the update. |
| `effective_environment_version` | The [environment version](<../environment_versions.md>) the pipeline ran with, whether you set it explicitly or Databricks selected it during [automatic migration](<../environment_versions.md#auto-migration>). Empty if the pipeline does not use an environment version. |

### Details for flow\_progress event

The details for a `flow_progress` event.

| Field | Description |
| --- | --- |
| `status` | The new status of the flow. Can be one of:   - `QUEUED` - `STARTING` - `RUNNING` - `COMPLETED` - `FAILED` - `SKIPPED` - `STOPPED` - `IDLE` - `EXCLUDED` |
| `metrics` | Metrics about the flow. For details, see [FlowMetrics](#flowmetrics). |
| `data_quality` | Data quality metrics about the flow and associated expectations. For details, see [DataQualityMetrics](#dataqualitymetrics). |

### Details for update\_progress event

The details for an `update_progress` event.

| Field | Description |
| --- | --- |
| `state` | The new state of the update. Can be one of:   - `QUEUED` - `CREATED` - `WAITING_FOR_RESOURCES` - `INITIALIZING` - `RESETTING` - `SETTING_UP_TABLES` - `RUNNING` - `STOPPING` - `COMPLETED` - `FAILED` - `CANCELED`   Useful for calculating the duration of various stages of a pipeline update from total duration to time spent waiting for resources, for example. |
| `cancellation_cause` | The reason why an update entered the `CANCELED` state. Includes reasons such as `USER_ACTION` or `WORKFLOW_CANCELLATION` (the workflow that triggered the update was canceled). |

### Details for flow\_definition event

The details for a `flow_definition` event.

| Field | Description |
| --- | --- |
| `input_datasets` | The inputs read by this flow. |
| `output_dataset` | The output dataset this flow writes to. |
| `output_sink` | The output sink this flow writes to. |
| `explain_text` | The explained query plan. |
| `schema_json` | Spark SQL JSON schema string. |
| `schema` | Schema of this flow. |
| `flow_type` | The type of flow. Can be one of:   - `COMPLETE`: Streaming table writes to its destination in complete (streaming) mode. - `CHANGE`: Streaming table using `APPLY_CHANGES_INTO`. - `SNAPSHOT_CHANGE`: Streaming table using `APPLY CHANGES INTO ... FROM SNAPSHOT ...`. - `APPEND`: Streaming table writes to its destination in append (streaming) mode. - `MATERIALIZED_VIEW`: Outputs to a materialized view. - `VIEW`: Outputs to a view. |
| `comment` | User comment or description about the dataset. |
| `spark_conf` | Spark confs set on this flow. |
| `language` | The language used to create this flow. Can be `SCALA`, `PYTHON`, or `SQL`. |
| `once` | Whether this flow was declared to run once. |

### Details for dataset\_definition event

The details for a `dataset_definition` event. Includes the following fields:

| Field | Description |
| --- | --- |
| `dataset_type` | Differentiates between materialized views and streaming tables. |
| `num_flows` | The number of flows writing to the dataset. |
| `expectations` | The expectations associated with the dataset. |

### Details for sink\_definition event

The details for a `sink_definition` event.

| Field | Description |
| --- | --- |
| `format` | The format of the sink. |
| `options` | The key-value options associated with the sink. |

### Details enum for deprecation event

The `deprecation` event has a `message` field. The possible values for the `message` include the following. This is a partial list that grows over time.

| Field | Description |
| --- | --- |
| `TABLE_MANAGED_BY_MULTIPLE_PIPELINES` | A table is managed by multiple pipelines. |
| `INVALID_CLUSTER_LABELS` | Using cluster labels that are not supported. |
| `PINNED_DBR_VERSION` | Using `dbr_version` instead of `channel` in pipeline settings. |
| `PREVIOUS_CHANNEL_USED` | Using the release channel `PREVIOUS`, which might go away in a future release. |
| `LONG_DATASET_NAME` | Using a data set name longer than the supported length. |
| `LONG_SINK_NAME` | Using a sink name longer than the supported length. |
| `LONG_FLOW_NAME` | Using a flow name longer than the supported length. |
| `ENHANCED_AUTOSCALING_POLICY_COMPLIANCE` | Cluster policy only complies when Enhanced Autoscaling uses fixed cluster size. |
| `DATA_SAMPLE_CONFIGURATION_KEY` | Using the configuration key to configure data sampling is deprecated. |
| `INCOMPATIBLE_CLUSTER_SETTINGS` | Current cluster settings or cluster policy are no longer compatible with Lakeflow pipelines. |
| `STREAMING_READER_OPTIONS_DROPPED` | Using streaming reader options that are dropped. |
| `DISALLOWED_SERVERLESS_STATIC_SPARK_CONFIG` | Setting static Spark configs through pipeline configuration for serverless pipelines is not allowed. |
| `INVALID_SERVERLESS_PIPELINE_CONFIG` | Serverless customer provides invalid pipeline configuration. |
| `UNUSED_EXPLICIT_PATH_ON_UC_MANAGED_TABLE` | Specifying unused explicit table paths on UC managed tables. |
| `FOREACH_BATCH_FUNCTION_NOT_SERIALIZABLE` | The provided foreachBatch function is not serializable. |
| `DROP_PARTITION_COLS_NO_PARTITIONING` | Dropping the partition\_cols attribute results in no partitioning. |
| `PYTHON_CREATE_TABLE` | Using @dlt.create\\_table instead of @dp.table or @dp.materialized\\_view. |
| `PYTHON_CREATE_VIEW` | Using @dlt.create\\_view instead of @dp.temporary\\_view. |
| `PYTHON_CREATE_STREAMING_LIVE_TABLE` | Using `create_streaming_live_table` instead of `create_streaming_table`. |
| `PYTHON_CREATE_TARGET_TABLE` | Using `create_target_table` instead of `create_streaming_table`. |
| `FOREIGN_KEY_TABLE_CONSTRAINT_CYCLE` | Set of tables managed by pipeline has a cycle in the set of foreign key constraints. |
| `PARTIALLY_QUALIFIED_TABLE_REFERENCE_INCOMPATIBLE_WITH_DEFAULT_PUBLISHING_MODE` | A partially qualified table reference that has different meanings in default publishing mode and legacy publishing mode. |

### Details for cluster\_resources event

The details for a `cluster_resources` event. Only applicable for pipelines running on classic compute.

| Field | Description |
| --- | --- |
| `task_slot_metrics` | The task slot metrics of the cluster. For details, see [TaskSlotMetrics object](#taskslotmetrics) |
| `autoscale_info` | The state of autoscalers. For details, see [AutoscaleInfo object](#autoscaleinfo) |

### Details for autoscale event

The details for an `autoscale` event. Autoscale events are only applicable when the pipeline uses classic compute.

| Field | Description |
| --- | --- |
| `status` | Status of this event. Can be one of:   - `SUCCEEDED` - `RESIZING` - `FAILED` - `PARTIALLY_SUCCEEDED` |
| `optimal_num_executors` | The optimal number of executors suggested by the algorithm before applying `min_workers` and `max_workers` bounds. |
| `requested_num_executors` | The number of executors after truncating the optimal number of executors suggested by the algorithm to `min_workers` and `max_workers` bounds. |

### Details for planning\_information event

The details for a `planning_information` event. Useful for seeing details related to the chosen refresh type for a materialized view or REPLACE WHERE flow during an update. Can be used to help debug why an update is fully refreshed rather than incrementally refreshed. For more details on incremental refreshes, see [Incremental refresh for materialized views](<../incremental_refresh/_index.md>)

| Field | Description |
| --- | --- |
| `technique_information` | Refresh-related information. It includes both information on what refresh methodology was chosen and the possible refresh methodologies that were considered. Useful for debugging why a materialized view or REPLACE WHERE flow failed to incrementalize. For more details, see [TechniqueInformation](#techniqueinformation). |
| `source_table_information` | Source table information. Can be useful for debugging why a materialized view or REPLACE WHERE flow failed to incrementalize. For details, see [TableInformation object](#tableinformation). |
| `target_table_information` | Target table information. For details, see [TableInformation object](#tableinformation). |

### Details for hook\_progress event

The details of a `hook_progress` event. Includes the following fields:

| Field | Description |
| --- | --- |
| `name` | The name of the user hook. |
| `status` | The status of the user hook. |

### Details for operation\_progress event

The details of an `operation_progress` event. Includes the following fields:

| Field | Description |
| --- | --- |
| `type` | The type of operation being tracked. One of:   - `AUTO_LOADER_LISTING` - `AUTO_LOADER_BACKFILL` - `CONNECTOR_FETCH` - `CDC_SNAPSHOT` |
| `status` | The status of the operation. One of:   - `STARTED` - `COMPLETED` - `CANCELED` - `FAILED` - `IN_PROGRESS` |
| `duration_ms` | The total elapsed time of the operation in milliseconds. Only included in the end event (where status is `COMPLETED`, `CANCELED`, or `FAILED`). |

### Details for stream\_progress event

The details of a `stream_progress` event. Includes the following field:

| Field | Description |
| --- | --- |
| `stream_progress` | The details of the pipeline stream. Similar to the `StreamingQueryListener` metrics for Structured Streaming. The differences are described in the following paragraphs. For full documentation about `StreamingQueryListener` metrics, see [StreamingQueryListener object metrics](<../../22_Apache_Spark/stream_monitoring/_index.md>). |

**Differences between `stream_progress` and `StreamingQueryListener` object metrics:**

- The following metrics are present in `StreamingQueryListener`, but not in `stream_progress`: `numInputRows`, `inputRowsPerSecond`, and `processedRowsPerSecond`.
- For Kafka and Kineses streams, the `startOffset`, `endOffset`, and `latestOffset` fields may be too large, and are truncated. For each of these fields, an additional `...Truncated` field, `startOffsetTruncated`, `endOffsetTruncated`, and `latestOffsetTruncated`, is added with a Boolean value for whether the data is truncated.

### Details for behavior\_change\_in\_spark\_connect event

The details for a `behavior_change_in_spark_connect` event. This event is emitted at `WARN` level by the [environment version](<../environment_versions.md>) compatibility scan, one event per detected code pattern.

| Field | Description |
| --- | --- |
| `issue` | The detected pattern. For the full list of issue codes, examples, and suggested fixes, see [Compatibility events reference](<../environment_version_compatibility/_index.md>). |
