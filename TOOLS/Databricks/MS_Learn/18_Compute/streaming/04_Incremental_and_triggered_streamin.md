---
id: "TOOLS/Databricks/MS_Learn/18_Compute/streaming/04_Incremental_and_triggered_streamin"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Streaming on serverless compute - Incremental and triggered streaming

[← Continuous streaming](<03_Continuous_streaming.md>) · [Workloads that are not streaming pipelines →](<05_Workloads_that_are_not_streaming_p.md>) · section 4/6 of [Streaming on serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Choose the right serverless product for streaming workloads on Databricks, including continuous pipelines, incremental ingestion, and managed connectors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/streaming); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For incremental streaming, run Structured Streaming with `Trigger.AvailableNow()` in a serverless job. Each run processes all data that has arrived since the last checkpoint and then exits.

To configure a serverless job with incremental streaming:

- Schedule the job at the cadence you need. See [Run jobs on a schedule](<../../07_Data_Engineering/scheduled.md>).
- Use `Trigger.AvailableNow()` on every streaming query in the job. See [Configure Structured Streaming trigger intervals](<../../22_Apache_Spark/triggers.md>).
- Tune batch size with `maxFilesPerTrigger` or `maxBytesPerTrigger` to keep memory predictable. See [Best practices for serverless compute](<../best_practices/_index.md>).

The following example reads new files from cloud storage (`source_path`) with Auto Loader, processes all data available at the time of the run, and writes to a Delta table:

```python
(spark.readStream
   .format("cloudFiles")
   .option("cloudFiles.format", "json")
   .option("cloudFiles.maxFilesPerTrigger", 1000)
   .load(source_path)
   .writeStream
   .trigger(availableNow=True)
   .option("checkpointLocation", checkpoint_path)
   .toTable("catalog.schema.target_table"))
```

A scheduled `Trigger.AvailableNow()` job is the most cost-efficient streaming pattern on serverless compute when minute-level latency is acceptable. Compute starts in seconds, runs the batch, and shuts down.

## Managed ingestion

If the source is a SaaS application or an operational database, use Lakeflow Connect instead of writing Structured Streaming code. Lakeflow Connect runs serverless ingestion pipelines for connectors such as Salesforce, Workday, SQL Server CDC, and PostgreSQL CDC. See [Lakeflow Connect connector concepts](https://learn.microsoft.com/en-us/azure/databricks/ingestion/lakeflow-connect/).

This path is the right answer when:

- A connector exists for your source.
- You want a managed pipeline rather than custom code.
- You need schema evolution, lineage, and monitoring out of the box.

## SQL-managed incremental data processing

For SQL-first teams, use [streaming tables](<../../07_Data_Engineering/streaming_tables.md>) for SQL-native streaming workloads. You can define streaming tables inside of Lakeflow pipelines or as [standalone streaming tables](<../../09_Data_warehousing/streaming/_index.md>).

For standalone streaming tables created with the `CREATE OR REFRESH STREAMING TABLE` SQL statement, the initial data refresh and population begin immediately. A dedicated serverless pipeline is automatically created and managed by the system for each streaming table.

If you need batch semantics query results with managed refresh, use materialized views instead. See [Materialized views](<../../07_Data_Engineering/materialized_views.md>).
