---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/load/06_Load_data_from_external_systems"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/load"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Load data in pipelines - Load data from external systems

[← Load data from a message bus](<05_Load_data_from_a_message_bus.md>) · [Load small or static datasets from cloud object storage →](<07_Load_small_or_static_datasets_from.md>) · section 6/9 of [Load data in pipelines](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/9)** - Load data into Lakeflow pipelines from cloud object storage, message buses, databases, and custom Python sources, using Auto Loader and streaming tables.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/load](https://learn.microsoft.com/en-us/azure/databricks/ldp/load); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Pipelines support loading data from any data source supported by Azure Databricks. See [Connect to data sources and external services](<../../06_Data_guides/connect.md>). You can also load external data using Lakehouse Federation for [supported data sources](<../../06_Data_guides/database_federation/_index.md>). Because Lakehouse Federation requires Databricks Runtime 13.3 LTS or above, to use Lakehouse Federation, configure your pipeline to use the [preview channel](<../properties/_index.md>).

Some data sources don't have equivalent SQL support. If you cannot use Lakehouse Federation with one of these data sources, you can use Python to ingest data from the source. You can add Python and SQL source files to the same pipeline. The following example declares a materialized view to access the current state of data in a remote PostgreSQL table.

```python
from pyspark import pipelines as dp

@dp.table
def postgres_raw():
  return (
    spark.read
      .format("postgresql")
      .option("dbtable", table_name)
      .option("host", database_host_url)
      .option("port", 5432)
      .option("database", database_name)
      .option("user", username)
      .option("password", password)
      .load()
  )
```
