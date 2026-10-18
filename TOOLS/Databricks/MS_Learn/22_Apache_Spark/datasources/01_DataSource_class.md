---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/datasources/01_DataSource_class"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark custom data sources - DataSource class

[← overview](<_index.md>) · [Example 1: Create a PySpark DataSource for batch query →](<02_Example_1_Create_a_PySpark_DataSou.md>) · section 1/7 of [PySpark custom data sources](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/7)** - Learn about PySpark custom data sources on Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources](https://learn.microsoft.com/en-us/azure/databricks/pyspark/datasources); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The PySpark [DataSource](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasource) is a base class that provides methods to create data readers and writers.

### Implement the data source subclass

Depending on your use case, the following must be implemented by any subclass to make a data source either readable, writable, or both:

| Property or Method | Description |
| --- | --- |
| `name` | Required. The name of the data source |
| `schema` | Required. The schema of the data source to be read or written |
| `reader()` | Must return a [`DataSourceReader`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcereader) to make the data source readable (batch) |
| `writer()` | Must return a [`DataSourceWriter`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcewriter) to make the data sink writeable (batch) |
| `streamReader()` or `simpleStreamReader()` | Must return a [`DataSourceStreamReader`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcestreamreader) to make the data stream readable (streaming) |
| `streamWriter()` | Must return a [`DataSourceStreamWriter`](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/datasourcestreamwriter) to make the data stream writeable (streaming) |

Note

The user-defined `DataSource`, `DataSourceReader`, `DataSourceWriter`, `DataSourceStreamReader`, `DataSourceStreamWriter`, and their methods must be serializable. In other words, they must be a dictionary or nested dictionary that contains a primitive type.

### Register the data source

After implementing the interface, you must register it, then you can load or otherwise use it as shown in the following example:

```python
# Register the data source
spark.dataSource.register(MyDataSourceClass)

# Read from a custom data source
spark.read.format("my_datasource_name").load().show()
```
