---
id: "TOOLS/Databricks/MS_Learn/22_Apache_Spark/basics/06_Save_your_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/22_Apache_Spark"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# PySpark basics - Save your data

[← Visualize your DataFrame](<05_Visualize_your_DataFrame.md>) · [overview ↑](<_index.md>) · section 6/6 of [PySpark basics](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 6/6)** - Discover everything you need to know to quickly start using PySpark.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics](https://learn.microsoft.com/en-us/azure/databricks/pyspark/basics); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

Once you have transformed your data, you can save it using the `DataFrameWriter` methods. A complete list of these methods can be found in [DataFrameWriter](https://learn.microsoft.com/en-us/azure/databricks/pyspark/reference/classes/dataframewriter). The following sections show how to save your DataFrame as a table and as a collection of data files.

### Save your DataFrame as a table

To save your DataFrame as a table in Unity Catalog, use the `write.saveAsTable` method and specify the path in the format `<catalog-name>.<schema-name>.<table-name>`.

```python
df_joined.write.saveAsTable(f"{catalog_name}.{schema_name}.{table_name}")
```

### Write your DataFrame as CSV

To write your DataFrame to `*.csv` format, use the `write.csv` method, specifying the format and options. By default if data exists at the specified path the write operation fails. You can specify one of the following modes to take a different action:

- `overwrite` overwrites all existing data in the target path with the DataFrame contents.
- `append` appends contents of the DataFrame to data in the target path.
- `ignore` silently fails the write if data exists in the target path.

The following example demonstrates overwriting data with DataFrame contents as CSV files:

```python
# Assign this variable your file path
file_path = ""

(df_joined.write
  .format("csv")
  .mode("overwrite")
  .write(file_path)
)
```

## Additional resources

To leverage more Spark capabilities on Databricks, see:

- [Visualizations](<../../23_Developers/python/02_Python_APIs.md#visualizations>)
- [Automation with jobs](<../../23_Developers/python/02_Python_APIs.md#jobs>)
- [IDEs and SDKs](<../../23_Developers/python/_index.md>)
- [UDFs (User Defined Functions)](<../../23_Developers/udf/_index.md>)
- [Structured Streaming](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html#overview)
- [Machine Learning Library (MLlib)](https://spark.apache.org/docs/latest/ml-guide.html#overview)
