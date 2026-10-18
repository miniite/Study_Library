---
id: "TOOLS/Databricks/MS_Learn/25_Administration/pipeline_events/01_Requirements"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/25_Administration"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Pipeline events system table reference - Requirements

[← overview](<_index.md>) · [Detailed schema reference →](<02_Detailed_schema_reference.md>) · section 1/6 of [Pipeline events system table reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/6)** - Reference for the pipeline events system table for Lakeflow pipelines. Documents the schema, severity levels, common event types, and example queries.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events](https://learn.microsoft.com/en-us/azure/databricks/admin/system-tables/pipeline-events); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

- To access this system table, users must either:
  - Be both a metastore admin and an account admin, or
  - Have `USE` and `SELECT` permissions on the system schemas. See [Grant access to system tables](<../system_tables/_index.md>).

## Pipeline events dashboard

A prebuilt dashboard visualizes pipeline health, throughput, backlog, data quality, and errors from this system table.

![Pipeline status breakdown with error and warning counts](<../../_media/pipeline_events_monitoring_pipelines_hea_acdc80.png>)

![Expectation failures: rows failed and maximum failure percentage over time](<../../_media/pipeline_events_monitoring_tables_health_48a72e.png>)

To import and use the dashboard, see [Monitor and query events](<../../07_Data_Engineering/monitor_and_query_events.md>).

## Available pipeline events tables

| Table | Description | Supports streaming | Free retention period | Includes global or regional data |
| --- | --- | --- | --- | --- |
| [pipeline\_events](#pipeline-events) (Beta) | Records pipeline event log entries emitted by pipeline runs | Yes | 13 months | Regional |

Note

The schema is `lakeflow_pipeline_events_preview` during Beta. At general availability, the table moves to the `lakeflow` schema (the final table path will be `system.lakeflow.pipeline_events`). Details of the schema may change at this time, as well. Queries written against the Beta schema must be updated when the table moves.
