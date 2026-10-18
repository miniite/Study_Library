---
id: "TOOLS/Databricks/MS_Learn/18_Compute/migration/04_Update_your_code"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Migrate from classic compute to serverless compute - Update your code

[← Prerequisites](<03_Prerequisites.md>) · [Test your workloads →](<05_Test_your_workloads.md>) · section 4/6 of [Migrate from classic compute to serverless compute](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 4/6)** - Learn how to migrate workloads from classic compute to serverless compute, including prerequisites, code changes, and a phased migration plan.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration](https://learn.microsoft.com/en-us/azure/databricks/compute/serverless/migration); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

The following sections list the code and configuration changes required to make your workloads compatible with serverless.

### Data access

Legacy data access patterns are not supported on serverless. Update your code to use Unity Catalog instead.

| Classic pattern | Serverless replacement | Details |
| --- | --- | --- |
| DBFS paths (`dbfs:/...`) | Unity Catalog volumes | [What are Unity Catalog volumes?](<../../06_Data_guides/volumes/_index.md>) |
| Hive Metastore tables | Unity Catalog tables (or HMS Federation) | [Upgrade an Azure Databricks workspace to Unity Catalog](<../../27_Unity_Catalog/upgrade/_index.md>) |
| Storage account credentials | Unity Catalog external locations | [Connect to cloud object storage using Unity Catalog](<../../06_Data_guides/cloud_storage/_index.md>) |
| Custom JDBC JARs | Lakehouse Federation | [What is query federation?](<../../06_Data_guides/database_federation/_index.md>) |

Warning

DBFS access is limited on serverless. Update all `dbfs:/` paths to Unity Catalog volumes before migrating. For more information, see [Migrate files stored in DBFS](<../../27_Unity_Catalog/upgrade/_index.md>).

**Example: Replace DBFS paths and Hive Metastore references**

```python
# Classic
df = spark.read.csv("dbfs:/mnt/datalake/data.csv", header=True)
df.write.parquet("dbfs:/mnt/output/results")
df = spark.table("my_database.my_table")

# Serverless
df = spark.read.csv("/Volumes/main/sales/raw_data/data.csv", header=True)
df.write.parquet("/Volumes/main/analytics/output/results")
df = spark.table("main.my_database.my_table")  # three-level namespace
```

### APIs and code

Certain APIs and code patterns are not supported on serverless. Reference this table to see if your code needs to be updated.

| Classic pattern | Serverless replacement | Details |
| --- | --- | --- |
| RDD APIs (`sc.parallelize`, `rdd.map`) | DataFrame APIs | [Compare Spark Connect to Spark Classic](<../../22_Apache_Spark/connect_vs_classic.md>) |
| `df.cache()`, `df.persist()` | Remove caching calls | [Serverless compute limitations](<../limitations/_index.md>) |
| `spark.sparkContext`, `sqlContext` | Use `spark` (SparkSession) directly | [Compare Spark Connect to Spark Classic](<../../22_Apache_Spark/connect_vs_classic.md>) |
| Hive variables (`${var}`) | SQL `DECLARE VARIABLE` or Python f-strings | [DECLARE VARIABLE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-syntax-ddl-declare-variable) |
| Unsupported Spark configs | Remove unsupported configs. Serverless auto-tunes most settings. | [Configure Spark properties for serverless notebooks and jobs](<../../22_Apache_Spark/conf.md#serverless>) |

**Example: Replace RDD operations with DataFrames**

```python
from pyspark.sql import functions as F

# sc.parallelize + rdd.map
# Classic:  rdd = sc.parallelize([1, 2, 3]); rdd.map(lambda x: x * 2).collect()
df = spark.createDataFrame([(1,), (2,), (3,)], ["value"])
result = df.select((F.col("value") * 2).alias("value")).collect()

# rdd.flatMap
# Classic:  sc.parallelize(["hello world"]).flatMap(lambda l: l.split(" ")).collect()
df = spark.createDataFrame([("hello world",)], ["line"])
words = df.select(F.explode(F.split("line", " ")).alias("word")).collect()

# rdd.groupByKey
# Classic:  rdd.groupByKey().mapValues(list).collect()
df = spark.createDataFrame([("a", 1), ("b", 2), ("a", 3)], ["key", "value"])
grouped = df.groupBy("key").agg(F.collect_list("value").alias("values")).collect()

# rdd.mapPartitions → applyInPandas
import pandas as pd
def process_group(pdf: pd.DataFrame) -> pd.DataFrame:
    return pd.DataFrame({"total": [pdf["id"].sum()]})
result = (spark.range(100).repartition(4)
    .groupBy(F.spark_partition_id())
    .applyInPandas(process_group, schema="total long").collect())

# sc.textFile → spark.read.text
df = spark.read.text("/Volumes/catalog/schema/volume/file.txt")
```

**Example: Replace SparkContext and caching**

```python
from pyspark.sql.functions import broadcast

# sc.broadcast → broadcast join
result = main_df.join(broadcast(lookup_df), "key")

# sc.accumulator → DataFrame aggregation
total = df.agg(F.sum("amount")).collect()[0][0]

# sqlContext.sql → spark.sql
result = spark.sql("SELECT * FROM main.db.table")

# df.cache() → remove caching calls
# Materialize expensive intermediate results to Delta as a workaround:
df = spark.read.parquet(path)
result = df.filter("status = 'active'")
expensive_df.write.format("delta").mode("overwrite").saveAsTable("main.scratch.temp")
result = spark.table("main.scratch.temp")
```

### SQL behavior differences

Serverless compute enables ANSI mode by default. Databricks Runtime enables ANSI mode by default in version 17.0 and above. If your classic compute runs an earlier version, some queries that succeed there raise runtime errors on serverless.

The [migration agent](#migrate-with-agent) adjusts code for ANSI-mode behavior automatically. If you migrate manually, review the following operations, which most often change behavior:

| Operation | Classic compute with ANSI mode disabled | Serverless compute |
| --- | --- | --- |
| Invalid cast, such as `CAST('abc' AS INT)` | Returns `NULL` | Raises [CAST\_INVALID\_INPUT](https://learn.microsoft.com/en-us/azure/databricks/error-messages/cast-invalid-input-error-class) |
| Integer arithmetic overflow | Wraps around. For example, `2147483647 + 1` returns `-2147483648`. | Raises [ARITHMETIC\_OVERFLOW](https://learn.microsoft.com/en-us/azure/databricks/error-messages/arithmetic-overflow-error-class) |
| Decimal arithmetic overflow | Returns `NULL` | Raises [NUMERIC\_VALUE\_OUT\_OF\_RANGE](https://learn.microsoft.com/en-us/azure/databricks/error-messages/numeric-value-out-of-range-error-class) |
| Division by zero | Returns `NULL` | Raises [DIVIDE\_BY\_ZERO](https://learn.microsoft.com/en-us/azure/databricks/error-messages/divide-by-zero-error-class) |
| Malformed URL in [parse\_url](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/parse_url) | Returns `NULL` | Raises `INVALID_URL` |

To return `NULL` instead of raising an error, replace the operation with its `try_*` equivalent, such as [try\_cast](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_cast), [try\_add](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_add), [try\_divide](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/functions/try_divide), or `try_parse_url`. Databricks recommends this approach instead of disabling ANSI mode, because ANSI mode surfaces data quality issues that a silent `NULL` hides.

To opt out of ANSI mode for casts, arithmetic, and parsing, set `spark.sql.ansi.enabled` to `false`. Serverless compute applies ANSI rules to implicit casts on table inserts regardless of this setting, because `spark.sql.storeAssignmentPolicy` cannot be changed on serverless compute. For a full description of ANSI behavior, see [ANSI compliance in Databricks Runtime](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-ansi-compliance).

### Libraries and environments

You can manage libraries and environments at the workspace level using [base environments](<../../25_Administration/base_environment/_index.md>) and at the notebook level using the notebook's [serverless environment](<../dependencies/_index.md>).

| Classic pattern | Serverless replacement | Details |
| --- | --- | --- |
| Init scripts | Serverless environments | [Configure the serverless environment](<../dependencies/_index.md>) |
| Cluster-scoped libraries | Notebook-scoped or environment libraries | [Configure the serverless environment](<../dependencies/_index.md>) |
| Maven/JAR libraries | JAR task support for jobs; PyPI for notebooks | [JAR task for jobs](<../../07_Data_Engineering/jar.md>) |
| Docker containers | Serverless environments for library needs | [Configure the serverless environment](<../dependencies/_index.md>) |

Pin Python packages in `requirements.txt` for reproducible environments. See [Specify Python package versions](<../best_practices/01_Migrate_workloads_to_serverless_co.md#specify-python-package-versions>).

### Streaming

Streaming workloads are supported on serverless, but certain triggers are not supported. Update your code to use the supported triggers.

| Spark trigger | Supported | Notes |
| --- | --- | --- |
| `Trigger.AvailableNow()` | Yes | Recommended |
| `Trigger.Once()` | Yes | This is deprecated. Use `Trigger.AvailableNow()` instead. |
| `Trigger.ProcessingTime(interval)` | No | Returns `INFINITE_STREAMING_TRIGGER_NOT_SUPPORTED` |
| `Trigger.Continuous(interval)` | No | Use Lakeflow pipelines continuous mode instead |
| Default (not setting `.trigger()`) | No | Omitting `.trigger()` defaults to `ProcessingTime("0 seconds")`, which is not supported on serverless. Always set `.trigger(availableNow=True)` explicitly. |

For continuous streaming, migrate to [Spark Declarative Pipelines](<../../07_Data_Engineering/pipeline_mode.md>) in continuous mode or use [continuous-schedule jobs](<../../07_Data_Engineering/continuous.md>) with `AvailableNow`. For large sources, set `maxFilesPerTrigger` or `maxBytesPerTrigger` to prevent out-of-memory errors.

**Example: Fix streaming triggers**

```python
# Classic (not supported on serverless — default trigger is ProcessingTime)
query = df.writeStream.format("delta").outputMode("append").start()

# Serverless (explicit AvailableNow trigger)
query = (df.writeStream.format("delta").outputMode("append")
    .trigger(availableNow=True)
    .option("checkpointLocation", checkpoint_path)
    .start(output_path))
query.awaitTermination()

# With OOM prevention for large sources
query = (spark.readStream.format("delta")
    .option("maxFilesPerTrigger", 100)
    .option("maxBytesPerTrigger", "10g")
    .load(input_path)
    .writeStream.format("delta")
    .trigger(availableNow=True)
    .option("checkpointLocation", checkpoint_path)
    .start(output_path))
```
