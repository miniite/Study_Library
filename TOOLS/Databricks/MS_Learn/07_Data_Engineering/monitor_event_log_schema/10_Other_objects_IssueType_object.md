---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_log_schema/10_Other_objects_IssueType_object"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log schema - Other objects - IssueType object

[← Other objects - IncrementalizationIssue object](<09_Other_objects_IncrementalizationIs.md>) · [Other objects - MaintenanceType object →](<11_Other_objects_MaintenanceType_obje.md>) · section 10/17 of [Pipeline event log schema](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 10/17)** - Reference for the Lakeflow pipelines event log JSON schema: the PipelineEvent object, the details object, per-event-type detail fields, and related objects.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-log-schema); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

An enum of issue types that could cause a full refresh.

Key refresh issues are also highlighted in the pipeline editor and when you monitor a pipeline. See [Incrementalization insights](<../incremental_refresh/06_Incrementalization_insights.md#incrementalization-insights>).

| Value | Description |
| --- | --- |
| `CDF_UNAVAILABLE` | CDF (Change Data Feed) is not enabled on some base tables. The `table_information` field gives information on which table does not have CDF enabled. Use `ALTER TABLE <table-name> SET TBLPROPERTIES ( 'delta.enableChangeDataFeed' = true)` to enable CDF for the base table. If source table is a materialized view, CDF should be set to `ON` by default. |
| `DELTA_PROTOCOL_CHANGED` | Fully refresh because some base tables (details in the `table_information` field) had a Delta protocol change. |
| `DATA_SCHEMA_CHANGED` | Fully refresh because some base tables (details in the `table_information` field) had a data schema change in the columns used by the materialized view definition. Not relevant if a column that the materialized view does not use has been changed or added to the base table. |
| `PARTITION_SCHEMA_CHANGED` | Fully refresh because some base tables (details in the `table_information` field) had a partition schema change. |
| `INPUT_NOT_IN_DELTA` | Fully refresh because the materialized view definition involves some non-Delta input. |
| `DATA_FILE_MISSING` | Fully refresh because some base table files are already vacuumed due to their retention period. |
| `PLAN_NOT_DETERMINISTIC` | Fully refresh because some operators or expressions in the materialized view definition are not deterministic. The `operator_name` and `expression_name` fields give information on which operator or expression caused the issue. |
| `PLAN_NOT_INCREMENTALIZABLE` | Fully refresh because some operators or expressions in the materialized view definition are not incrementalizable. |
| `SERIALIZATION_VERSION_CHANGED` | Fully refresh because there was a significant change in the query fingerprinting logic. |
| `QUERY_FINGERPRINT_CHANGED` | Fully refresh because the materialized view definition changed, or a Lakeflow pipeline release caused a change in the query evaluation plans. |
| `CONFIGURATION_CHANGED` | Fully refresh because key configurations (for example, `spark.sql.ansi.enabled`) that might affect query evaluation have changed. Full recompute is required to avoid inconsistent states in the materialized view. |
| `CHANGE_SET_MISSING` | Fully refresh because it is the first compute of the materialized view. This is expected behavior for initial materialized view computation. |
| `EXPECTATIONS_NOT_SUPPORTED` | Fully refresh because the materialized view definition includes expectations, which are not supported for incremental updates. Remove expectations or handle them outside of the materialized view definition if incremental support is needed. |
| `TOO_MANY_FILE_ACTIONS` | Fully refresh because the number of file actions exceeded the threshold for incremental processing. Consider reducing file churn in base tables or increasing thresholds. |
| `INCREMENTAL_PLAN_REJECTED_BY_COST_MODEL` | Fully refresh because the cost model determined that a full refresh is more efficient than incremental maintenance. Review the cost model behavior or complexity of the query plan to allow incremental updates. |
| `ROW_TRACKING_NOT_ENABLED` | Fully refresh because [row tracking](<../../21_Tables/row_tracking.md>) is not enabled on one or more base tables. Enable row tracking using `ALTER TABLE <table-name> SET TBLPROPERTIES ('delta.enableRowTracking' = true)`. |
| `TOO_MANY_PARTITIONS_CHANGED` | Fully refresh because too many partitions changed in the base tables. Try to limit the number of partition changes to stay within incremental processing limits. |
| `MAP_TYPE_NOT_SUPPORTED` | Fully refresh because the materialized view definition includes a map type, which is not supported for incremental updates. Consider restructuring the data to avoid map types in the materialized view. |
| `TIME_ZONE_CHANGED` | Fully refresh because the session or system time zone setting changed. |
| `DATA_HAS_CHANGED` | Fully refresh because the data relevant to the materialized view changed in a way that prevents incremental updates. Evaluate the data changes and structure of the view definition to ensure compatibility with incremental logic. |
| `PRIOR_TIMESTAMP_MISSING` | Fully refresh because the timestamp of the last successful run is missing. This can occur after metadata loss or manual intervention. |
| `REPLACE_WHERE_NOT_DETERMINISTIC` | Fully refresh because the current predicate uses non-deterministic expressions. Only applies to REPLACE WHERE flows. |
| `PRIOR_REPLACE_WHERE_NOT_DETERMINISTIC` | Fully refresh because the previous update used a non-deterministic predicate. Only applies to REPLACE WHERE flows. |
| `EXTERNAL_CHANGE_IN_REPLACE_WINDOW` | Fully refresh because an external DML operation modified rows in the current replace window. Only applies to REPLACE WHERE flows. |
| `PRIOR_REPLACE_WHERE_PREDICATE_MISSING` | Fully refresh because the predicate used in the previous update could not be retrieved. This can occur if the predicate was not serialized correctly during that update. Only applies to REPLACE WHERE flows. |
| `STALE_TARGET_DATA_IN_WINDOW` | Fully refresh because the predicate changed between updates, and the current window includes rows that the previous predicate excluded. Only applies to REPLACE WHERE flows. |
| `CANNOT_PUSH_PREDICATE` | Fully refresh because the predicate cannot be pushed down to at least one source. Only applies to REPLACE WHERE flows. |
| `REPLACE_WHERE_BACKFILL` | Fully refresh because the update is a backfill that uses a one-time predicate override to populate historical data or correct prior writes. Only applies to REPLACE WHERE flows. |

For guidance on these REPLACE WHERE flow issues, see [Incremental refresh](<../flows_replace_where/03_Incremental_refresh.md#incremental-refresh>) and [Incremental refresh](<../../09_Data_warehousing/flows_replace_where/04_Incremental_refresh.md#incremental-refresh>).
