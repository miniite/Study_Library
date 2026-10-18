---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/api_options/20_DataFrameWriter_options"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/spark/api-options"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark API options reference - DataFrameWriter options

[← DataStreamReader options - Pulsar](<19_DataStreamReader_options_Pulsar.md>) · [DataFrameWriter options - Avro →](<21_DataFrameWriter_options_Avro.md>) · section 20/31 of [Spark API options reference](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 20/31)** - Reference documentation for Spark DataFrameReader, DataFrameWriter, DataStreamReader, and DataStreamWriter options on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/spark/api-options](https://learn.microsoft.com/en-us/azure/databricks/spark/api-options); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Use these options with `DataFrameWriter.option()` and `DataFrameWriterV2.option()` to control how Azure Databricks writes data.

#### Example

The following example sets `mergeSchema` to `True` for writing a Delta Lake table:

##### Python

```python
df.write.format("delta").option("mergeSchema", True).saveAsTable("my_table")
```

##### Scala

```scala
df.write.format("delta").option("mergeSchema", "true").saveAsTable("my_table")
```
