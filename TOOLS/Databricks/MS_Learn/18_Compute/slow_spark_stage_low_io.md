---
id: "TOOLS/Databricks/MS_Learn/18_Compute/slow_spark_stage_low_io"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/slow-spark-stage-low-io"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Slow Spark stage with little I/O

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/slow-spark-stage-low-io)

<!-- explainer:start -->
> **From Microsoft Learn** - Debug a slow Spark stage with little I/O using the SQL DAG in the Spark UI. Common causes are small files, slow UDFs, Cartesian joins, and exploding joins.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/slow-spark-stage-low-io](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/slow-spark-stage-low-io); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

If a stage runs slowly but reads, writes, and shuffles little data, the query itself is usually the bottleneck.

Use this page after you rule out [skew and spill](<long_spark_stage_page.md>) and [high I/O](<long_spark_stage_io.md>) in the longest stage. If the stage has only one task, see [Long Spark stage with one task](<one_spark_task.md>).

A slow stage with little I/O can have these causes:

- [Reading a lot of small files](#reading-a-lot-of-small-files)
- [Writing a lot of small files](#writing-a-lot-of-small-files)
- [Slow UDFs](#slow-udfs)
- [Cartesian join](#cartesian-join)
- [Exploding join or explode](#exploding-join-or-explode)

Use the SQL DAG to identify almost all of these issues.

## Open the SQL DAG

To open the SQL DAG, scroll to the top of the job page and click **Associated SQL Query**:

![SQL ID](<../_media/stage_to_sql_f11542_b4632d.png>)

The DAG appears. If it doesn't, scroll to find it:

![SQL DAG](<../_media/sql_dag_8ad0c3_5cf17f.png>)

Study the DAG to identify where time is spent. Some nodes show their duration directly. For example, this node shows a duration of 2.1 minutes and includes the stage ID:

![Slow Stage Node](<../_media/slow_stage_in_dag_1b3f8f_226d78.png>)

Other nodes show their duration only after you click them. In this example, the write node's duration is 1.4 minutes:

![Slow Write Node](<../_media/slow_write_node_472da7_56a2e3.png>)

These times are cumulative and represent the sum of executor time across all tasks, not elapsed wall-clock time. They correlate with elapsed time and cost.

Click an operator to see metrics such as output rows, peak memory, and spill size. For definitions of the operator metrics that Spark reports, see [SQL metrics](https://spark.apache.org/docs/latest/web-ui.html#sql-metrics) in the Apache Spark web UI documentation.

## Reading a lot of small files

If a scan operator consumes most of the time, click it and check the number of files read:

![Reading Many Files](<../_media/many_files_read_696818_e72f06.png>)

If the query reads tens of thousands of files or more, the table might have a small file problem. Files should be at least 8 MB. Partitioning on too many columns or on a high-cardinality column most often causes small files.

Running [OPTIMIZE](https://learn.microsoft.com/en-us/azure/databricks/sql/language-manual/delta-optimize) might help. Databricks recommends also enabling [predictive optimization](<../21_Tables/predictive_optimization/_index.md>) and reconsidering the file layout.

## Writing a lot of small files

If a write operator consumes most of the time, click it and check the number of files and data written:

![Writing many files](<../_media/many_files_write_687fea_1a8052.png>)

If the query writes tens of thousands of files or more, the table might have a small file problem. Files should be at least 8 MB. Partitioning on too many columns or on a high-cardinality column most often causes small files. Enable [predictive optimization](<../21_Tables/predictive_optimization/_index.md>), reconsider the file layout, or turn on [optimized writes](<../21_Tables/tune_file_size/03_Optimized_writes.md#optimized-writes>).

## Slow UDFs

If the query contains [UDFs](<../23_Developers/udf/_index.md>) or a DAG node like this one, UDFs might be the bottleneck:

![UDF Node](<../_media/udf_dag_ff4c92_db3b79.png>)

To verify, comment out the UDF and observe the pipeline speed. If the UDF is the bottleneck, rewrite it using native functions when possible. If you can't rewrite it, check the number of tasks that run the UDF. If the stage has fewer tasks than the cluster has cores, `repartition()` the DataFrame before you apply the UDF:

```python
  (df
    .repartition(num_cores)
    .withColumn('new_col', udf(...))
  )
```

UDFs can also cause memory issues. Each task might load all the data in its partition into memory. If this data is too large, the query might become slow or unstable. Repartitioning also helps here because it makes each task smaller.

## Cartesian join

Cartesian joins and nested loop joins are very expensive. If one appears in the DAG, verify that it's intentional and consider alternatives. If the join condition is a point in interval or interval overlap condition, see [Range join optimization](<../21_Tables/range_join/_index.md>).

## Exploding join or explode

If a DAG node shows a small number of input rows and far more output rows, an exploding join or `explode()` might be the cause:

![Exploding Join](<../_media/exploding_join_4d4d09_8f4d7a.png>)

To fix an exploding join, determine which subset of the result you need, and then update the join condition or reduce the number of input rows from both relations. See [EXPLODING\_JOIN](<../09_Data_warehousing/performance_insights/_index.md>).
