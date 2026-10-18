---
id: "TOOLS/Databricks/MS_Learn/23_Developers/pandas/05_Usage"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/23_Developers"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/udf/pandas"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# pandas user-defined functions - Usage

[← Series to scalar UDF](<04_Series_to_scalar_UDF.md>) · [overview ↑](<_index.md>) · section 5/5 of [pandas user-defined functions](<_index.md>)

<!-- explainer:start -->
> **From Microsoft Learn (part 5/5)** - Learn how to create and use pandas user-defined functions in Python code in Azure Databricks.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/udf/pandas](https://learn.microsoft.com/en-us/azure/databricks/udf/pandas); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

### Setting Arrow batch size

Note

This configuration has no impact on serverless compute or on compute configured with standard access mode and Databricks Runtime 13.3 LTS through 14.2. On serverless compute, the platform manages Arrow batch sizing internally.

Data partitions in Spark are converted into Arrow record batches, which
can temporarily lead to high memory usage in the JVM. To avoid possible
out of memory exceptions, you can adjust the size of the Arrow record batches
by setting the `spark.sql.execution.arrow.maxRecordsPerBatch` configuration to an integer that
determines the maximum number of rows for each batch. The default value
is 10,000 records per batch. If the number of columns is large, the
value should be adjusted accordingly. Using this limit, each data
partition is divided into 1 or more record batches for processing.

### Timestamp with time zone semantics

Spark internally stores timestamps as UTC values, and timestamp data
brought in without a specified time zone is converted as local
time to UTC with microsecond resolution.

When timestamp data is exported or displayed in Spark,
the session time zone is used to localize the
timestamp values. The session time zone is set with the
`spark.sql.session.timeZone` configuration and defaults to the JVM system local
time zone. pandas uses a `datetime64` type with nanosecond
resolution, `datetime64[ns]`, with optional time zone on a per-column
basis.

When timestamp data is transferred from Spark to pandas it is
converted to nanoseconds and each column is converted to the Spark
session time zone then localized to that time zone, which removes the
time zone and displays values as local time. This occurs when
calling `toPandas()` or `pandas_udf` with timestamp columns.

When timestamp data is transferred from pandas to Spark, it is
converted to UTC microseconds. This occurs when calling
`createDataFrame` with a pandas DataFrame or when returning a
timestamp from a pandas UDF. These conversions are done
automatically to ensure Spark has data in the expected format, so
it is not necessary to do any of these conversions yourself. Any
nanosecond values are truncated.

A standard UDF loads timestamp data as Python
datetime objects, which is different than a pandas timestamp. To get the best performance, we
recommend that you use pandas time series functionality when working with
timestamps in a pandas UDF. For details, see [Time Series / Date functionality](https://pandas.pydata.org/pandas-docs/stable/user_guide/timeseries.html).

## Example notebook

The following notebook illustrates the performance improvements you can achieve with pandas UDFs:

#### pandas UDFs benchmark notebook

[Get notebook](https://docs.databricks.com/notebooks/source/pandas-udfs-benchmark.html)
