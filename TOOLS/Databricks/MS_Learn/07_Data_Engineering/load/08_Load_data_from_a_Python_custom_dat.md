---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/load/08_Load_data_from_a_Python_custom_dat"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data in pipelines - Load data from a Python custom data source

[← Load small or static datasets from cloud object storage](<07_Load_small_or_static_datasets_from.md>) · [Securely access storage credentials with secrets in a pipeline →](<09_Securely_access_storage_credential.md>) · section 8/9 of [Load data in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 8/9)** - Load data into Lakeflow pipelines from cloud object storage, message buses, databases, and custom Python sources, using Auto Loader and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/load](https://learn.microsoft.com/en-us/azure/databricks/ldp/load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Python custom data sources allow you to load data in custom formats. You can write code to read from and write to a specific external data source or use your existing Python code to read data from your own internal systems. For more detail about developing Python data sources, see [PySpark custom data sources](<../../22_Apache_Spark/datasources/_index.md>).

The following example registers a custom data source with the format name `my_custom_datasource` and reads from it in both batch and streaming modes.

```python
from pyspark import pipelines as dp

# Assume `my_custom_datasource` is a custom Python custom data
# source that supports both batch and streaming reads, and has
# been registered using `spark.dataSource.register`.

# This creates a materialized view
@dp.table(name = "read_from_batch")
def read_from_batch():
    return spark.read.format("my_custom_datasource").load()

# This creates a streaming table
@dp.table(name = "read_from_streaming")
def read_from_streaming():
    return spark.readStream.format("my_custom_datasource").load()
```

## Configure a streaming table to ignore changes in a source streaming table

By default, streaming tables require append-only sources. If your source streaming table requires updates or deletes (for example, for GDPR “right to be forgotten” processing), use the `skipChangeCommits` flag to ignore those changes. This flag works only with `spark.readStream` using the `option()` function and cannot be used when the source streaming table is the target of a [create\_auto\_cdc\_flow()](<../ldp_python_ref_apply_changes/_index.md>) function. For more information, see [Handle changes to source Delta Lake tables](https://learn.microsoft.com/en-us/azure/databricks/structured-streaming/delta-lake#ignore-changes).

```python
@dp.table
def b():
   return spark.readStream.option("skipChangeCommits", "true").table("A")
```
