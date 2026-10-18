---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/api_ingestion/03_Pattern_2_High_volume_or_streaming"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Ingest data from an API in pipelines - Pattern 2: High-volume or streaming APIs with the Python Data Source API

[← Pattern 1: Periodic pulls as a materialized view](<02_Pattern_1_Periodic_pulls_as_a_mate.md>) · [Pattern 3: Decouple ingestion with a scheduled job and Auto Loader →](<04_Pattern_3_Decouple_ingestion_with.md>) · section 3/4 of [Ingest data from an API in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Ingest data from an HTTP or REST API into Lakeflow pipelines using a materialized view, the Python Data Source API, or a scheduled job with Auto Loader.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion](https://learn.microsoft.com/en-us/azure/databricks/ldp/api-ingestion); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

For APIs you need to poll incrementally with offset tracking, implement a custom data source using Spark's Python Data Source API. This gives you proper streaming semantics, including checkpointed progress and incremental reads, so a restart resumes from the last offset instead of pulling the whole API again.

The following steps show you how to ingest from a custom data source:

1. Implement a `DataSource` and `DataSourceStreamReader` that call the API and track the read offset. For details on authoring a custom data source, see [PySpark custom data sources](<../../22_Apache_Spark/datasources/_index.md>).
2. Register the data source so the pipeline can reference it by format name:

   ```python
   spark.dataSource.register(MyApiDataSource)
   ```
3. Read from the registered source in a streaming table:

   ```python
   from pyspark import pipelines as dp

   @dp.table(name="events_bronze")
   def events_bronze():
       return spark.readStream.format("my_api_source").load()
   ```
