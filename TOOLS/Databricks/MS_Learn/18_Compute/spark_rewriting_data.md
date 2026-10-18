---
id: "TOOLS/Databricks/MS_Learn/18_Compute/spark_rewriting_data"
level: 4
type: "note"
topic: "TOOLS/Databricks/MS_Learn/18_Compute"
tools: ["Databricks"]
source: "https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-rewriting-data"
license: "Microsoft Learn docs (learn.microsoft.com/azure/databricks (scraped, no public source repo)), text CC BY 4.0; images (c) Microsoft - local personal study copy, rework before any sharing"
---

# Determine if Spark is rewriting too many files

**Learn page** · `troubleshooting` · [↑ topic](<_index.md>) · [source](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-rewriting-data)

<!-- explainer:start -->
> **From Microsoft Learn** - Check in the Spark UI whether DELETE, UPDATE, or MERGE on a Delta Lake table rewrites unmodified rows, and reduce rewrites with deletion vectors.
>
> Imported 2026-10-17 from [https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-rewriting-data](https://learn.microsoft.com/en-us/azure/databricks/optimizations/spark-ui-guide/spark-rewriting-data); content is Microsoft's text, restructured for study (includes expanded, long pages split, links re-pointed). Not rewritten - verify against the source before relying on it.
<!-- explainer:end -->

`DELETE`, `UPDATE`, and `MERGE` operations on Delta Lake tables might write far more data than they change. Without deletion vectors, modifying a single row requires rewriting the entire Parquet file that contains it. If a small change touches many files, the write stage rewrites all of the unmodified rows in those files too.

Use this page when the longest stage has high output and runs a `DELETE`, `UPDATE`, or `MERGE`. To check the stage's output, see [High output](<long_spark_stage_io.md#high-output>).

## Check the write in the SQL DAG

To check how much data the write stage writes:

1. Scroll to the top of the job page and click **Associated SQL Query**:

   ![Stage to SQL](<../_media/stage_to_sql_f11542_b4632d.png>)

   The SQL DAG appears. If it doesn't, scroll to find it:

   ![SQL DAG](<../_media/sql_dag_8ad0c3_5cf17f.png>)
2. Find the write node and check how much data it writes:

   - For `DELETE` or `UPDATE`, compare the amount of data written with the amount you expect. If the operation writes much more data than you expect, it might be rewriting data:

     ![Write Stats](<../_media/write_stats_06382b_7781de.png>)
   - For `MERGE`, the merge node shows explicit statistics about how much data it rewrites.

## Check the table history

To verify a rewrite, check the operation metrics in the table history. For a `MERGE`, compare `numTargetRowsCopied` with the rows inserted, updated, and deleted. For `DELETE` and `UPDATE`, check `numCopiedRows`. A copied-row count much larger than the rows changed indicates the operation rewrote unmodified data. See [Operation metrics](<../21_Tables/history_schema/_index.md>).

## Reduce rewrites

If the operation rewrites a lot of data, try these approaches:

- **Enable deletion vectors.** [Deletion vectors](<../21_Tables/deletion_vectors.md>) mark rows as removed or changed without rewriting the Parquet file.
- **Tune `MERGE` operations.** Add known constraints to the match condition to reduce the search space. For other merge tuning approaches, see [Best practices: Delta Lake](<../21_Tables/best_practices.md>).
