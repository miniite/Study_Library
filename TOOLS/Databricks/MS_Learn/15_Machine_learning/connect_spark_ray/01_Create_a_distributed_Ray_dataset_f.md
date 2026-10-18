---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/connect_spark_ray/01_Create_a_distributed_Ray_dataset_f"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Combine Ray and Spark in the same environment on Azure Databricks - Create a distributed Ray dataset from a Spark DataFrame

[← overview](<_index.md>) · [Write Ray Data to Spark →](<02_Write_Ray_Data_to_Spark.md>) · section 1/4 of [Combine Ray and Spark in the same environment on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 1/4)** - Using Ray and Spark engines on Databricks provides a powerful solution for distributing nearly any Python application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To create a distributed Ray dataset from a Spark DataFrame, you can use the `ray.data.from_spark()` function to directly read a Spark DataFrame from Ray without needing to write the data to any location.

In-memory Spark to Ray transfers are available on Databricks Runtime ML 15.0 and above.

To enable this feature, you must do the following:

- Set the Spark cluster config `spark.databricks.pyspark.dataFrameChunk.enabled` to `true` before starting your cluster.

```python
import ray.data

source_table = "my_db.my_table"

# Read a Spark DataFrame from a Delta table in Unity Catalog
df = spark.read.table(source_table)
ray_ds = ray.data.from_spark(df)
```

Warning

Autoscaling Spark clusters (including those using spot instances) must set the `use_spark_chunk_api` parameter to `False` to use the `from_spark()` function. Otherwise, the API call will result in cache misses because the cache on a Spark executor is lost when the executor terminates.

```python
ray_ds = ray.data.from_spark(df, use_spark_chunk_api=False)
```
