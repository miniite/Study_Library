---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/definition_function"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/definition-function"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Functions to define datasets

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/definition-function)

<!-- explainer:start -->
> **From Microsoft Learn** - Define Lakeflow pipelines datasets with Python functions and decorators that return an Apache Spark DataFrame from a `spark.read` or `spark.readStream` query.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/definition-function](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/definition-function); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The `pyspark.pipelines` (here aliased as `dp`) module implements much of its core functionality using decorators. These decorators accept a function that defines either a streaming or batch query and returns an Apache Spark DataFrame. The following syntax shows a simple example for defining a pipeline dataset:

```python
from pyspark import pipelines as dp

@dp.table()
def function_name(): # This is the function decorated
  return (<query>) # This is the query logic that defines the dataset
```

The following sections describe the functions and queries that define datasets in pipelines. For a complete list of available decorators, see [Pipeline developer reference](<developer.md>).

The functions you use to define datasets should not include arbitrary Python logic unrelated to the dataset, including calls to third-party APIs. Pipelines run these functions multiple times during planning, validation, and updates. Including arbitrary logic can lead to unexpected results.

## Read data to begin a dataset definition

Functions used to define pipeline datasets typically begin with a `spark.read` or `spark.readStream` operation. These read operations return a static or streaming DataFrame object you use to define additional transformations before returning the DataFrame. Other examples of spark operations that return a DataFrame include `spark.table`, or `spark.range`.

Functions should never reference DataFrames defined outside the function. Attempting to reference DataFrames defined at a different scope might result in unexpected behavior. For an example of a metaprogramming pattern for creating multiple tables, see [Create tables in a `for` loop](<python_dev/_index.md>).

The following examples show the basic syntax for reading data using batch or streaming logic:

```python
from pyspark import pipelines as dp

# Batch read on a table
@dp.materialized_view()
def function_name():
  return spark.read.table("catalog_name.schema_name.table_name")

# Batch read on a path
@dp.materialized_view()
def function_name():
  return spark.read.format("parquet").load("/Volumes/catalog_name/schema_name/volume_name/data_path")

# Streaming read on a table
@dp.table()
def function_name():
  return spark.readStream.table("catalog_name.schema_name.table_name")

# Streaming read on a path
@dp.table()
def function_name():
  return (spark.readStream
    .format("cloudFiles")
    .option("cloudFiles.format", "parquet")
    .load("/Volumes/catalog_name/schema_name/volume_name/data_path")
  )
```

If you need to read data from an external REST API, implement this connection using a Python custom data source. See [PySpark custom data sources](<../22_Apache_Spark/datasources/_index.md>).

Note

It is possible to create arbitrary Apache Spark DataFrames from Python collections of data, including pandas DataFrames, dicts, and lists. These patterns might be useful during development and testing, but most production pipeline dataset definitions should begin by loading data from files, an external system, or an existing table or view.

## Chaining transformations

Pipelines support nearly all Apache Spark DataFrame transformations. You can include any number of transformations in your dataset definition function, but you should ensure that the methods you use always return a DataFrame object.

If you have an intermediary transformation that drives several downstream workloads but you don't need to materialize it as a table, use `@dp.temporary_view()` to add a temporary view to your pipeline. You can then reference this view using `spark.read.table("temp_view_name")` in multiple downstream dataset definitions. The following syntax demonstrates this pattern:

```python
from pyspark import pipelines as dp

@dp.temporary_view()
def a():
  return spark.read.table("source").filter(...)

@dp.materialized_view()
def b():
  return spark.read.table("a").groupBy(...)

@dp.materialized_view()
def c():
  return spark.read.table("a").groupBy(...)
```

This ensures that the pipeline has full awareness of the transformations in your view during pipeline planning and prevents potential issues related to arbitrary Python code running outside dataset definitions.

Within your function, you can chain DataFrames together to make new DataFrames without writing incremental results as views, materialized views, or streaming tables, as in the following example:

```python
from pyspark import pipelines as dp

@dp.table()
def multiple_transformations():
  df1 = spark.read.table("source").filter(...)
  df2 = df1.groupBy(...)
  return df2.filter(...)
```

If all your DataFrames perform their initial reads using batch logic, your return result is a static DataFrame. If you have any queries that are streaming, your return result is a streaming DataFrame.

## Return a DataFrame

Use `@dp.table` to create a streaming table from the results of a streaming read. Use `@dp.materialized_view` to create a materialized view from the results of a batch read. Most other decorators work on both streaming and static DataFrames, while a few require a streaming DataFrame.

The function used to define a dataset must return a Spark DataFrame. Never use methods that save or write to files or tables as part of your pipeline dataset code.

Examples of Apache Spark operations that should never be used in pipeline code:

- `collect()`
- `count()`
- `toPandas()`
- `save()`
- `saveAsTable()`
- `start()`
- `toTable()`

Note

Pipelines also support using Pandas on Spark for dataset definition functions. See [Pandas API on Spark](<../22_Apache_Spark/pandas_on_spark.md>).

## Use SQL in a Python pipeline

PySpark supports the `spark.sql` operator to write DataFrame code using SQL. When you use this pattern in pipeline source code, it compiles to materialized views or streaming tables.

The following code example is equivalent to using `spark.read.table("catalog_name.schema_name.table_name")` for the dataset query logic:

```python
@dp.materialized_view
def my_table():
  return spark.sql("SELECT * FROM catalog_name.schema_name.table_name")
```

## `dlt.read` and `dlt.read_stream` (legacy)

The older `dlt` module includes `dlt.read()` and `dlt.read_stream()` functions that were introduced to support functionality in the legacy pipeline publishing mode. These methods are supported, but Databricks recommends always using the `spark.read.table()` and `spark.readStream.table()` functions because of the following:

- The `dlt` functions have limited support for reading datasets defined outside of the current pipeline.
- The `spark` functions support specifying options, such as `skipChangeCommits`, to read operations. Specifying options is not supported by the `dlt` functions.
- The `dlt` module has itself been replaced by the `pyspark.pipelines` module. Databricks recommends using `from pyspark import pipelines as dp` to import `pyspark.pipelines` for use when writing pipelines code in Python.
