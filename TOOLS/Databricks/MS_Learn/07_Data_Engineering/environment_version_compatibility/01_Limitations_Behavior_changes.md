---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_version_compatibility/01_Limitations_Behavior_changes"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Environment version compatibility - Limitations + Behavior changes

[← overview](<_index.md>) · [Compatibility scan →](<02_Compatibility_scan.md>) · section 1/4 of [Environment version compatibility](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Limitations, behavior changes, compatibility scan, and event reference for environment versions on Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

## Limitations

Environment versions are not yet compatible with all pipeline functionality. A pipeline run with an environment version set fails if the pipeline's Python code does any of the following:

- Mutates Spark session state inside a function decorated with a pipelines decorator. Examples include `spark.conf.set(...)`, `spark.sql("USE CATALOG ...")`, and `createOrReplaceTempView`.
- Uses PySpark APIs that are unavailable in Spark Connect, including `SparkContext`, `RDD`, `SQLContext`, and any Py4J APIs. See [What is supported in Spark Connect](https://spark.apache.org/docs/latest/spark-connect-overview.html#what-is-supported).

If enabling an environment version on a pipeline causes it to fail, disabling the environment version returns the pipeline to its previous state.

Spark Connect has a small number of behavior differences from the classic PySpark runtime. See [Spark Connect vs. classic Spark](<../../22_Apache_Spark/connect_vs_classic.md>) for the full reference. The [Compatibility scan](#detect) detects these patterns ahead of time and blocks migration until they are addressed, so you can find and fix them before they affect production data.

In a pipeline, the most common situations where behavior may differ are:

- [Interleaved DataFrame construction and session mutation](#behavior-interleaved)
- [UDFs that reference mutable Python state](#behavior-udf-state)

### Interleaved DataFrame construction and session mutation

When a pipeline constructs a DataFrame, then mutates Spark session state (for example, changes the default catalog or schema, sets a config, replaces a temp view, or re-registers a UDF), then uses the DataFrame:

- Without an environment version, the DataFrame uses the **pre-mutation** session state.
- With an environment version, the DataFrame uses the **post-mutation** session state.

For example:

```python
from pyspark import pipelines as dp

spark.createDataFrame([(1, "Original Row")], ["id", "data"]) \
  .createOrReplaceTempView("my_view")

df = spark.sql("SELECT * FROM my_view")

spark.createDataFrame([(2, "Replaced Row")], ["id", "data"]) \
  .createOrReplaceTempView("my_view")

@dp.materialized_view
def mytable():
  return df
```

Without an environment version, `mytable` contains `[(1, "Original Row")]`. With an environment version, `mytable` contains `[(2, "Replaced Row")]`.

### UDFs that reference mutable Python state

When a UDF references a Python global variable whose value changes after the UDF is defined:

- Without an environment version, the UDF uses the **latest** value of the variable.
- With an environment version, the UDF uses the **value at the time the UDF was defined**.

For example:

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col, udf

suffix = "a"

@udf
def my_udf(s):
  return s + suffix

suffix = "b"

@dp.materialized_view
def my_mv():
  return spark.createDataFrame([("alex",)], ["name"]).select(my_udf(col("name")))
```

Without an environment version, `my_mv` contains `[("alex_b",)]`. With an environment version, `my_mv` contains `[("alex_a",)]`.

If a pipeline relies on either pattern, audit it before enabling an environment version.
