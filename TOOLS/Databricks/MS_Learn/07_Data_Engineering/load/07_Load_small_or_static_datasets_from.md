---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/load/07_Load_small_or_static_datasets_from"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data in pipelines - Load small or static datasets from cloud object storage

[← Load data from external systems](<06_Load_data_from_external_systems.md>) · [Load data from a Python custom data source →](<08_Load_data_from_a_Python_custom_dat.md>) · section 7/9 of [Load data in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 7/9)** - Load data into Lakeflow pipelines from cloud object storage, message buses, databases, and custom Python sources, using Auto Loader and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/load](https://learn.microsoft.com/en-us/azure/databricks/ldp/load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

You can load small or static datasets using Apache Spark load syntax. Pipelines support all of the file formats supported by Apache Spark on Azure Databricks. For a full list, see [Data format options](<../../06_Data_guides/formats.md>).

The following examples demonstrate loading JSON to create a table.

### Python

```python
@dp.table
def clickstream_raw():
  return (spark.read.format("json").load("/databricks-datasets/wikipedia-datasets/data-001/clickstream/raw-uncompressed-json/2015_2_clickstream.json"))
```

### SQL

```sql
CREATE OR REFRESH MATERIALIZED VIEW clickstream_raw
AS SELECT * FROM read_files(
  "/databricks-datasets/wikipedia-datasets/data-001/clickstream/raw-uncompressed-json/2015_2_clickstream.json"
)
```

Note

The `read_files` SQL function is common to all SQL environments on Azure Databricks. It is the recommended pattern for direct file access using SQL in pipelines. For more information, see [Options](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/read_files#options).
