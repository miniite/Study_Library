---
id: "TOOLS/Databricks/MS_Learn/18_Compute/one_spark_task"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/one-spark-task"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Long Spark stage with one task

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/one-spark-task)

<!-- explainer:start -->
> **From Microsoft Learn** - A long Spark stage with only one task leaves the cluster idle. Fix common causes such as a window without PARTITION BY, gzip files, or coalesce(1).
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/one-spark-task](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/one-spark-task); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

A long-running stage with only one task has no parallelism. While the task runs, one CPU does the work, and the rest of the cluster might be idle. Adding workers doesn't help, because Spark can't spread the work across them.

Use this page when the [longest stage](<long_spark_stage.md>) has exactly one task. If the stage has many tasks, check it for skew and spill. See [Skew and spill](<long_spark_stage_page.md>).

## Common causes and fixes

A single-task stage most often has one of these causes. Find the one that matches your code, and then apply the fix:

- **An expensive UDF on small data.** Small input might land in a single partition, so one task runs the whole [UDF](<../23_Developers/udf/_index.md>). Rewrite the UDF using native functions if you can. Otherwise, `repartition()` the DataFrame before you apply the UDF. See [Slow UDFs](<slow_spark_stage_low_io.md#slow-udfs>).
- **A window function without `PARTITION BY`.** Without a `PARTITION BY` clause, the [window](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/sql-ref-window-functions) spans the whole dataset, so one task processes every row. Add a `PARTITION BY` clause if your logic allows it.
- **An unsplittable file type.** Spark can't read files such as gzip files in multiple parts, so one large task reads each file. If you read the same files repeatedly, ingest them one time into a Delta Lake table and query the table instead.
- **The `multiLine` option on JSON or CSV reads.** Set `multiLine` only when records span multiple lines. See [Read multi-line JSON files](<../06_Data_guides/json.md#read-multi-line-json-files>).
- **Schema inference on a large file.** Specify the schema instead of inferring it. See [Specify a schema](<../06_Data_guides/csv/_index.md>).
- **`repartition(1)` or `coalesce(1)`.** These force all data into one partition. Remove them, or use more partitions, unless you need a single output file.
