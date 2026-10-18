---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/15_Other_objects_TableInformation_obj"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - TableInformation object

[← Other objects - PlanNotIncrementalizableSubType object](<14_Other_objects_PlanNotIncrementaliz.md>) · [Other objects - TaskSlotMetrics object →](<16_Other_objects_TaskSlotMetrics_obje.md>) · section 15/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 15/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Represents details of a table considered during a `planning_information` event.

| Field | Description |
| --- | --- |
| `table_name` | Table name used in the query from Unity Catalog or Hive metastore. Might not be available in case of path-based access. |
| `table_id` | Required. Table ID from the Delta log. |
| `catalog_table_type` | Type of the table as specified in the catalog. |
| `partition_columns` | Partition columns of the table. |
| `table_change_type` | Change type in the table. One of: `TABLE_CHANGE_TYPE_UNKNOWN`, `TABLE_CHANGE_TYPE_APPEND_ONLY`, `TABLE_CHANGE_TYPE_GENERAL_CHANGE`. |
| `full_size` | The full size of the table in number of bytes. |
| `change_size` | Size of the changed rows in changed files. It is calculated using `change_file_read_size * num_changed_rows / num_rows_in_changed_files`. |
| `num_changed_partitions` | Number of changed partitions. |
| `is_size_after_pruning` | Whether `full_size` and `change_size` represent data after static file pruning. |
| `is_row_id_enabled` | Whether row ID is enabled on the table. |
| `is_cdf_enabled` | Whether CDF is enabled on the table. |
| `is_deletion_vector_enabled` | Whether deletion vector is enabled on the table. |
| `is_change_from_legacy_cdf` | Whether the table change is from legacy CDF or row-ID-based CDF. |
