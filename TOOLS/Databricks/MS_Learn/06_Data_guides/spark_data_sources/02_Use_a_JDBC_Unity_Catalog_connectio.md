---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/spark_data_sources/02_Use_a_JDBC_Unity_Catalog_connectio"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark data sources - Use a JDBC Unity Catalog connection

[← Use a bundled connector](<01_Use_a_bundled_connector.md>) · [Use a custom connector on dedicated compute →](<03_Use_a_custom_connector_on_dedicate.md>) · section 2/5 of [Spark data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/5)** - Learn how to read from and write to external data sources using the Spark Data Source API in Azure Databricks, including bundled connectors, JDBC Unity Catalog connections, custom connectors, and PySpark data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a source-specific connector is not bundled, or if you want to use a specific JDBC driver version, use a JDBC Unity Catalog connection. This lets you centralize credential management and bring your own JDBC driver.

A JDBC Unity Catalog connection offers several advantages over using a bundled connector or raw JDBC driver directly. With a JDBC Unity Catalog connection, you can:

- Bring your own JDBC driver JAR for any database that supports JDBC.
- Create the connection once and reuse it across serverless, standard, and dedicated compute.
- Utilize governed access to the data source using a Unity Catalog connection object.
- Hide connection credentials from the querying user.
- Read from and write to external databases through the Spark Data Source API.

To use a JDBC Unity Catalog connection, specify `databricks.connection` in your Spark options:

```python
df = (spark.read
  .format("jdbc")
  .option("databricks.connection", "<connection-name>")
  .option("query", "SELECT * FROM external_table")
  .load())
```

For setup instructions, see [JDBC connection](<../jdbc_connection/_index.md>).
