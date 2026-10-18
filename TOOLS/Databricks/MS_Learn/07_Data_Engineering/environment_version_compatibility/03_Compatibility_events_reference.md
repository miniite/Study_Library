---
id: "TOOLS/Databricks/MS_Learn/07_Data_Engineering/environment_version_compatibility/03_Compatibility_events_reference"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/07_Data_Engineering"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Environment version compatibility - Compatibility events reference

[← Compatibility scan](<02_Compatibility_scan.md>) · [Find compatibility events in the event log →](<04_Find_compatibility_events_in_the_e.md>) · section 3/4 of [Environment version compatibility](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 3/4)** - Limitations, behavior changes, compatibility scan, and event reference for environment versions on Lakeflow pipelines.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility](https://learn.microsoft.com/en-us/azure/databricks/ldp/developer/environment-version-compatibility); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

When the compatibility scan runs on a pipeline, it emits one `BehaviorChangeInSparkConnect` `WARN` event in the [pipeline event log](<../monitor_event_logs/_index.md>) per detected pattern. When the previous successful update detected any patterns, the pipeline is not migrated to an environment version until the patterns are addressed.

Each event reports a single issue code that identifies what was detected. To look up a code, find it in the [Issue codes](#issue-codes) table. Each row links to the category section that contains an example pattern and the suggested fix.

### Event shape

`BehaviorChangeInSparkConnect` events follow the standard [pipeline event log schema](<../monitor_event_log_schema/_index.md>):

- `event_type` is `behavior_change_in_spark_connect`.
- `level` is `WARN`.
- `details` contains the `behavior_change_in_spark_connect` object, which has a single `issue` field. The issue value is one of the codes listed below.
- `message` is a human-readable description of the detected pattern.

### Issue codes

| Category | Issue code | Description |
| --- | --- | --- |
| [Database and catalog mutations](#database-catalog) | `USE_CATALOG_OUTSIDE_QUERY_FUNCTION_AFTER_DATAFRAME_COULD_CHANGE_BEHAVIOR` | The default catalog was changed after a DataFrame was created. The existing DataFrame may resolve tables using the new default catalog. |
| [Database and catalog mutations](#database-catalog) | `USE_CATALOG_OUTSIDE_QUERY_FUNCTION_COULD_CHANGE_BEHAVIOR` | `USE CATALOG` was called outside a function decorated by a pipelines decorator. The default catalog may change unexpectedly for subsequent operations. |
| [Database and catalog mutations](#database-catalog) | `USE_DATABASE_OUTSIDE_QUERY_FUNCTION_AFTER_DATAFRAME_COULD_CHANGE_BEHAVIOR` | The default database was changed after a DataFrame was created. The existing DataFrame may resolve tables using the new default database. |
| [Database and catalog mutations](#database-catalog) | `USE_DATABASE_OUTSIDE_QUERY_FUNCTION_COULD_CHANGE_BEHAVIOR` | `USE DATABASE` was called outside a function decorated by a pipelines decorator. The default database may change unexpectedly for subsequent operations. |
| [Eager execution within flow functions](#eager-execution) | `CHECKPOINT_COMMAND_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function calls a checkpoint command. |
| [Eager execution within flow functions](#eager-execution) | `CREATE_DATAFRAME_VIEW_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function eagerly creates a DataFrame view (`createOrReplaceTempView` or similar). |
| [Eager execution within flow functions](#eager-execution) | `CREATE_RESOURCE_PROFILE_COMMAND_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function creates a resource profile. |
| [Eager execution within flow functions](#eager-execution) | `GET_RESOURCES_COMMAND_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function calls `spark.resources` or a related resource API. |
| [Eager execution within flow functions](#eager-execution) | `MERGE_INTO_TABLE_COMMAND_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function performs an eager `MERGE INTO` on a target table. |
| [Eager execution within flow functions](#eager-execution) | `ML_COMMAND_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function performs an eager Spark ML operation. |
| [Eager execution within flow functions](#eager-execution) | `REGISTER_DATA_SOURCE_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function registers a Python data source. |
| [Eager execution within flow functions](#eager-execution) | `STREAMING_QUERY_COMMAND_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function operates on an active streaming query handle. |
| [Eager execution within flow functions](#eager-execution) | `STREAMING_QUERY_LISTENER_BUS_COMMAND_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function registers or removes a streaming query listener. |
| [Eager execution within flow functions](#eager-execution) | `STREAMING_QUERY_MANAGER_COMMAND_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function calls `spark.streams` to manage streaming queries. |
| [Eager execution within flow functions](#eager-execution) | `WRITE_OPERATION_V2_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function performs an eager `DataFrameWriterV2` operation. |
| [Eager execution within flow functions](#eager-execution) | `WRITE_OPERATION_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function performs an eager `DataFrame.write` operation. |
| [Eager execution within flow functions](#eager-execution) | `WRITE_STREAM_OPERATION_START_WITHIN_QUERY_FUNCTION_NOT_SUPPORTED` | The flow function starts a streaming query (`writeStream.start()`). |
| [Spark configuration mutations](#spark-conf) | `CHANGE_CONF_INSIDE_QUERY_FUNCTION_NOT_SUPPORTED` | `spark.conf.set()` or `spark.conf.unset()` was called inside a function decorated by a pipelines decorator. This is not supported with an environment version. |
| [Spark configuration mutations](#spark-conf) | `SET_CONF_AFTER_DATAFRAME_COULD_CHANGE_BEHAVIOR` | `spark.conf.set()` was called outside a function decorated by a pipelines decorator after a DataFrame was created. The config change may affect the existing DataFrame at execution time. |
| [Spark configuration mutations](#spark-conf) | `UNSET_CONF_AFTER_DATAFRAME_COULD_CHANGE_BEHAVIOR` | `spark.conf.unset()` was called outside a function decorated by a pipelines decorator after a DataFrame was created. The config change may affect the existing DataFrame at execution time. |
| [Temporary view replacements](#temp-views) | `REPLACE_GLOBAL_TEMP_VIEW_AFTER_DATAFRAME_COULD_CHANGE_BEHAVIOR` | A global temporary view was replaced after a DataFrame referencing it was created. The replacement may be reflected in the existing DataFrame. |
| [Temporary view replacements](#temp-views) | `REPLACE_TEMP_VIEW_AFTER_DATAFRAME_COULD_CHANGE_BEHAVIOR` | A temporary view was replaced after a DataFrame referencing it was created. The replacement may be reflected in the existing DataFrame. |
| [UDF and UDTF mutations](#udf-mutations) | `OVERWRITE_SESSION_UDF_AFTER_DATAFRAME_COULD_CHANGE_BEHAVIOR` | A UDF was re-registered with the same name after a DataFrame referencing it was created. The existing DataFrame may use the new UDF definition. |
| [UDF and UDTF mutations](#udf-mutations) | `OVERWRITE_SESSION_UDTF_AFTER_DATAFRAME_COULD_CHANGE_BEHAVIOR` | A UDTF was re-registered with the same name after a DataFrame referencing it was created. The existing DataFrame may use the new UDTF definition. |
| [UDF and UDTF mutations](#udf-mutations) | `UDF_REFERENCES_GLOBAL_VARIABLE_COULD_CHANGE_BEHAVIOR` | A UDF references a global mutable Python variable. With an environment version, the UDF uses the value of the variable at the time the UDF was defined, not at invocation time. |
| [UDF and UDTF mutations](#udf-mutations) | `UDTF_REFERENCES_GLOBAL_VARIABLE_COULD_CHANGE_BEHAVIOR` | A UDTF references a global mutable Python variable. With an environment version, the UDTF uses the value of the variable at the time the UDTF was defined, not at invocation time. |

### Database and catalog mutations

These issues are emitted when pipeline code mutates the default database or catalog. With an environment version, DataFrames constructed before the mutation may resolve tables using the new database or catalog.

**Example pattern that triggers an event:**

```python
from pyspark import pipelines as dp

spark.sql("USE CATALOG marketing")
df = spark.read.table("events")

spark.sql("USE CATALOG sales")  # changes the default catalog after df was created

@dp.materialized_view
def events_summary():
  return df.groupBy("region").count()
```

Without an environment version, `df` resolves `events` from the `marketing` catalog. With an environment version, `df` resolves `events` from the `sales` catalog.

**Suggested fix:** Fully qualify table names so resolution does not depend on the default catalog or database, and avoid changing the default catalog or database between DataFrame creation and use.

```python
from pyspark import pipelines as dp

df = spark.read.table("marketing.default.events")

@dp.materialized_view
def events_summary():
  return df.groupBy("region").count()
```

### Spark configuration mutations

These issues are emitted when pipeline code mutates Spark configuration in ways that can change DataFrame behavior under an environment version.

**Example pattern that triggers an event:**

```python
from pyspark import pipelines as dp

df = spark.read.table("events")

spark.conf.set("spark.sql.ansi.enabled", "true")  # changes session conf after df was created

@dp.materialized_view
def events_strict():
  return df.selectExpr("CAST(price AS INT) AS price")
```

Without an environment version, the cast uses the conf value at DataFrame creation time. With an environment version, the cast uses `spark.sql.ansi.enabled=true` and may fail on invalid input.

**Suggested fix:** Set all required Spark configurations at the top of the pipeline file, before any DataFrame is created. For per-query configuration, use the pipeline's `configuration` setting in the pipeline spec.

### Temporary view replacements

These issues are emitted when pipeline code replaces a temporary view after a DataFrame referencing it was created. With an environment version, the existing DataFrame may reflect the new view contents.

**Example pattern that triggers an event:**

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

**Suggested fix:** Create each temporary view a single time and do not replace it. If you need multiple views with related data, give each a distinct name.

### UDF and UDTF mutations

These issues are emitted when pipeline code mutates a UDF or UDTF in ways that change behavior under an environment version.

**Example pattern that triggers an event:**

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

**Suggested fix:** Pass values into the UDF as arguments instead of capturing them from Python globals, or set the global before defining the UDF and do not mutate it afterward.

```python
from pyspark import pipelines as dp
from pyspark.sql.functions import col, lit, udf

@udf
def append_suffix(s, suffix):
  return s + suffix

@dp.materialized_view
def my_mv():
  return spark.createDataFrame([("alex",)], ["name"]).select(append_suffix(col("name"), lit("b")))
```

### Eager execution within flow functions

These issues are emitted when pipeline code performs an eager Spark command inside a function decorated by a pipelines decorator (`@table`, `@materialized_view`, etc.). Flow functions are expected to define and return a DataFrame; eager commands that write data, manage streaming queries, register resources, or run ML operations are not allowed inside a flow function with an environment version set.

**Suggested fix:** Move the eager operation outside the flow function and return a DataFrame from the flow function instead. Side-effects such as writing to a table or starting a streaming query belong outside the pipeline definition; the pipeline engine handles materialization of the DataFrame returned by the flow function.
