---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/26_DataFrameWriter_options_ORC"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options - ORC

[← DataFrameWriter options - JSON](<25_DataFrameWriter_options_JSON.md>) · [DataFrameWriter options - Parquet →](<27_DataFrameWriter_options_Parquet.md>) · section 26/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 26/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when writing ORC files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `compression` | `zstd` | `none`, `uncompressed`, `snappy`, `zlib`, `lzo`, `zstd`, `lz4`, `brotli` | Compression codec to use when writing. Applies to [orc (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/orc). |
