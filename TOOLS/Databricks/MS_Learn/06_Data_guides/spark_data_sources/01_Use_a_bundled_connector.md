---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/spark_data_sources/01_Use_a_bundled_connector"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark data sources - Use a bundled connector

[← overview](<_index.md>) · [Use a JDBC Unity Catalog connection →](<02_Use_a_JDBC_Unity_Catalog_connectio.md>) · section 1/5 of [Spark data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/5)** - Learn how to read from and write to external data sources using the Spark Data Source API in Azure Databricks, including bundled connectors, JDBC Unity Catalog connections, custom connectors, and PySpark data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Databricks Runtime includes optimized connectors for common data sources. See [Supported bundled connectors](#supported-connectors) for the complete list.

Bundled connectors use `host` and `port` as separate options instead of a full JDBC URL string.

### Read data using a pass-through query

Using the `query` option ensures that filter and join logic executes on the source database before data reaches Spark. For governed read access with automatic query pushdown and Unity Catalog permission delegation through views, consider [remote queries](<../remote_queries/_index.md>) instead.

```python
df = (spark.read
  .format("sqlserver")
  .option("host", "<your-sql-server-instance>.database.windows.net")
  .option("user", dbutils.secrets.get(scope="<scope>", key="<user>"))
  .option("password", dbutils.secrets.get(scope="<scope>", key="<password>"))
  .option("database", "<database-name>")
  .option("query", "SELECT id, name FROM users WHERE active = 1")
  .load())
```

### Write data

Specify a write mode with `.mode()` to control how data is written. Use `append` to add rows to an existing table or `overwrite` to replace its contents.

```python
(df.write
  .format("sqlserver")
  .mode("overwrite")
  .option("host", "<your-sql-server-instance>.database.windows.net")
  .option("user", dbutils.secrets.get(scope="<scope>", key="<user>"))
  .option("password", dbutils.secrets.get(scope="<scope>", key="<password>"))
  .option("database", "<database-name>")
  .option("dbtable", "<table-name>")
  .save())
```
