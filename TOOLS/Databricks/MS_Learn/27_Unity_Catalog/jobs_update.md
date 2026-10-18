---
id: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog/jobs_update"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/27_Unity_Catalog"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/jobs-update"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Update jobs when you upgrade legacy workspaces to Unity Catalog

**Learn page** · `reference` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/jobs-update)

<!-- explainer:start -->
> **From Microsoft Learn** - Learn how to update jobs when you upgrade legacy Azure Databricks workspaces to Unity Catalog.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/jobs-update](https://learn.microsoft.com/en-us/azure/databricks/data-governance/unity-catalog/jobs-update); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When you [upgrade legacy workspaces to Unity Catalog](<upgrade/_index.md>), you might need to update existing jobs to reference upgraded tables and filepaths. The main table on this page lists typical scenarios and suggestions for updating your jobs. Scenarios that require code examples link to the [Detailed scenarios](#detailed-scenarios) section.

For a demo of updating jobs to Unity Catalog, see [Upgrading a Job to Unity Catalog](https://app.getreprise.com/launch/m6ErgVn/).

## Overview of scenarios

| **Scenario** | **Solution** |
| --- | --- |
| Job uses custom libraries through an init script or cluster-defined libraries. A custom library would be defined as a non-publicly available `pip` package or jar that performs Apache Spark or SQL read or write operations embedded in its code. | Modify the custom library to ensure that:   - Database names are three-level namespaced. - Mount points are not used in code. |
| Job reads from or writes to a Hive metastore table. | - Evaluate setting the default catalog in the job cluster Spark config: `spark.databricks.sql.initial.catalog.name my_catalog` - Evaluate if the workspace default catalog can be set to other than hive\_metastore so the job code does not have to be changed. - Otherwise change job code to rename two-level namespaces to three-level namespaces of the appropriate table. - If the job is using pure SQL, consider adding a `USE CATALOG` statement. |
| Job reads from or writes to paths that are subfolders of tables (not supported in Unity Catalog). | - Change code to read from the table with a predicate on the partition column. - Change code to write to the table with `overwriteByPartition` or other appropriate option. |
| Job reads from or writes to mount paths that are Unity Catalog tables. | - Change code to refer to the correct three-level namespaced table. - If the table is not registered, or will not be, the code still needs to be modified to write to a volume path instead of a mount path. |
| Job reads or writes files (not tables) using mount paths. | Change code to write to a volume location instead. |
| Job is a streaming job that uses `applyInPandasWithState`. | Not currently supported. Consider rewriting if possible, or do not attempt to refactor this job until support is provided. |
| Job is a streaming job that uses continuous processing mode. | Continuous processing mode is experimental in Spark and is not supported in Unity Catalog. Refactor the job to use structured streaming. If this is not possible, consider keeping the job running against Hive metastore. |
| Job is a streaming job that uses checkpoint directories. | - Move checkpoint directories to volumes. - Change code in the notebook to use a volume path. - Job owner should have read-write on that path. - Stop job. - Move checkpoint to the new volume location. - Restart job. |
| Job has a cluster definition below Databricks Runtime 11.3. | - Change job cluster definition to Databricks Runtime 11.3 or above. - Change job cluster definition to use a designated or standard access mode. |
| Job has notebooks that interact with storage or tables. | The service principal that the job was running as must be provided with read and write access to requisite resources in Unity Catalog, such as volumes, tables, external locations, and so forth. |
| Job is a Lakeflow pipeline. | - Change the job cluster to Databricks Runtime 13.1 or above. - Stop the Lakeflow pipeline job. - Move the data to a Unity Catalog managed table. - Change the Lakeflow pipeline job definition to use the new Unity Catalog managed table. - Restart the Lakeflow pipeline job. |
| Job uses non-storage cloud services (such as AWS Kinesis) with an instance profile for authentication. | Modify the code to use Unity Catalog service credentials, which govern the credentials capable of interacting with non-storage cloud services by generating temporary credentials usable by the SDKs. |
| Job uses Scala. | - If below Databricks Runtime 13.3, run on dedicated compute. - Standard clusters are supported on Databricks Runtime 13.3 and above. |
| Job has notebooks which use Scala UDFs. | - If below Databricks Runtime 13.3, run on dedicated compute. - Standard clusters are supported on Databricks Runtime 14.2. |
| Job has tasks which use MLR. | Run on dedicated compute. |
| Job has cluster configuration that relies on global init scripts. | - Use Databricks Runtime 13.3 or above for full support. - Modify to use cluster-scoped init scripts or cluster policies. Scripts, files, and packages must be installed on Unity Catalog volumes to run. |
| Job uses jars/Maven, Spark extensions, or custom data sources (from Spark). | - Use Databricks Runtime 13.3 or above. - Use cluster policies to install libraries. |
| Job has notebooks with PySpark UDFs. | Use Databricks Runtime 13.2 or above. |
| Job has notebooks with Python code that makes network calls. | Use Databricks Runtime 12.2 or above. |
| Job has notebooks with Pandas UDFs (scalar). | Use Databricks Runtime 13.2 or above. |
| Job will use Unity Catalog Volumes. | Use Databricks Runtime 13.3 or above. |
| Job uses `spark.catalog.X` (`tableExists`, `listTables`, `setDefaultCatalog`) on a shared cluster. | See [Job notebooks use spark.catalog.X on a shared cluster](#spark-catalog-x). |
| Job uses `dbutils...getContext().toJson()` on a shared cluster. | Use `.safeToJson()` instead of `.toJson()` when accessing the command context (for example, to retrieve a job ID). This provides a subset of information that can be securely shared on a shared cluster. Requires Databricks Runtime 13.3 LTS+ |
| Job uses `spark.udf.registerJavaFunction` on a shared cluster. | - Use Databricks Runtime 14.3 LTS or above. - For notebooks and jobs, use a `%scala` cell to register the Scala UDF using `spark.udf.register`. Because Python and Scala share the execution context, the Scala UDF is available from Python as well. - For customers using IDEs (using Databricks Connect v2), you can rewrite the UDF as a Unity Catalog Python UDF. You can now also register Scala and Java UDFs in Unity Catalog. See [Scala and Java user-defined functions (UDFs) in Unity Catalog](<../23_Developers/scala_java_uc/_index.md>). |
| Job uses `sc.parallelize` and `spark.read.json()` on a shared cluster. | See [Job notebooks use sc.parallelize and spark.read.json() on a shared cluster](#sc-parallelize). |
| Job uses `sc.emptyRDD()` to create empty DataFrames on a shared cluster. | See [Job notebooks create empty DataFrames using sc.emptyRDD() on a shared cluster](#sc-empty-rdd). |
| Job uses RDD `mapPartitions` on a shared cluster. | Unity Catalog shared clusters use Spark Connect for communication between Python and Scala programs and the Spark Server, making RDDs no longer accessible. A typical use case for RDDs is to execute expensive initialization logic only once and then perform cheaper operations per row, such as calling an external service or initializing encryption logic. Rewrite RDD operations using the DataFrame API and PySpark native Arrow UDFs. |
| Job uses SparkContext (`sc`) and `sqlContext` on a shared cluster. | `sc` and `sqlContext` are not available by design due to Unity Catalog shared cluster architecture and SparkConnect. Use the `spark` variable to interact with the SparkSession instance. The Spark JVM cannot be accessed directly from the Python or Scala REPL — only through Spark commands. `sc._jvm` commands will fail by design. The following `sc` commands are not supported: `emptyRDD`, `range`, `init_batched_serializer`, `parallelize`, `pickleFile`, `textFile`, `wholeTextFiles`, `binaryFiles`, `binaryRecords`, `sequenceFile`, `newAPIHadoopFile`, `newAPIHadoopRDD`, `hadoopFile`, `hadoopRDD`, `union`, `runJob`, `setSystemProperty`, `uiWebUrl`, `stop`, `setJobGroup`, `setLocalProperty`, `getConf` |
| Job uses `sparkContext.getConf` on a shared cluster. | `sparkContext`, `df.sparkContext`, `sc.sparkContext`, and similar APIs are not available by design. Use `spark.conf` instead. |
| Job uses `sc.setJobDescription()` on a shared cluster. | `sc.setJobDescription("String")` is not available by design due to Unity Catalog shared cluster architecture and SparkConnect. Use `spark.addTag()` to attach a tag, and `getTags()` and `interruptTag(tag)` to act on the presence or absence of a tag. Requires Databricks Runtime 14.1+ |
| Job uses `sc.setLogLevel()` on a shared cluster. | On shared clusters, the Spark Context is not accessible for setting log levels directly. In Databricks Runtime 14+, the Spark Context is no longer available. Set `spark.log.level` to `DEBUG`, `WARN`, `INFO`, or `ERROR` as a Spark configuration value in the cluster settings. |
| Job uses deeply nested expressions or queries on a shared cluster. | Deeply nested DataFrames and expressions created recursively using the PySpark DataFrame API can produce:   - `RecursionError: maximum recursion depth exceeded` - `SparkConnectGrpcException: Protobuf maximum nesting level exceeded`   Identify deeply nested code paths and rewrite them using linear expressions, subqueries, or temporary views. For example, instead of recursively calling `df.withColumn`, use `df.withColumns(dict)` instead. |
| Job uses `input_file_name()` on a shared cluster. | See [Job notebooks use input\_file\_name() on a shared cluster](#input-file-name). |
| Job performs data operations on DBFS on a shared cluster. | See [Job notebooks perform data operations on DBFS on a shared cluster](#dbfs-operations). |

## Detailed scenarios

The following scenarios require code examples.

### Job notebooks use `spark.catalog.X` on a shared cluster

Use Databricks Runtime 14.2 or above.

If a Databricks Runtime upgrade is not possible, use the following workarounds.

Instead of `tableExists`, use:

```python
# SQL workaround
def tableExistsSql(tablename):
    try:
        spark.sql(f"DESCRIBE TABLE {tablename};")
    except Exception as e:
        return False
    return True
tableExistsSql("jakob.jakob.my_table")
```

Instead of `listTables`, use `SHOW TABLES` (which also supports restricting by database or pattern matching):

```python
spark.sql("SHOW TABLES")
```

For `setDefaultCatalog`, run:

```python
spark.sql("USE CATALOG <catalog_name>")
```

### Job notebooks use `sc.parallelize` and `spark.read.json()` on a shared cluster

Use `json.loads` instead.

**Before:**

```python
json_content1 = "{'json_col1': 'hello', 'json_col2': 32}"
json_content2 = "{'json_col1': 'hello', 'json_col2': 'world'}"
json_list = []
json_list.append(json_content1)
json_list.append(json_content2)
df = spark.read.json(sc.parallelize(json_list))
display(df)
```

**After:**

```python
from pyspark.sql import Row
import json
# Sample JSON data as a list of dictionaries (similar to JSON objects)
json_data_str = response.text
json_data = [json.loads(json_data_str)]
# Convert dictionaries to Row objects
rows = [Row(**json_dict) for json_dict in json_data]
# Create DataFrame from list of Row objects
df = spark.createDataFrame(rows)
df.display()
```

### Job notebooks create empty DataFrames using `sc.emptyRDD()` on a shared cluster

**Before:**

```scala
val schema = StructType( StructField("k", StringType, true) :: StructField("v", IntegerType, false) :: Nil)
spark.createDataFrame(sc.emptyRDD[Row], schema)
```

**After:**

```scala
import org.apache.spark.sql.types.{StructType, StructField, StringType, IntegerType}
val schema = StructType( StructField("k", StringType, true) :: StructField("v", IntegerType, false) :: Nil)
spark.createDataFrame(new java.util.ArrayList[Row](), schema)
```

```python
from pyspark.sql.types import StructType, StructField, StringType
schema = StructType([StructField("k", StringType(), True)])
spark.createDataFrame([], schema)
```

### Job notebooks use `input_file_name()` on a shared cluster

`input_file_name()` is not supported in Unity Catalog for shared clusters.

To get the file name:

```python
.withColumn("RECORD_FILE_NAME", col("_metadata.file_name"))
```

To get the full file path:

```python
.withColumn("RECORD_FILE_PATH", col("_metadata.file_path"))
```

Both options work with `spark.read`.

### Job notebooks perform data operations on DBFS on a shared cluster

When using DBFS with a shared cluster through the FUSE service, the cluster cannot reach the filesystem and generates a file-not-found error.

The following examples fail on a shared cluster:

```bash
with open('/dbfs/test/sample_file.csv', 'r') as file:
ls -ltr /dbfs/test
cat /dbfs/test/sample_file.csv
```

Use one of the following solutions:

- Use a Databricks Unity Catalog Volume instead of DBFS (preferred).
- Update the code to use `dbutils` or `spark`, which use the direct-to-storage access path and are granted access to DBFS from shared clusters.
