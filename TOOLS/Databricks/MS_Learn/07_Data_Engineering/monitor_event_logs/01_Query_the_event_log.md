---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/monitor_event_logs/01_Query_the_event_log"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline event log - Query the event log

[← overview](<_index.md>) · [Basic query examples →](<02_Basic_query_examples.md>) · section 1/12 of [Pipeline event log](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/12)** - Query the Lakeflow pipeline event log, a Delta table in Unity Catalog, to monitor updates, data quality, lineage, costs, autoscaling, and streaming metrics.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs](https://learn.microsoft.com/en-us/azure/databricks/ldp/monitor-event-logs); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Note

This section describes the default behavior and syntax for working with event logs for pipelines configured with Unity Catalog and the default publishing mode.

- For behavior for Unity Catalog pipelines that use legacy publishing mode, see [Work with the event log for Unity Catalog legacy publishing mode pipelines](<../live_schema.md#event-log>).
- For behavior and syntax for Hive metastore pipelines, see [Work with the event log for Hive metastore pipelines](<../hive_metastore.md#event-log>).

By default, a pipeline writes the event log to a hidden Delta table in the default catalog and schema configured for the pipeline. While hidden, the table can still be queried by all sufficiently privileged users. By default, only the pipeline's [run-as user](<../configure_pipeline/_index.md>) can query the event log table.

To query the event log as the run-as user, use the pipeline ID:

```sql
SELECT * FROM event_log(<pipelineId>);
```

By default, the name for the hidden event log is formatted as `event_log_{pipeline_id}`, where the pipeline ID is the system-assigned UUID with dashes replaced by underscores. The event log table appears in `system.information_schema.tables` but it is not visible in Catalog Explorer or other workspace UI pages. You must access it using the `event_log()` function.

You can publish the event log by editing the **Advanced settings** for your pipeline. For details, see [Pipeline setting for event log](<../multi_file_editor/_index.md>). When you publish an event log, specify the name for the event log and, optionally, specify a catalog and schema, as in the following example:

```json
{
  "id": "ec2a0ff4-d2a5-4c8c-bf1d-d9f12f10e749",
  "name": "billing_pipeline",
  "event_log": {
    "catalog": "catalog_name",
    "schema": "schema_name",
    "name": "event_log_table_name"
  }
}
```

The event log location also serves as the schema location for any Auto Loader queries in the pipeline. Databricks recommends creating a view over the event log table before modifying the privileges, as some compute settings might allow users to gain access to schema metadata if the event log table is shared directly. The following example syntax creates a view on an event log table, and is used in the example event log queries included in this article. Replace `<catalog_name>.<schema_name>.<event_log_table_name>` with the fully qualified table name of your pipeline event log. If you've published the event log, use the name specified when publishing. Otherwise, use `event_log(<pipelineId>)` where the pipelineId is the ID of the pipeline you want to query.

```sql
CREATE VIEW event_log_raw
AS SELECT * FROM <catalog_name>.<schema_name>.<event_log_table_name>;
```

In Unity Catalog, views support streaming queries. The following example uses Structured Streaming to query a view defined on top of an event log table:

```python
df = spark.readStream.table("event_log_raw")
```
