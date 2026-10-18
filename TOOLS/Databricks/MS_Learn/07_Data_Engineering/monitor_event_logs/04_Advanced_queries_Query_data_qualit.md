---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_logs/04_Advanced_queries_Query_data_qualit"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log - Advanced queries - Query data quality or expectations metrics

[← Advanced queries - Query metrics for all flows in a pipeline](<03_Advanced_queries_Query_metrics_for.md>) · [Advanced queries - Query lineage information →](<05_Advanced_queries_Query_lineage_inf.md>) · section 4/12 of [Pipeline event log](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/12)** - Query the Lakeflow pipeline event log, a Delta table in Unity Catalog, to monitor updates, data quality, lineage, costs, autoscaling, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If you define expectations on data sets in your pipeline, the metrics for the number of records that passed and failed an expectation are stored in the `details:flow_progress.data_quality.expectations` object. The metric for the number of dropped records is stored in the `details:flow_progress.data_quality` object. Events containing information about data quality have the event type `flow_progress`.

Data quality metrics might not be available for some data sets. See the [expectation limitations](<../expectations/_index.md>).

The following data quality metrics are available:

| Metric | Description |
| --- | --- |
| `dropped_records` | The number of records that were dropped because they failed one or more expectations. |
| `passed_records` | The number of records that passed the expectation criteria. |
| `failed_records` | The number of records that failed the expectation criteria. |

The following example queries the data quality metrics for the last pipeline update. This assumes that you have created the `event_log_raw` view for the pipeline you are interested in, as described in [Query the event log](#query-event-log).

```sql
WITH latest_update AS (
  SELECT
    origin.pipeline_id,
    origin.update_id AS latest_update_id
  FROM event_log_raw AS origin
  WHERE origin.event_type = 'create_update'
  ORDER BY timestamp DESC
  LIMIT 1 -- remove if you want to get all of the update_ids
)
SELECT
  row_expectations.dataset as dataset,
  row_expectations.name as expectation,
  SUM(row_expectations.passed_records) as passing_records,
  SUM(row_expectations.failed_records) as failing_records
FROM
  (
    SELECT
      explode(
        from_json(
          details:flow_progress:data_quality:expectations,
          "array<struct<name: string, dataset: string, passed_records: int, failed_records: int>>"
        )
      ) row_expectations
    FROM
      event_log_raw,
      latest_update
    WHERE
      event_type = 'flow_progress'
      AND origin.update_id = latest_update.latest_update_id
  )
GROUP BY
  row_expectations.dataset,
  row_expectations.name;
```
