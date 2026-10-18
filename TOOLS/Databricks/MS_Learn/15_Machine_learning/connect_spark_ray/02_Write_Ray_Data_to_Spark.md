---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/connect_spark_ray/02_Write_Ray_Data_to_Spark"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Combine Ray and Spark in the same environment on Azure Databricks - Write Ray Data to Spark

[← Create a distributed Ray dataset from a Spark DataFrame](<01_Create_a_distributed_Ray_dataset_f.md>) · [Write data from Ray core applications to Spark →](<03_Write_data_from_Ray_core_applicati.md>) · section 2/4 of [Combine Ray and Spark in the same environment on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/4)** - Using Ray and Spark engines on Databricks provides a powerful solution for distributing nearly any Python application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

To write Ray data to Spark, you must write the dataset to a location that Spark can access.

In Databricks Runtime ML below 15.0, you can write directly to an object store location using the Ray Parquet writer, `ray_dataset.write_parquet()` from the `ray.data` module. Spark can read this Parquet data with native readers.

For Unity Catalog enabled workspaces, use the `ray.data.Dataset.write_databricks_table` function to write to a Unity Catalog table.

This function temporarily stores the Ray dataset in Unity Catalog Volumes, reads from Unity Catalog volumes with Spark, and finally writes to a Unity Catalog table. Before calling `ray.data.Dataset.write_databricks_table` function, ensure that the environment variable `"RAY_UC_VOLUMES_FUSE_TEMP_DIR"` is set to a valid and accessible Unity Catalog volume path, like `"/Volumes/MyCatalog/MySchema/MyVolume/MyRayData"`.

```python
ds = ray.data
ds.write_databricks_table()
```

For workspaces that do not have Unity Catalog enabled, you can manually store a Ray Data dataset as a temporary file, such as a Parquet file in DBFS, and then read the data file with Spark.

```python
ds.write_parquet(tmp_path)
df = spark.read.parquet(tmp_path)
df.write.format("delta").saveAsTable(table_name)
```
