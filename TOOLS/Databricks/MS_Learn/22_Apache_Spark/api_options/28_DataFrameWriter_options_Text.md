---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/28_DataFrameWriter_options_Text"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options - Text

[← DataFrameWriter options - Parquet](<27_DataFrameWriter_options_Parquet.md>) · [DataFrameWriter options - XML →](<29_DataFrameWriter_options_XML.md>) · section 28/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 28/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following options apply when writing text files.

| Key | Default | Valid values | Description |
| --- | --- | --- | --- |
| `compression` | `none` | `none`, `bzip2`, `gzip`, `lz4`, `snappy`, `deflate`, `zstd` | Compression codec to use when writing. Applies to [text (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/text). |
| `encoding` | `UTF-8` | A `java.nio.charset.Charset` name | The character encoding for the output files. |
| `lineSep` | `\n` | A string | The line separator string used between records. Applies to [text (DataFrameWriter)](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter/text). |
