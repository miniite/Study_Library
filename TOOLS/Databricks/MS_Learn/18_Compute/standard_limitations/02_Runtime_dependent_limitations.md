---
id: "TOOLS/Databricks/MS_Learn/18_Compute/standard_limitations/02_Runtime_dependent_limitations"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Standard compute requirements and limitations - Runtime-dependent limitations

[← Current standard compute limitations](<01_Current_standard_compute_limitatio.md>) · [Spark configuration limitations →](<03_Spark_configuration_limitations.md>) · section 2/3 of [Standard compute requirements and limitations](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 2/3)** - Learn about limitations and requirements for standard compute access mode.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations](https://learn.microsoft.com/en-us/azure/databricks/compute/standard-limitations); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following limitations have been resolved through runtime updates, but might still apply to your workload if you use an older runtime.

### Language support

| Feature | Required Databricks Runtime version |
| --- | --- |
| Scala | 13.3 or above |
| All runtime-bundled Java and Scala libraries available by default | 15.4 LTS or above (for 15.3 or below, set `spark.databricks.scala.kernel.fullClasspath.enabled=true`) |

### Spark API support

| Feature | Required Databricks Runtime version |
| --- | --- |
| Spark ML | 17.0 or above |
| Python: `SparkContext (sc)`, `spark.sparkContext`, `sqlContext` | 14.0 or above |
| Scala `Dataset` ops: `map`, `mapPartitions`, `foreachPartition`, `flatMap`, `reduce`, `filter` | 15.4 LTS or above |

### UDF support

| Feature | Required Databricks Runtime version |
| --- | --- |
| `applyInPandas`, `mapInPandas` | 14.3 LTS or above |
| Scala scalar UDFs and Scala UDAFs | 14.3 LTS or above |
| Import modules from Git folders, workspace files, or volumes in PySpark UDFs | 14.3 LTS or above |
| Use custom versions of `grpc`, `pyarrow`, or `protobuf` in PySpark UDFs via notebook- or compute-scoped libraries | 14.3 LTS or above |
| Non-scalar Python and Pandas UDFs, including UDAFs, UDTFs, and Pandas on Spark | 14.3 LTS or above |
| Python scalar UDFs and Pandas UDFs | 13.3 LTS or above |

### Streaming support

| Feature | Required Databricks Runtime version |
| --- | --- |
| `transformWithStateInPandas` | 16.3 or above |
| `applyInPandasWithState` | 14.3 LTS or above |
| Scala `foreach` | 16.1 or above |
| Scala `foreachBatch` and `flatMapGroupsWithState` | 16.2 or above |
| Scala `from_avro` | 14.2 or above |
| Kafka options `kafka.ssl.truststore.location` and `kafka.ssl.keystore.location` (specified location must be an external location managed by Unity Catalog) | 13.3 LTS or above |
| Scala `StreamingQueryListener` | 16.1 or above |
| Python `StreamingQueryListener` interacting with Unity Catalog-managed objects | 14.3 LTS or above |

Additionally, for Python, `foreachBatch` has the following behavior changes on Databricks Runtime 14.0 and above:

- `print()` commands write output to the driver logs.
- You cannot access the `dbutils.widgets` submodule inside the function.
- Any files, modules, or objects referenced in the function must be serializable and available on Spark.

### Network and file system support

| Feature | Required Databricks Runtime version |
| --- | --- |
| Connections to ports other than 80 and 443 | 12.2 LTS or above |
