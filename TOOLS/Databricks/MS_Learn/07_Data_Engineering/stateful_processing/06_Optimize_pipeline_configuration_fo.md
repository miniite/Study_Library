---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/stateful_processing/06_Optimize_pipeline_configuration_fo"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Optimize stateful processing with watermarks - Optimize pipeline configuration for stateful processing

[← Deduplicate streaming records](<05_Deduplicate_streaming_records.md>) · [overview ↑](<_index.md>) · section 6/6 of [Optimize stateful processing with watermarks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Use watermarks for stateful stream processing in Lakeflow pipelines (aggregations, joins, and deduplication) to bound state and enable incremental processing.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing](https://learn.microsoft.com/en-us/azure/databricks/ldp/stateful-processing); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To help prevent production issues and excessive latency, Databricks recommends enabling RocksDB-based state management for your stateful stream processing, particularly if your processing requires saving a large amount of intermediate state.

Serverless pipelines automatically manage state store configurations.

You can enable RocksDB-based state management by setting the following configuration before deploying a pipeline:

```json
{
  "configuration": {
    "spark.sql.streaming.stateStore.providerClass": "com.databricks.sql.streaming.state.RocksDBStateStoreProvider"
  }
}
```

To learn more about the RocksDB state store, including configuration recommendations for RocksDB, see [Configure RocksDB state store on Azure Databricks](<../rocksdb_state_store.md>).

For stateful operations that require millisecond latency, see [Use real-time mode in Lakeflow pipelines](<../real_time/_index.md>).
