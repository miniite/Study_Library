---
id: "TOOLS/Databricks/MS_Learn/15_Machine_learning/connect_spark_ray/04_Connect_external_Ray_applications"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/15_Machine_learning"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Combine Ray and Spark in the same environment on Azure Databricks - Connect external Ray applications to Databricks

[← Write data from Ray core applications to Spark](<03_Write_data_from_Ray_core_applicati.md>) · [overview ↑](<_index.md>) · section 4/4 of [Combine Ray and Spark in the same environment on Azure Databricks](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/4)** - Using Ray and Spark engines on Databricks provides a powerful solution for distributing nearly any Python application.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray](https://learn.microsoft.com/en-us/azure/databricks/machine-learning/ray/connect-spark-ray); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Create Ray dataset from Databricks warehouse query

For Ray 2.8.0 and above, to connect Ray applications outside of Azure Databricks to tables inside Azure Databricks, you can call the `ray.data.read_databricks_tables` API to load data from a Unity Catalog table.

First, set the `DATABRICKS_TOKEN` environment variable to your SQL warehouse access token. If you're not running your program on Databricks Runtime, also set the `DATABRICKS_HOST` environment variable to the Databricks workspace URL, as shown in the following:

```bash
export DATABRICKS_HOST=adb-<workspace-id>.<random-number>.azuredatabricks.net
```

Then, call `ray.data.read_databricks_tables()` to read from the SQL warehouse.

```python
import ray

ray_dataset = ray.data.read_databricks_tables(
    warehouse_id='...',  # Databricks SQL warehouse ID
    catalog='catalog_1',  # Unity Catalog name
    schema='db_1',  # Schema name
    query="SELECT title, score FROM movie WHERE year >= 1980",
)
```

Warning

Databricks warehouses can only cache query results for approximately 2 hours. For long-running workloads, call the `ray.data.Dataset.materialize` method to materialize the Ray dataset to Ray distributed object store.

### Create Ray dataset from Databricks OpenSharing table

You can also read data from Azure Databricks [OpenSharing tables](<../../10_Data_sharing/opensharing/_index.md>). Reading from OpenSharing tables is more reliable than reading from a Databricks warehouse cache.

The `ray.data.read_delta_sharing_tables` API is available on Ray 2.33 and above.

```python
import ray

ds = ray.data.read_delta_sharing_tables(
    url=f"<profile-file-path>#<share-name>.<schema-name>.<table-name>",
    limit=100000,
    version=1,
)
```

## Best Practices

- Always use the techniques described in the Ray cluster best practice guide to ensure the cluster is fully utilized.
- Consider using Unity Catalog volumes to store output data in a non-tabular format and provide governance.
- Ensure that the `num_cpus_worker_node` configuration is set so that the number of CPU cores matches that of the Spark worker node. Similarly, set `num_gpus_worker_node` to the number of GPUs per Spark worker node. In this configuration, each Spark worker node launches one Ray worker node that fully utilizes the resources of the Spark worker node.

## Limitations

Unity Catalog currently does not share credentials for writing to tables from non-Spark writers. Therefore, all data being written to a Unity Catalog table from a Ray Core task will require that the data be persisted and then read with Spark, or Databricks Connect must be set up within the Ray task.
