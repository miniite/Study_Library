---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/clone_hms_to_uc/04_Limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Create a Unity Catalog pipeline by cloning a Hive metastore pipeline - Limitations

[← Clone a pipeline from a Databricks notebook](<03_Clone_a_pipeline_from_a_Databricks.md>) · [overview ↑](<_index.md>) · section 4/4 of [Create a Unity Catalog pipeline by cloning a Hive metastore pipeline](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Migrate a Hive metastore pipeline to Unity Catalog with the clone a pipeline REST API, which copies source code, configuration, and streaming table checkpoints.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc](https://learn.microsoft.com/en-us/azure/databricks/ldp/clone-hms-to-uc); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following are limitations of the `clone a pipeline` API request:

- Cloning a pipeline from Hive metastore to Unity Catalog is not supported using Declarative Automation Bundles.
- Only cloning from a pipeline configured to use the Hive metastore to a Unity Catalog pipeline is supported.
- You can create a clone only in the same Azure Databricks workspace as the pipeline you're cloning from.
- The pipeline you're cloning can include only the following streaming sources:
  - Delta sources
  - Auto Loader, including any data sources supported by Auto Loader. See [Load files from cloud object storage](<../load/_index.md>).
  - Apache Kafka with Structured Streaming. However, the Kafka source cannot be configured to use the `kafka.group.id` option. See [Connect to Apache Kafka](https://learn.microsoft.com/en-us/azure/databricks/connect/streaming/kafka/).
  - Amazon Kinesis with Structured Streaming. However, the Kinesis source cannot be configured to set `consumerMode` to `efo`.
- If the Hive metastore pipeline you're cloning uses Auto Loader file notification mode, Databricks recommends not running the Hive metastore pipeline after cloning. This is because running the Hive metastore pipeline results in dropping some file notification events from the Unity Catalog clone. If the source Hive metastore pipeline does run after the clone operation completes, you can backfill missing files using Auto Loader with the `cloudFiles.backfillInterval` option. To learn about Auto Loader file notification mode, see [Configure Auto Loader streams in file notification mode](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/file-notification-mode). To learn about backfilling files with Auto Loader, see [Trigger regular backfills using cloudFiles.backfillInterval](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/production#trigger-periodic-backfills) and [Common](<../../22_Apache_Spark/api_options/_index.md>).
- Pipeline maintenance tasks are automatically paused for both pipelines while cloning is in progress.
- The following applies to time travel queries against tables in the cloned Unity Catalog pipeline:
  - If a table version was originally written to a Hive metastore managed object, time travel queries using a `timestamp_expression` clause are undefined when querying the cloned Unity Catalog object.
  - However, if the table version was written to the cloned Unity Catalog object, time travel queries using a `timestamp_expression` clause work correctly.
  - Time travel queries using a `version` clause work correctly when querying a cloned Unity Catalog object, even when the version was originally written to the Hive metastore managed object.
- For other limitations when using Lakeflow pipelines with Unity Catalog, see [Unity Catalog pipeline limitations](<../unity_catalog/_index.md>).
- For Unity Catalog limitations, see [Unity Catalog overview](<../../27_Unity_Catalog/unity_catalog.md>).
