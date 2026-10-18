---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/27_DataFrameWriter_options_Parquet"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options - Parquet

[← DataFrameWriter options - ORC](<26_DataFrameWriter_options_ORC.md>) · [DataFrameWriter options - Text →](<28_DataFrameWriter_options_Text.md>) · section 27/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 27/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when writing Parquet files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `compression` | `snappy` | `none`, `uncompressed`, `snappy`, `gzip`, `lzo`, `brotli`, `lz4`, `lz4_raw`, `zstd` | Compression codec to use when writing. Applies to [parquet (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/parquet). |
| `spark.sql.parquet.outputTimestampType` | `INT96` | `INT96`, `TIMESTAMP_MICROS`, `TIMESTAMP_MILLIS` | The physical type used to encode timestamp columns. Use `INT96` for compatibility with legacy Parquet readers that do not support the standard timestamp types. |
