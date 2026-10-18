---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/13_DataStreamReader_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataStreamReader options

[← DataFrameReader options - XML](<12_DataFrameReader_options_XML.md>) · [DataStreamReader options - Common →](<14_DataStreamReader_options_Common.md>) · section 13/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 13/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these options with [`DataStreamReader.option()`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datastreamreader/option) to configure streaming reads from Delta Lake tables and other file-based sources.

For file format options (JSON, CSV, Parquet, and others), see [DataFrameReader options](#batch-read-options).

For Auto Loader (`cloudFiles.*`) options, see [Auto Loader](#stream-reader-al).

#### Example

The following example sets `maxFilesPerTrigger` to `10` for a Delta Lake table stream:

##### Python

```python
df = spark.readStream.format("delta").option("maxFilesPerTrigger", 10).load("/path/to/delta-table")
```

##### Scala

```scala
val df = spark.readStream.format("delta").option("maxFilesPerTrigger", "10").load("/path/to/delta-table")
```
