---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/01_DataFrameReader_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameReader options

[← overview](<_index.md>) · [DataFrameReader options - Common →](<02_DataFrameReader_options_Common.md>) · section 1/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these options with [`DataFrameReader.option()`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/option), [`DataFrameReader.options()`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframereader/options), [`read_files`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files), [`COPY INTO`](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-copy-into), and [Auto Loader](https://learn.microsoft.com/en-us/azure/databricks/ingestion/cloud-object-storage/auto-loader/) to control how Azure Databricks reads data files.

#### Example

The following example sets `multiLine` to `True` for reading JSON files:

##### Python

```python
df = spark.read.format("json").option("multiLine", True).load("/path/to/data")
```

##### Scala

```scala
val df = spark.read.format("json").option("multiLine", "true").load("/path/to/data")
```

##### SQL

```sql
SELECT * FROM read_files("/path/to/data", format => "json", multiLine => true)
```
