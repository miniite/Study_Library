---
id: "TOOLS/Databricks/MS_Learn/06_Data_guides/spark_data_sources/03_Use_a_custom_connector_on_dedicate"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/06_Data_guides"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Spark data sources - Use a custom connector on dedicated compute

[← Use a JDBC Unity Catalog connection](<02_Use_a_JDBC_Unity_Catalog_connectio.md>) · [Compare integration strategies →](<04_Compare_integration_strategies.md>) · section 3/5 of [Spark data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/5)** - Learn how to read from and write to external data sources using the Spark Data Source API in Azure Databricks, including bundled connectors, JDBC Unity Catalog connections, custom connectors, and PySpark data sources.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources](https://learn.microsoft.com/en-us/azure/databricks/connect/spark-data-sources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

On dedicated (classic) compute, you can install third-party Spark data source connectors or JDBC drivers that are not bundled with Databricks Runtime.

Use this approach when:

- You need a third-party Spark connector for systems such as MongoDB, Cassandra, Couchbase, or Elasticsearch.
- You need a specific driver version that is not bundled in the runtime.
- You want to install a JDBC driver directly on the cluster without setting up a Unity Catalog connection.

### Install a connector or driver

Install the library on your cluster through **Compute** > **your cluster** > **Libraries** > **Install new**. You can use Maven coordinates directly without downloading or uploading any JARs. Restart the cluster for the library to take effect.

### Read data

Once the connector is installed, use the connector's format name and its required connection options to read data.

```python
df = (spark.read
  .format("mongodb")
  .option("connection.uri", "mongodb://<hostname>:27017")
  .option("database", "<database-name>")
  .option("collection", "<collection-name>")
  .load())
```

### Write data

Use the same format name and connection options to write data back to the source.

```python
(df.write
  .format("mongodb")
  .mode("overwrite")
  .option("connection.uri", "mongodb://<hostname>:27017")
  .option("database", "<database-name>")
  .option("collection", "<collection-name>")
  .save())
```

### Considerations

Keep the following in mind when using custom connectors on dedicated compute.

- The driver or connector is available only on the cluster where it is installed.
- Custom third-party Spark JARs are not supported on Databricks SQL, serverless, or standard access mode compute. For those compute types, use bundled connectors or JDBC Unity Catalog connections.

## PySpark custom data sources

The Python DataSource API lets you build custom data connectors entirely in Python, without JARs or JVM-based libraries. Use this when you need to connect to REST APIs, SaaS applications, or any system without a JDBC interface, or when you want to generate synthetic data programmatically. The API supports both batch and streaming reads and writes.

Note

PySpark custom data sources require Databricks Runtime 15.4 LTS or above.

For setup, examples, and API reference, see [PySpark custom data sources](<../../22_Apache_Spark/datasources/_index.md>).
