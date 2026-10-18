---
id: "TOOLS/Databricks/MS_Learn/23_Developers/udf_0f2953/01_Define_a_UDF"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# User-defined functions in Databricks Connect for Python - Define a UDF

[← overview](<_index.md>) · [Manage UDF dependencies →](<02_Manage_UDF_dependencies.md>) · section 1/4 of [User-defined functions in Databricks Connect for Python](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Learn about how to use user-defined functions (UDFs) with Databricks Connect for Python.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf](https://learn.microsoft.com/en-us/azure/databricks/dev-tools/databricks-connect/python/udf); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a UDF in Databricks Connect for Python, use one of the following supported functions:

- PySpark user-defined functions
  - [pyspark.sql.udf](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.udf.html)
  - [pyspark.sql.pandas\_udf](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.pandas_udf.html)
  - [pyspark.sql.udtf](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.functions.udtf.html)
  - [pyspark.sql.DataFrame.mapInPandas](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.mapInPandas.html)
  - [pyspark.sql.DataFrame.mapInArrow](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.DataFrame.mapInArrow.html)
  - [pyspark.sql.GroupedData.applyInPandas](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.GroupedData.applyInPandas.html)
  - [pyspark.sql.GroupedData.applyInArrow](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.GroupedData.applyInArrow.html)
  - [pyspark.sql.PandasCogroupedOps.applyInPandas](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.PandasCogroupedOps.applyInPandas.html)
  - [pyspark.sql.PandasCogroupedOps.applyInArrow](https://spark.apache.org/docs/latest/api/python/reference/pyspark.sql/api/pyspark.sql.PandasCogroupedOps.applyInArrow.html)
- PySpark streaming functions
  - [pyspark.sql.streaming.DataStreamWriter.foreach](https://spark.apache.org/docs/latest/api/python/reference/pyspark.ss/api/pyspark.sql.streaming.DataStreamWriter.foreach.html)
  - [pyspark.sql.streaming.DataStreamWriter.foreachBatch](https://spark.apache.org/docs/latest/api/python/reference/pyspark.ss/api/pyspark.sql.streaming.DataStreamWriter.foreachBatch.html)
  - [pyspark.sql.streaming.StatefulProcessor](https://docs.databricks.com/aws/en/stateful-applications)

For example, the following Python sets up a simple UDF that squares the values in a column.

```python
from pyspark.sql.functions import col, udf
from pyspark.sql.types import IntegerType
from databricks.connect import DatabricksSession

@udf(returnType=IntegerType())
def double(x):
    return x * x

spark = DatabricksSession.builder.getOrCreate()

df = spark.range(1, 2)
df = df.withColumn("doubled", double(col("id")))

df.show()
```
